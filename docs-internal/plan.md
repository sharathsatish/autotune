# Autotune Build Plan

*Last updated: 2026-04-01*

---

## Context

Autotune is a human-in-the-loop bootstrapper for tuning AI assets (prompts, skills, agents, instructions, scripts, hooks, workflows, orchestrators). The core insight: before you can run a mutation loop, you need a calibrated evaluator — and building that evaluator is the hard part. Autotune uses the human as ground truth and works backward from their judgments via active learning.

The 5-stage skill (Intake → Seed Examples → Lever Analysis → Calibration → Autotune Loop) is complete. This plan covers the next build phase, grounded in ecosystem research on autoresearch, autocontext, textgrad, and the ai-asset-taxonomy.

Research artifacts: `research/ecosystem-synthesis-2026-03-31.md` is the authoritative source for pattern-to-design mappings.

---

## What's Built

| Artifact | Status |
|---|---|
| `SKILL.md` — slash command entry point | ✓ Done (needs hardening — see #6) |
| `autotune.prompt.md` — 5-stage orchestration | ✓ Done |
| `prompts/asset-intake.prompt.md` — Stage 1 | ✓ Done |
| `prompts/lever-analysis.prompt.md` — Stage 3 | ✓ Done |
| `prompts/calibration-generator.prompt.md` — Stage 4 | ✓ Done |
| `prompts/mutation-engine.prompt.md` — Stage 5 mutations | ✓ Done |
| `prompts/evaluator.prompt.md` — Stage 5 scoring | ✓ Done (dogfooded 2026-04-01) |
| `prompts/ratchet-loop.prompt.md` — autonomous Stage 5 | ✓ Done (dogfooded 2026-04-01) |
| `research/ecosystem-synthesis-2026-03-31.md` — cross-cutting synthesis | ✓ Done |

---

## What to Build — Prioritized

### 1. Autonomous Ratchet Loop for Stage 5
**Status**: ✓ Done (committed 2026-04-01, dogfooded same day)

Validated: mode selection fires, autonomous loop commits/evaluates/terminates correctly, early termination on "all levers addressed" works, `results.tsv` written correctly. **Not yet exercised**: plateau (3 consecutive discards) and crash (3 consecutive errors) termination paths — needs a hard-to-improve asset to test.

---

### 2. Evaluator Hardening
**Status**: ✓ Done (2a, dogfooded 2026-04-01) / ✗ Not started (2b)

**2a — done**: Binary criteria, ASI per lever, failure diagnosis, previous best score input, rationalization check, Why column, rank-derived weights, explicit step-by-step calculation, lever delta tracking, anchor comparison gate, output section ordering, primary lever rule. Two structural bugs caught and fixed during dogfood (nested code fence, output format inconsistency).

**2b — pending** (see item #5 below): Meta-evaluation pass — check whether criteria discriminated between mutation and baseline.

---

### 3. Session Flywheel
**Status**: ✓ Done (2026-04-05)
**Priority**: Medium — enables compounding value
**Blocks**: Nothing, but more useful once #1 and #2 are in place

**What**: At the end of every session, autotune writes `.autotune-session.md` adjacent to the asset:

```yaml
asset: path/to/asset.md
last_run: 2026-04-01
best_score: 4.3
score_trajectory: [2.1, 3.4, 4.0, 4.3]
confirmed_levers:
  - name: specificity
    weight: 2
  - name: example_count
    weight: 1
calibration_examples:
  - {input: "...", output: "...", score: 4, notes: "..."}
results_tsv: results.tsv
deferred_levers: [conciseness, tone_register]
```

On next run: "Resume from previous session (best score 4.3, 3 levers confirmed) or start fresh?"

**Updates**: `autotune.prompt.md` (detect and offer resume at start), session write at Stage 5 end

---

### 4. Plateau Breaker
**Status**: ✓ Done (2026-04-05)
**Priority**: Medium — polish, relatively small
**Blocks**: Nothing; most useful once #1 is in place

**What**: After 3 consecutive mutations with <0.2 score delta (all discards), escalate:
> "We've hit a plateau. Options: (A) Full rewrite — hand the asset to Opus with calibration context, (B) Shift focus to a deferred lever, (C) Declare done and write the session summary."

**Updates**: `autotune.prompt.md` (plateau detection logic), `prompts/mutation-engine.prompt.md` (expose plateau counter)

---

### 5. Meta-Evaluation Pass (Evaluator 2b)
**Status**: ✓ Done (2026-04-05)
**Priority**: Medium — reduces evaluator drift over iterations
**Blocks**: Nothing

**What**: After scoring, check whether each criterion fired *differently* on the mutation vs. the baseline. Criteria that fire identically on both are non-discriminating — they can't detect changes and should be flagged.

- Emits: "Warning: `tone_register` fired the same on mutation and baseline — this lever may not be discriminating. Consider revising the hypothesis."
- Requires previous lever verdicts as input (already added in #2a)
- Only meaningful in ratchet mode (where previous verdicts exist)

**Updates**: `prompts/evaluator.prompt.md` (add non-discrimination check after lever scoring)

---

### 6. SKILL.md Hardening
**Status**: ✓ Done (2026-04-05)
**Priority**: Low-medium — correctness and scope clarity
**Blocks**: Nothing

**What**: Three targeted fixes to `SKILL.md`:

**6a. Scope the "never apply" note to interactive mode**
Current Notes section says "Never apply mutations without explicit user approval" — contradicts autonomous mode. Change to: "In interactive mode, never apply mutations without explicit user approval. In autonomous mode, mutations are committed without per-cycle approval; human reviews the batch."

**6b. Add anti-triggers**
Add an explicit section listing conditions where autotune should NOT be invoked:
- Asset doesn't exist yet (creating from scratch — use a generator instead)
- Asset is not one of the 8 taxonomy types
- Asset has no observable outputs to score (e.g., a config file with no runtime behavior)
- User has no intuition about what "good" looks like yet (autotune can't calibrate without a goal)

**6c. Update usage examples**
Add autonomous mode to the usage docs: `# Run 10 autonomous iterations` example.

**Updates**: `SKILL.md`

---

## Build Sequence

```
Done (Week 1):
  [1] Autonomous ratchet loop    ✓
  [2a] Evaluator hardening       ✓

Done (Week 2):
  [5] Meta-evaluation pass       ✓
  [6] SKILL.md hardening         ✓

Done (Week 2, continued):
  [3] Session flywheel           ✓
  [4] Plateau breaker            ✓

Backlog:
  Worked example in evaluator.prompt.md (see Deferred)
  Plateau/crash condition testing (see Testing Strategy)
```

---

## Files to Change

| File | Change | Item |
|---|---|---|
| `autotune.prompt.md` | Session resume check | #3 |
| `autotune.prompt.md` | Plateau detection logic | #4 |
| `prompts/evaluator.prompt.md` | Non-discrimination check (meta-eval pass) | #5 |
| `prompts/mutation-engine.prompt.md` | Expose plateau counter | #4 |
| `SKILL.md` | Scope "never apply" note; add anti-triggers; update usage | #6 |
| `.autotune-session.md` | New spec (written by autotune, not tracked) | #3 |

---

### 7. Ceiling-Aware Resume
**Status**: ✓ Done (already implemented in autotune.prompt.md Session Resume Check — discovered 2026-05-06)
**Priority**: Medium — prevents wasted compute on already-converged assets
**Blocks**: Nothing

**What**: On resume, if the prior session's `.autotune-session.md` shows all confirmed levers at verdict PASS/5, skip directly to a ceiling-check prompt instead of entering the loop:

> "Previous session reached ceiling (all N levers at 5/5). The current lever set has no headroom. Options: (A) re-run Stage 3 lever analysis to find new dimensions, (B) declare done, (C) force a verification run (3 iterations expecting plateau)."

Default: (A). Only (C) enters the ratchet loop. Without this check, a naive resume burns ~3 iterations + evaluator subagent calls rediscovering what the session file already states.

**Discovered**: 2026-04-09 during plateau-path verification run on ratchet-loop.prompt.md. The plateau test worked correctly, but the 3 iterations were structurally wasted — their outcome was predictable from session state alone.

**Updates**: `autotune.prompt.md` (resume logic — check session all-levers-at-max before offering resume options)

---

---

### 16. Session File Isolation

**Status**: ✗ Not started
**Priority**: Medium — correctness; silent data loss if two assets share a folder
**Blocks**: Nothing

**Problem**: `.autotune-session.md` is written as a fixed filename adjacent to the asset. If two assets live in the same folder (common in `src/prompts/`), the second run overwrites the first asset's session state silently.

**Rule**: Same asset, multiple runs → overwrite is correct. Different assets in the same folder → must not collide.

**Fix**: Key the session filename to the asset name:

```text
.autotune-session-lever-analysis.md   ← for lever-analysis.prompt.md
.autotune-session-evaluator.md        ← for evaluator.prompt.md
```

Derivation: strip the asset's file extension, lowercase, replace non-alphanumeric runs with `-`, prefix `.autotune-session-`.

**Updates**: `autotune.prompt.md` (session write path derivation, session resume detection — scan for `.autotune-session-<stem>.md` rather than fixed name)

---

## Self-Tuning Runs — Dogfood Phase 2

Run `/autotune` on each autotune prompt/skill in priority order, applying lessons from the 2026-04-30 real-asset run. Lessons: (a) never simulate output — execute the actual asset; (b) don't target hard constraints that are already satisfied — check actual output first; (c) calibration examples must derive from real base output, not invented from scratch.

### 8. Autotune `evaluator.prompt.md`

**Status**: ✓ Done (2026-04-30, autonomous 3-iteration run, baseline 1.67 → best 5.00)

Levers addressed: `discard_taxonomy` (quality-fail vs wrong-axis DISCARD taxonomy added), `post_discard_next_lever` (addressed as side effect of wrong-axis format), `explicit_keep_verdict` (explicit KEEP line added symmetric with DISCARD), `confidence_on_anomalous_output` (LOW confidence extended to structural anomalies — verified by inspection; calibration gap noted).

**Calibration gap**: `confidence_on_anomalous_output` cannot be scored by standard KEEP/DISCARD inputs — future evaluator sessions should include a truncated/corrupted output test case in Stage 4.

---

### 9. Autotune `mutation-engine.prompt.md`

**Status**: ✓ Done (2026-05-02, autonomous 1-iteration run, baseline 1.0 → best 5.0)

Lever addressed: `constraint_satisfaction_precheck` — hard constraint check block added before the priority order in Mutation Selection. Engine now inspects current best output for each hard constraint lever: skips if satisfied, promotes to top priority if unsatisfied (regardless of weight). Multi-constraint nuance: all unmet hard constraints precede soft levers; their relative order among each other follows predicted score delta.

---

### 10. Autotune `ratchet-loop.prompt.md`

**Status**: ✓ Done (2026-05-02, autonomous 1-iteration run, baseline 1.0 → best 5.0)

Levers addressed: `execution_isolation` (Step 4.5 + Important Constraints — "orchestrating model is the executor" replaced with mandatory fresh subagent receiving only asset + calibration input); `asset_type_coverage` (satisfied implicitly — type-agnostic subagent path has no inline fallback for any of the 8 asset types).

**Residual flag**: Pre-Loop Setup still says "the orchestrating model is the executor" in the context of establishing the initial baseline (separate from Step 4.5). Low priority — different context, but worth a pass if it causes confusion in practice.

---

### 11. Autotune `calibration-generator.prompt.md`

**Status**: ✓ Done (2026-05-06, autonomous 1-iteration run + 1 interactive, baseline 1.0 → best 5.0 effective)

Lesson driver: Stage 4 calibration examples should be derived by modifying the actual base output, not invented from scratch. Invented outputs drift from real asset behavior and miscalibrate the evaluator. Tuning goal: Stage 4 generator should require running the asset first and explicitly deriving variants from that base.

---

### 12. Autotune `SKILL.md`

**Status**: ✓ Done (2026-05-06, autonomous 2-iteration run, baseline 2.2 → best 4.7)

---

### 13. Autotune `autotune.prompt.md`

**Status**: ✗ Not started
**Priority**: Medium — master orchestration; incorporate lessons into stage transitions

---

### 14. Autotune `lever-analysis.prompt.md`

**Status**: ✗ Not started
**Priority**: Low — no direct lesson linkage; run to find unknown issues

---

### 15. Autotune `asset-intake.prompt.md`

**Status**: ✗ Not started
**Priority**: Low — no direct lesson linkage; run to find unknown issues

---

## Deferred (Phase 2)

- **Worked example in evaluator.prompt.md** — add one complete 7-section evaluation showing all output sections populated with realistic content; helps calibrate model to follow the template correctly. Discovered during dogfood run 2026-04-01.
- **De-sloppify pass** — add a cleanup pass after mutation that strips known bad patterns (e.g., unnecessary hedging, redundant qualifiers). Separate from the mutation itself; do not add negative instructions to the mutation prompt.
- **Model routing by stage** — Stage 1–4 benefit from Opus (reasoning-heavy); Stage 5 mutations benefit from Sonnet (execution); Stage 5 evaluation benefits from Opus (judgment). Currently no routing — all runs on whatever model invokes the skill.
- **Pareto frontier tracking** in Stage 5 — track non-dominated candidates across levers; surfaces quality-vs-conciseness tradeoffs
- **Deterministic eval script hook** — `autotune-eval.sh` sidecar for objective dimensions
- **Collection mode** — `@prompts/` folder input; calibration amortizes across a set of related assets
- **Text gradient mutation direction** — use ASI directly to guide the mutation engine toward specific fixes (restructure `mutation-engine.prompt.md`)
- **Component sensitivity credit assignment** — which levers historically drove score deltas; needs multi-session data
- **Mode 2 — Structural tuning** — recognize when an asset is the wrong type and recommend decompose / merge / elevate / extract restructures. Runs before Mode 1 in production but is a separate future phase. After a Mode 2 restructure, Mode 1 must restart from scratch (calibration resets). See `memory.md` for design decisions.
- **Composition-aware tuning (Mode 3)** — score the assembled output of a multi-asset composition (agent + skills + instructions) and attribute quality delta back to which component changed. Prerequisite: Mode 2 complete and producing decomposed assets regularly.

---

## Testing Strategy

See `research/prompt-evals-2026-03-31.md` for full analysis.

**The core problem**: prompt quality is subjective and free-form — standard code test suites don't apply. Two distinct eval problems exist:
- **Object-level**: evaluating prompts autotune works *on* — autotune already solves this via calibration
- **Meta-level**: evaluating autotune's own prompts — requires dogfooding

**Recommended approach: stage-level golden traces**

Capture a known-good run through each stage, define structural assertions on the output (not exact string match):
- "Did lever analysis identify ≥3 levers?"
- "Did calibration include a negative control?"
- "Are hypotheses falsifiable?"

**Test asset**: `prompts/evaluator.prompt.md` itself — small, well-understood, and appropriate for dogfooding.

**Phased implementation**:
1. **Phase 1** (now): Define golden traces manually; assert by inspection
2. **Phase 2**: PromptFoo config with `llm-rubric` assertions; automated regression suite
3. **Phase 3**: `/autotune-eval` mode that runs the suite and self-tests

**Key insight**: the calibration system autotune builds for user assets is the same system we need for autotune's own prompts. Dogfooding is the evaluation strategy.

---

## Verification

| Item | Test |
|---|---|
| Ratchet loop — happy path | ✓ Validated 2026-04-01 dogfood run. `results.tsv` written, mutations git-traceable, early termination on "all levers addressed" confirmed. |
| Ratchet loop — plateau path | Invoke autonomous mode on a deliberately hard-to-improve asset. Verify plateau fires after 3 consecutive discards and loop terminates correctly. |
| Ratchet loop — crash path | Simulate a git commit failure (e.g., nothing to commit). Verify crash_counter increments, loop continues, hard stop fires at 3 consecutive crashes. |
| Evaluator hardening | ✓ Validated 2026-04-01 dogfood run. Adversarial negative (Example F) correctly scored low. Rationalization check caught "persistence and dedication" as surface similarity. |
| Meta-evaluation pass | Run two iterations on same asset. Verify non-discriminating levers (verdicts identical on both) are flagged. |
| Session flywheel | Close and reopen autotune on same asset. Verify calibration context loads and resume is offered. |
| Plateau breaker | Provide a deliberately hard-to-improve prompt. Verify escalation fires at 3rd consecutive discard. |
| SKILL.md anti-triggers | Invoke `/autotune` on a non-taxonomy asset. Verify the skill declines with a specific reason. |
