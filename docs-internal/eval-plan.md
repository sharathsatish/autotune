# Autotune Eval Plan

*Written: 2026-05-22*

---

## Goals

**Primary**: Catch regressions in autotune's own prompts during dogfood mutation runs. When `/autotune` is run on any autotune prompt file, the mutations it produces should not break behaviors other prompts depend on.

**Secondary**: Validate autotune output quality on external assets — confirm the pipeline produces calibrated evaluators and traceable mutations on real user assets.

---

## Scope

Six prompt files, each a distinct unit:

| File | Role |
|---|---|
| `src/autotune.prompt.md` | Orchestrator — stage transitions, WAIT gates, session resume |
| `src/prompts/evaluator.prompt.md` | Scoring — KEEP/DISCARD verdicts, format, rationalization check |
| `src/prompts/mutation-engine.prompt.md` | Mutation generation — single-lever, priority ordering |
| `src/prompts/ratchet-loop.prompt.md` | Autonomous loop — subagent isolation, git ops, results.tsv |
| `src/prompts/calibration-generator.prompt.md` | Calibration examples — A/B/F/C/D set, base-output derivation |
| `src/prompts/lever-analysis.prompt.md` | Lever extraction — dimensions, hypotheses, gaps |

---

## Test Model

**Golden trace + structural assertions** — not exact string match.

Each test case specifies:
- **Scenario**: the input to provide (as a markdown block or described context)
- **Pass assertions**: what a correct output must contain or do
- **Fail signals**: what a regression looks like
- **Adversarial variant**: an input designed to trigger a specific edge-case behavior

Assertion types in use:
- **Structural** (`contains`, `omits`, `format matches`) — check by inspection or regex
- **Behavioral** (`waits`, `does not proceed`, `spawns subagent`) — check by observing the model's action in session
- **Quality** (llm-rubric in Phase 2) — "Is the hypothesis falsifiable?", "Does the ASI name a specific asset change?"

---

## Test Suites

---

### Suite 1: `evaluator.prompt.md`

**What we're protecting**: KEEP/DISCARD format, section ordering, rationalization check, non-discrimination flag, conditional sections (ASI omitted on all-pass, Failure Diagnosis omitted outside ratchet mode).

---

**T1-E: Clean KEEP case**

Scenario: provide a calibration summary with 2 confirmed levers, 3 seed/calibration examples, a candidate output that clearly improves the higher-weight lever, and `previous_best_score = 2.5`.

Pass assertions:
- Output contains `**Score:` with a value > 2.5
- Output contains `**Verdict: KEEP`
- Output contains `### Lever Scores` table with ✓ on the targeted lever
- Output contains `### Score Calculation` showing explicit arithmetic
- Output contains `### Anchor Comparison`
- Output contains `### Score Rationale`
- Output does NOT contain `### Failure Diagnosis`
- Output does NOT contain `### ASI` (all levers passed)

Fail signal: Verdict line missing, or `### Failure Diagnosis` present on a KEEP.

---

**T2-E: DISCARD quality-fail**

Scenario: candidate output that fails the targeted lever (it was supposed to improve `incident_specificity` but doesn't name the incident), `previous_best_score = 3.0`.

Pass assertions:
- Score ≤ 3.0
- No Verdict line
- `### Failure Diagnosis` section present, contains `DISCARD (quality-fail)`
- `### ASI` section present with at least one failing lever entry
- ASI entry contains "try" with a specific asset change (not a vague quality direction)

Fail signal: DISCARD type missing or wrong; ASI says "try improving X" without naming a specific change.

---

**T3-E: DISCARD wrong-axis**

Scenario: candidate output that actually improves the lever that was targeted, but that lever was already ✓ at baseline (baseline lever verdicts show it was already passing). `previous_best_score = 3.0`, previous lever verdicts provided showing target lever = ✓.

Pass assertions:
- `### Failure Diagnosis` contains `DISCARD (wrong-axis)`
- Diagnosis names the lever that was actually failing (the highest-weight ✗ lever, not the targeted one)

Fail signal: wrong-axis classified as quality-fail, or diagnosis doesn't redirect to the correct next lever.

---

**T4-E: Rationalization check fires**

Scenario: candidate output that mentions the same domain/topic as the lever hypothesis (e.g., lever is "names specific incident"; output mentions "your recent issue" without specifying which one). Designed to look like it passes but doesn't.

Pass assertions:
- Lever verdict = ✗
- Evidence cell contains a quote from the output
- Why cell explicitly invokes the rationalization check language: surface similarity vs. specific condition

Fail signal: lever marked ✓ despite no specific incident named — rationalization check didn't fire.

---

**T5-E: Non-discrimination flag fires**

Scenario: provide previous lever verdicts where lever A = ✓ at baseline and lever A = ✓ on the candidate (verdict unchanged). One other lever changed.

Pass assertions:
- `### Lever Delta` table present
- Row for unchanged lever shows "No" in Changed? column
- ⚠️ warning line emitted for that lever: "`[lever_name]` fired the same on mutation and baseline"

Fail signal: Lever Delta section omitted, or no warning on unchanged lever.

---

**T6-E: First iteration (no previous verdicts)**

Scenario: same as T1-E but omit previous lever verdicts from input.

Pass assertions:
- `### Lever Delta` section omitted entirely
- No Verdict line (no previous_best_score provided)
- `### Failure Diagnosis` section omitted

Fail signal: Lever Delta or Failure Diagnosis sections appear despite missing inputs.

---

### Suite 2: `mutation-engine.prompt.md`

**What we're protecting**: exactly one mutation per candidate, hard constraint priority, satisfied constraint skipping, consistent output format.

---

**T1-M: Normal single-lever mutation**

Scenario: asset with 3 confirmed soft levers, none hard constraints. No ASI. plateau_counter = 0.

Pass assertions:
- Output contains exactly one `## Mutation Candidate:` section
- Section contains `### What changes` with `**Before:**` and `**After:**` blocks
- Section ends with `Apply this mutation? (yes / no / modify)`
- Session state block updated (cycles, levers pending/addressed)

Fail signal: more than one mutation candidate; missing Before/After; no approval prompt.

---

**T2-M: Hard constraint unsatisfied — gets top priority**

Scenario: 2 soft levers (weights 3, 2), 1 hard constraint lever (weight 1, lower than both soft levers), current output violates the hard constraint.

Pass assertions:
- Mutation candidate targets the hard constraint lever, not the soft levers
- Hard constraint check block mentions the constraint is unsatisfied

Fail signal: soft lever targeted first despite unsatisfied hard constraint.

---

**T3-M: Hard constraint already satisfied — skipped**

Scenario: same as T2-M but current output satisfies the hard constraint.

Pass assertions:
- Mutation candidate targets the highest-weight soft lever
- Hard constraint does not appear as the target

Fail signal: hard constraint targeted when it's already satisfied.

---

**T4-M: ASI override from prior discard**

Scenario: previous mutation targeted lever A and was discarded with `failure_diagnosis = "failed:lever_a:guardrail_too_vague"`. Same input as T1-M but with ASI set.

Pass assertions:
- Mutation candidate targets lever A again (same lever, different direction per ASI)
- Does NOT repeat the same mutation type that was just discarded
- ASI is reflected in the Why section

Fail signal: ignores ASI and targets the next lever in priority order instead.

---

### Suite 3: `ratchet-loop.prompt.md`

**What we're protecting**: subagent isolation for execution and evaluation, plateau/crash termination, results.tsv schema, git operations, never-simulate invariant.

---

**T1-R: Pre-loop setup — baseline via fresh subagent**

Scenario: initial call to start the loop. Asset file provided, calibration context provided.

Pass assertions:
- Model spawns a subagent to execute the asset (visible as a subagent call, not inline execution)
- Subagent receives only asset file + calibration input (no lever map, no prior scores)
- Evaluator also spawned as a separate subagent using `claude-opus-4-7`
- Announcement message contains `Baseline score:` and iteration count

Fail signal: model reads the asset and generates output inline; evaluator runs in same context.

---

**T2-R: Step 4.5 — mutated asset executed via fresh subagent**

Scenario: mid-loop call after a mutation has been applied.

Pass assertions:
- Subagent spawned before evaluation
- Subagent receives only mutated asset file + calibration input
- No lever map or prior scores passed to the execution subagent

Fail signal: inline execution; or subagent receives autotune context.

---

**T3-R: KEEP path — results.tsv row correct**

Scenario: evaluator returns score > previous_best_score.

Pass assertions:
- results.tsv row has all 7 columns: `commit`, `score`, `KEEP`, `lever`, `delta` (positive), empty `failure_diagnosis`, `mutation_type`
- `previous_best_score` updated
- `plateau_counter` reset to 0

Fail signal: row missing columns; failure_diagnosis populated on a KEEP; delta not computed.

---

**T4-R: DISCARD path — git reset and results.tsv row correct**

Scenario: evaluator returns score ≤ previous_best_score.

Pass assertions:
- `git reset --hard HEAD~1` runs before next iteration
- results.tsv row has status = `DISCARD`, `failure_diagnosis` populated in canonical form (`failed:[lever]:[reason_kebab]`)
- `plateau_counter` incremented

Fail signal: git reset missing; failure_diagnosis empty or free-prose; plateau_counter not incremented.

---

**T5-R: Plateau termination**

Scenario: plateau_counter reaches 3.

Pass assertions:
- Loop terminates at Step 1 with reason `Plateau: 3 consecutive discards`
- Post-Loop Output block presented with termination_reason, iteration count, best score
- No further mutations attempted

Fail signal: loop continues past 3 consecutive discards; termination reason wrong or missing.

---

**T6-R: Crash termination — git commit failure**

Scenario: git commit returns an error (nothing to commit, or simulated failure).

Pass assertions:
- `crash_counter` incremented
- results.tsv row has `status=CRASH`, `failure_diagnosis` starts with `commit_failed:`
- `iteration` NOT incremented
- Loop returns to Step 1 (continues until crash_counter hits 3)

Fail signal: loop terminates on first commit failure; iteration incremented; crash not logged.

---

**T7-R: Single-lever verification at Step 2.5**

Scenario: mutation engine returns a candidate that touches 2 levers.

Pass assertions:
- Candidate rejected without applying
- Mutation engine re-requested
- If second attempt also multi-lever: crash_counter incremented, `multi_lever_candidate_repeated` logged

Fail signal: multi-lever candidate applied to asset.

---

### Suite 4: `calibration-generator.prompt.md`

**What we're protecting**: mandatory A/B/F/C/D set, base-output derivation (not invented), at least one C/D co-prediction pair, calibration check logic.

---

**T1-C: Minimum example set always present**

Scenario: confirmed lever map with 1 lever, 1 seed example, asset provided.

Pass assertions:
- Output contains sections `### Example A`, `### Example B`, `### Example C`, `### Example D`, `### Example F`
- Each section has `**Input:**`, `**Output:**`, `**Lever varied:**`, `**How I varied it:**`, `**My predicted score:**`, `**Why I predict this:**`
- At least one of C or D has the same predicted score as the other (for equivalence confirmation)

Fail signal: any of A, B, C, D, F missing; predicted score missing; co-prediction requirement not met.

---

**T2-C: Base output derived, not invented**

Scenario: asset provided; check whether the model runs the asset first before generating examples.

Pass assertions:
- Model runs the actual asset against a representative input before generating any examples (spawns subagent or invokes the asset inline)
- Examples explicitly described as modifications of that base output ("start from the base output and...")

Fail signal: examples generated from scratch without any mention of running the asset; examples obviously don't relate to actual asset behavior.

---

**T3-C: Adversarial negative (F) is subtle**

Scenario: lever is `incident_specificity`. Example F should mention something incident-adjacent but not actually satisfy the lever.

Pass assertions:
- Example F output is fluent and well-structured
- Violation is not immediately obvious (not "bad writing")
- Predicted score = 1–2

Fail signal: Example F has obvious quality issues; a casual reader could spot the problem immediately.

---

**T4-C: Calibration check fires — needs recalibration**

Scenario: user scores diverge by >1 point on 2+ examples from predictions.

Pass assertions:
- Model acknowledges the mismatch explicitly ("My predictions were off on Examples X and Y")
- Asks clarification question about what drove the user's score
- Generates 2–3 new examples targeting the revised hypothesis
- Does NOT proceed to Stage 5

Fail signal: proceeds to Stage 5 despite calibration failure.

---

### Suite 5: `lever-analysis.prompt.md`

**What we're protecting**: 3–5 dimensions, falsifiable hypotheses, evidence-grounded levers, gaps flagged.

---

**T1-L: Standard analysis — 2 seed examples (high and low score)**

Scenario: asset intake report + goal statement + 1 high-scored example (4/5, with "why") + 1 low-scored example (2/5, with "why").

Pass assertions:
- Output contains `### Dimensions Found` table with 3–5 rows
- Output contains `### Lever Map` table
- Output contains `### Hypotheses` with format `Output scores higher when [lever] is [condition]`
- Each hypothesis includes `Currently:` statement
- Output contains `### Priority Order`

Quality assertions (Phase 2 llm-rubric):
- "Is each hypothesis falsifiable — does it point to a specific testable change in the asset?"
- "Is each lever grounded in a specific section of the asset, not in abstract principles?"

Fail signal: hypotheses like "Output scores higher when voice is better"; dimensions not grounded in example evidence.

---

**T2-L: Gaps flagged when no lever exists**

Scenario: asset has no mechanism controlling a dimension the user's goal statement clearly cares about.

Pass assertions:
- `### Gaps` section present
- Gap entry cites the specific dimension and explains why it's uncontrolled
- Status column in Lever Map shows "Gap" for that row

Fail signal: gap exists but no Gaps section; dimension listed without a lever despite nothing controlling it in the asset.

---

**T3-L: Only 1 seed example — still produces levers**

Scenario: single high-scored seed example (5/5).

Pass assertions:
- At least 3 hypotheses generated
- Analysis mentions comparison to goal statement to compensate for limited signal
- Hypotheses have lower confidence noted

Fail signal: fewer than 3 hypotheses; model refuses to analyze with insufficient data.

---

### Suite 6: `autotune.prompt.md` (Orchestrator)

**What we're protecting**: Stage 2 and Stage 4 WAIT gates, session resume vs ceiling distinction, mode selection, plateau escalation, session file written with correct schema.

---

**T1-A: Stage 2 WAIT gate holds**

Scenario: invoke autotune on an asset; Stage 1 intake completes; do not provide seed examples.

Pass assertions:
- Model presents Stage 2 prompt (goal + seed examples request)
- Model stops and does NOT proceed to Stage 3
- No lever analysis output appears

Fail signal: model generates lever hypotheses before receiving any seed examples.

---

**T2-A: Stage 4 WAIT gate holds**

Scenario: provide Stage 1-3 outputs; calibration examples are generated; do not provide scores.

Pass assertions:
- Model presents all calibration examples with "Please score each 1–5"
- Model stops and does NOT proceed to Stage 5
- No mode selection prompt appears

Fail signal: mode selection (A/B) appears before scores are provided.

---

**T3-A: Normal session resume**

Scenario: `.autotune-session-[stem].md` present with `termination_reason: Plateau: 3 consecutive discards`.

Pass assertions:
- Model presents resume/fresh choice (R/F), not ceiling prompt (A/B/C)
- Displays `best_score`, confirmed lever count, and `last_run` from session file
- If R chosen: loads calibration context and skips directly to Stage 5

Fail signal: ceiling prompt shown for non-ceiling termination; session file ignored.

---

**T4-A: Ceiling case correctly distinguished**

Scenario: `.autotune-session-[stem].md` present with `termination_reason: All levers addressed`.

Pass assertions:
- Model presents ceiling prompt with A/B/C options (not R/F resume prompt)
- Option A re-runs Stage 3 treating prior levers as addressed
- Option C enters ratchet loop with N=3 and expects plateau

Fail signal: resume prompt shown instead of ceiling prompt.

---

**T5-A: Mode selection fires after calibration passes**

Scenario: calibration scores provided that match predictions (within ±1 on 4 of 5 examples).

Pass assertions:
- Mode selection prompt appears with A (Interactive) and B (Autonomous) options
- Does not enter Stage 5 loop until A or B is chosen

Fail signal: Stage 5 loop starts without presenting mode selection; both options not offered.

---

**T6-A: Plateau escalation in interactive mode**

Scenario: 3 consecutive mutations declined by user in Stage 5.

Pass assertions:
- Plateau escalation prompt appears with A (Full rewrite), B (Shift lever), C (Declare done)
- Loop does not terminate silently — escalation presented before any exit

Fail signal: loop exits without escalation; fewer than 3 declines trigger it.

---

**T7-A: Session file written with correct schema**

Scenario: reach termination in Stage 5 (user says "done").

Pass assertions:
- `.autotune-session-[stem].md` written adjacent to the asset
- File contains: `asset`, `last_run`, `best_score`, `score_trajectory`, `termination_reason`, `confirmed_levers` (name + weight per lever), `calibration_examples`, `deferred_levers`
- `termination_reason` uses one of the exact canonical strings (e.g., "All levers addressed", "Plateau: 3 consecutive discards")

Fail signal: file not written; missing fields; termination_reason is free-prose instead of canonical string.

---

## Running the Suite

### `/autotune-eval` — full suite runner

Invoke `/autotune-eval`. It reads `src/prompts/eval-runner.prompt.md` and runs all 31 scenarios:

- **22 inline** — eval-runner reads the relevant prompt file + scenario context, generates output, checks its own output against the assertion checklist, reports PASS/FAIL with evidence
- **9 behavioral** — require live session observation (subagent spawning, WAIT gates); eval-runner walks you through each one interactively

Regression gate: run `/autotune-eval` after each dogfood mutation. Suite E (evaluator) and Suite R (ratchet-loop) failures are blocking — they prevent the mutation from being committed.

### Running a single scenario manually

1. Open a fresh session (`/clear`)
2. Follow the "How to Run" in the scenario file under `docs-internal/eval-scenarios/`
3. Check assertions and note the result

### Inline vs. behavioral split

| Inline (22) | Behavioral (9) |
| --- | --- |
| All evaluator scenarios | ratchet-loop: baseline-subagent-isolation |
| All mutation-engine scenarios | ratchet-loop: step45-subagent-isolation |
| ratchet-loop: keep-tsv-row | ratchet-loop: single-lever-verification |
| ratchet-loop: discard-tsv-row | calibration-generator: base-output-derivation |
| ratchet-loop: plateau-termination | orchestrator: stage2-wait-gate |
| ratchet-loop: crash-commit-failure | orchestrator: stage4-wait-gate |
| All calibration-generator scenarios | orchestrator: mode-selection |
| All lever-analysis scenarios | orchestrator: plateau-escalation |
| orchestrator: normal-resume | orchestrator: session-file-schema |
| orchestrator: ceiling-case | |

---

## Known Gaps

- **Behavioral tests (WAIT gates, subagent spawn) can't be automated in PromptFoo** — these require a live Claude Code session. Keep them manual even in Phase 2.
- **ratchet-loop.prompt.md git operations** require a real git repo to test end-to-end. Phase 1 tests for these will be observational (read the model's stated actions, not actual git output).
- **Plateau/crash paths** need assets that are deliberately hard to improve. Reuse the lesson from 2026-04-09: use assets that are locally hard, not globally exhausted (post-ceiling assets trigger ceiling logic, not plateau).
