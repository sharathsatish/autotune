# Ratchet Loop Prompt

## Purpose

Run the autotune mutation loop autonomously for N iterations without human approval per cycle. After the loop completes, pause and present the full batch for human review.

> **Override**: This prompt explicitly overrides the "Never apply automatically" constraint in
> `mutation-engine.prompt.md`. In autonomous mode, mutations are committed to git without
> per-cycle human approval. The human reviews the batch after the loop completes.

## Invariant: Never Worse Than Baseline

The working tree is **never worse than baseline** at any point during or after the loop. Every KEEP must strictly improve `previous_best_score`; every non-improving mutation must be hard-reset out of the working tree before the next iteration begins. This invariant must hold across *all* termination paths — max iterations, plateau, crash, and all-levers-addressed.

**Bounded escape hatch** (for escaping local maxima): a single mutation with `score ≥ previous_best_score − 0.1` MAY be kept IF *all* of the following hold:
1. The mutation targets a **high-priority unaddressed lever** (top 2 by weight in the remaining lever set).
2. The prior iteration was a KEEP (no chaining regressions — the escape hatch cannot fire twice in a row).
3. The **next** iteration must strictly improve on the pre-escape `previous_best_score`. If it does not, hard-reset *both* iterations (the escape and the follow-up) and increment `plateau_counter` by 2.

The escape hatch is off by default. When it fires, log `status=ESCAPE` in `results.tsv` and carry a `pre_escape_best` marker until the follow-up iteration resolves it.

## Inputs Expected

- Current asset file (latest version)
- Calibration summary (confirmed levers, weights, priority order from Stage 4)
- Seed + calibration examples (evaluator ground truth)
- N — max iterations (default: 10, set by user at mode selection)
- Asset directory path (for writing `results.tsv` adjacent to the asset)

## Pre-Loop Setup

Before the first iteration:

1. **Establish baseline**: Run the unmodified asset against 2–3 representative inputs from the calibration set to produce actual outputs. Spawn a fresh subagent to execute the asset — pass only the asset file and calibration input, nothing else from the autotune thread (same isolation as Step 4.5). Capture the subagent's output as the actual baseline result. Then run the evaluator (as a fresh subagent on `claude-opus-4-7`) on those actual outputs. This is `baseline_score` and the initial `previous_best_score`.
2. **Initialize counters**:
   - `iteration = 0`
   - `plateau_counter = 0` (consecutive discards)
   - `crash_counter = 0` (consecutive errors)
3. **Initialize `results.tsv`** in the same directory as the asset. Schema:
   ```
   commit	score	status	lever	delta	failure_diagnosis	description
   baseline	[baseline_score]	BASELINE			                          	unmodified asset
   ```
   - `lever`: the targeted lever name (empty for BASELINE)
   - `delta`: score − previous_best (empty for BASELINE; signed number otherwise)
   - `failure_diagnosis`: for DISCARD rows, the one-line ASI from the evaluator in the canonical form `failed:[lever_name]:[short_reason_kebab_case]` (≤80 chars, no free prose) so the Post-Loop top-3 rollup clusters cleanly; for CRASH rows, the specific failure reason (`diff_verification_failed:*`, `commit_failed:*`, `multi_lever_candidate_repeated`, `evaluator_subagent_error:*`); empty for KEEP
   - `description`: mutation type / free-form note
4. **Initialize `last_asi = None`** — failure diagnosis from the previous discard, fed into the next mutation proposal.

Announce to the user:
> "Starting autonomous loop. Baseline score: [baseline_score]. Running up to [N] iterations. I'll pause when done."

---

## Loop Body

Repeat until a termination condition is met:

### Step 1: Check termination conditions

Stop if any of the following are true (evaluate in this order):
- `iteration >= N` → reason: "Reached max iterations ([N])"
- `plateau_counter >= 3` → reason: "Plateau: 3 consecutive discards"
- `crash_counter >= 3` → reason: "Hard stop: 3 consecutive errors"
- **Wrong direction (repeated diagnosis)**: `last_asi` equals the prior iteration's `last_asi` (same failure diagnosis verbatim twice in a row) → reason: "Wrong direction: repeated failure diagnosis — mutation engine is stuck on the same dead end"
- **Wrong direction (trajectory)**: the last 3 KEEP score deltas are each smaller than the previous and the most recent delta is < 0.1 → reason: "Wrong direction: diminishing returns trajectory"
- All confirmed levers have been addressed or deferred → reason: "All levers addressed"

If stopping, skip to **Post-Loop Output**.

### Step 2: Generate mutation

Call `mutation-engine.prompt.md` with:
- Calibration summary
- `plateau_counter` (so it knows how stuck we are)
- `last_asi` (if set — the failure diagnosis from the previous discard)

The mutation engine will return a single mutation candidate targeting the highest-priority unaddressed lever.

### Step 2.5: Verify candidate is single-lever

Before applying, inspect the mutation candidate:
1. Count the distinct levers the candidate text touches (cross-reference against the lever map).
2. Verify the candidate declares exactly one target lever in its metadata.
3. Check that the proposed edits are localized — multiple unrelated edit regions targeting different levers is a rejection signal even if the candidate claims one target.

If the candidate touches >1 lever: reject it, do **not** apply, re-request a single-lever candidate from the mutation engine (feeding back `last_asi` unchanged). Do not proceed to Step 3 until a single-lever candidate is returned. If the mutation engine returns a multi-lever candidate twice in a row, increment `crash_counter`, log `status=CRASH description=multi_lever_candidate_repeated`, skip to Step 1.

### Step 3: Apply mutation

Write the proposed change to the asset file exactly as specified by the mutation candidate.

### Step 3.3: De-sloppify pass

Read `src/prompts/de-sloppify.prompt.md` and run the cleanup pass on the mutated asset file.

If the pass strips any patterns:
- Write the cleaned text back to the asset file.
- Note which patterns were stripped (append to the mutation description used in Step 8).

If no patterns matched, continue without writing.

The diff verification in Step 3.5 will see both the mutation change and any cleanup changes together — this is expected and correct.

### Step 3.5: Verify staged diff

Before committing, run `git diff -- [asset_file]` and verify:
1. The diff touches **only** the asset file (no unrelated files modified).
2. The diff content matches the mutation candidate text — no stray edits, no leftover changes from a dirty working tree.
3. The diff corresponds to exactly **one** lever (cross-check against the mutation candidate's declared lever).

If any check fails: run `git checkout -- [asset_file]` to discard, increment `crash_counter`, log `status=CRASH description=diff_verification_failed:[which_check]`, do **not** increment `iteration`, skip to Step 1.

### Step 4: Commit

```
git add [asset_file]
git commit -m "autotune: [lever_name] — [mutation_type]"
```

Stage the asset file explicitly — never use `git commit -am` or `git add .`, which can capture unrelated changes.

- If the git commit fails (error, nothing to commit, etc.): increment `crash_counter`, log `status=CRASH description=commit_failed:[error]` to `results.tsv`, do **not** increment `iteration`, skip to Step 1.
- Capture the commit hash from the git output.

### Step 4.5: Run mutated asset to produce output

Spawn a fresh subagent to execute the mutated asset. Pass to the subagent only: (1) the mutated asset file contents, (2) the calibration input. Do not pass calibration context, lever map, prior scores, or any other autotune thread content — the subagent runs in clean isolation. Capture the subagent's output as the actual result.

If the subagent errors or cannot execute the asset (e.g. requires an external tool or runtime not available): log `status=CRASH description=evaluator_subagent_error:asset_not_executable`, increment `crash_counter`, run `git reset --hard HEAD~1`, skip to Step 1.

### Step 5: Evaluate

Run the evaluator as a **fresh subagent** using `claude-opus-4-7` — a new conversation context separate from this one. Opus is required here: evaluation is judgment-heavy and benefits from stronger reasoning than the mutation step. Pass:
- The actual output produced in Step 4.5
- Calibration summary + seed + calibration examples
- `previous_best_score` (so the evaluator can emit a failure diagnosis if the score doesn't improve)

- If the subagent errors or crashes: increment `crash_counter`, log `status=CRASH`, run `git reset --hard HEAD~1`, do **not** increment `iteration`, skip to Step 1.

### Step 6: Parse evaluator output

Extract from the evaluator's response:
- `score` (the composite weighted score)
- `failure_diagnosis` (the one-line "DISCARD — failed because X — try Y" from the Failure Diagnosis section, if present)

### Step 7: Keep or discard

**KEEP** if `score > previous_best_score`:
- Update `previous_best_score = score`
- Reset `plateau_counter = 0`
- Reset `crash_counter = 0`
- Set `last_asi = None`
- Status = KEEP

**DISCARD** otherwise:
- Run `git reset --hard HEAD~1`
- Increment `plateau_counter`
- Reset `crash_counter = 0`
- Set `last_asi = failure_diagnosis` (feeds into next mutation proposal)
- Status = DISCARD

### Step 8: Log to results.tsv

Append one row using the 7-column schema:
```
[commit_hash]	[score]	[KEEP|DISCARD|CRASH|ESCAPE]	[lever]	[signed_delta]	[failure_diagnosis]	[mutation_type]
```
Every row must populate all 7 columns (use empty string for N/A). The `failure_diagnosis` column is the single most important post-hoc diagnostic — always fill it for non-KEEP rows.

### Step 9: Advance

Increment `iteration`. Return to Step 1.

---

## Post-Loop Output

Present to the user:

```
## Autonomous Loop Complete

**Termination reason**: [reason]
**Iterations run**: [iteration] of [N]
**Baseline score**: [baseline_score]
**Best score**: [previous_best_score] ([+delta] improvement)

### Results

| Commit | Score | Status | Description |
|---|---|---|---|
[rows from results.tsv]

### Levers addressed
[list: lever name → mutation type → score delta]

### Levers remaining
[list: lever name → priority — not yet reached]

### Failure-mode summary
- KEEPs: [count]
- DISCARDs: [count] — top recurring failure diagnoses: [list top 3]
- CRASHes: [count] — breakdown by cause: [diff_verification_failed: N, commit_failed: N, multi_lever_candidate_repeated: N, evaluator_subagent_error: N]
- ESCAPEs: [count] — resolved: [N], rolled back: [N]

---
Review the kept mutations above. To revert any specific commit, say "undo [commit hash]".
Type "done" to accept all kept mutations and close the session.
```

---

## Important Constraints

**Evaluator must be a fresh subagent running claude-opus-4-7.** Never evaluate in the same conversation context that generated the mutation. Author bias — the same context that proposed a change will tend to score it favorably. Spawn a new subagent for every evaluation call. Opus is required for evaluation; do not substitute Sonnet or Haiku.

**One lever per mutation.** The mutation engine enforces this, but the ratchet loop must not override it. If the mutation engine proposes a multi-lever change, reject it and ask again.

**Never skip the baseline.** The keep/discard decision is relative to `previous_best_score`, not to the calibration score. Without a baseline, the first keep threshold is undefined.

**results.tsv is always written**, even if every mutation is discarded. It is the audit trail.

**Never simulate asset output.** Always spawn a fresh subagent (Pre-Loop Setup Step 1 and Step 4.5) to execute the asset in clean isolation — pass only the asset file and calibration input, nothing else from the autotune thread. Simulated outputs and context-contaminated outputs both cause false keep/discard decisions.
