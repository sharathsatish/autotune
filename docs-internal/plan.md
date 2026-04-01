# Autotune Build Plan

*Last updated: 2026-03-31*

---

## Context

Autotune is a human-in-the-loop bootstrapper for tuning AI assets (prompts, skills, agents, instructions, scripts, hooks, workflows, orchestrators). The core insight: before you can run a mutation loop, you need a calibrated evaluator — and building that evaluator is the hard part. Autotune uses the human as ground truth and works backward from their judgments via active learning.

The 5-stage skill (Intake → Seed Examples → Lever Analysis → Calibration → Autotune Loop) is complete. This plan covers the next build phase, grounded in ecosystem research on autoresearch, autocontext, textgrad, and the ai-asset-taxonomy.

Research artifacts: `research/ecosystem-synthesis-2026-03-31.md` is the authoritative source for pattern-to-design mappings.

---

## What's Built

| Artifact | Status |
|---|---|
| `SKILL.md` — slash command entry point | ✓ Done |
| `autotune.prompt.md` — 5-stage orchestration | ✓ Done |
| `prompts/asset-intake.prompt.md` — Stage 1 | ✓ Done |
| `prompts/lever-analysis.prompt.md` — Stage 3 | ✓ Done |
| `prompts/calibration-generator.prompt.md` — Stage 4 | ✓ Done |
| `prompts/mutation-engine.prompt.md` — Stage 5 mutations | ✓ Done |
| `prompts/evaluator.prompt.md` — Stage 5 scoring | ✓ Done |
| `research/ecosystem-synthesis-2026-03-31.md` — cross-cutting synthesis | ✓ Done |

---

## What to Build — Prioritized

### 1. Autonomous Ratchet Loop for Stage 5
**Status**: Not started  
**Priority**: Highest — biggest value unlock  
**Blocks**: Nothing. Requires synthesis to be complete (✓).

**What**: After calibration succeeds, offer two modes at the start of Stage 5:
- **Interactive** (current): human approves each proposed mutation before it's applied
- **Autonomous**: agent runs N iterations unattended — propose → commit → evaluate → keep or `git reset` → log → repeat — then pauses for human batch review

**Autonomous mode mechanics**:
- Each mutation is committed before evaluation (same as autoresearch)
- Evaluation uses the confirmed binary criteria from Stage 4
- Keep: score improved vs. previous best → advance
- Reset: `git reset --hard HEAD~1` → log as discard
- Produces `results.tsv` (untracked): `commit | score | status | description`
- Pauses after N iterations (default 10) or 3 consecutive discards (plateau)
- Hard stop on 3 consecutive crashes

**New file**: `prompts/ratchet-loop.prompt.md`  
**Updates**: `autotune.prompt.md` (mode selection prompt after Stage 4 completion)

**Implementation constraints** (from reading the files):
- `ratchet-loop.prompt.md` must explicitly override the "never apply automatically" rule in `mutation-engine.prompt.md` — both are read in the same session; without an override, Claude will follow the more restrictive rule
- Mode selection insert point: end of Stage 4, after calibration check passes ("Proceed to Stage 5")
- Ratchet loop must maintain its own plateau counter (integer) — the plateau condition in `mutation-engine.prompt.md` is implicit/prose and not exposed as a variable
- Ratchet loop must pass "previous best score" as an input to the evaluator — evaluator has no concept of this today

---

### 2. Evaluator Hardening
**Status**: Not started  
**Priority**: High — reduces reward hacking risk  
**Blocks**: Nothing (can ship independently of #1)

**What**: Two changes to `evaluator.prompt.md`:

**2a. Binary criteria as primary output** (not holistic 1–5):
- Each confirmed lever becomes a binary pass/fail criterion
- Composite score = `sum(binary_weights of passing levers) / total_weight`
- Emits per-lever verdict: `lever_name: PASS/FAIL — [one-sentence ASI]`
- The ASI (Actionable Side Info, from textgrad) feeds the mutation engine's next proposal

**Implementation note**: `evaluator.prompt.md` already does binary per-lever scoring in Step 2. Don't restructure it — extend the output format to add ASI per failing lever and failure diagnosis on discard ("failed because [criterion] — try [direction]"). Also add "previous best score" to the Inputs Expected section.

**2b. Meta-evaluation pass**:
- After scoring, check: "Did each criterion fire differently on the mutation vs. the baseline?"
- Criteria that fire identically on both → non-discriminating → flag for lever model revision
- Human sees: "Warning: `tone_register` did not discriminate — consider revising this lever"

**Optional (Phase 2)**: Deterministic script hook — if `autotune-eval.sh` exists next to the asset, run it and use its `score: <float>` stdout output for objective dimensions.

**Updates**: `prompts/evaluator.prompt.md`, `prompts/calibration-generator.prompt.md` (add adversarial negative requirement)

---

### 3. Session Flywheel
**Status**: Not started  
**Priority**: Medium — enables compounding value  
**Blocks**: Nothing, but more useful once #1 and #2 are in place

**What**: At the end of every session, autotune writes `.autotune-session.md` adjacent to the asset:

```yaml
asset: path/to/asset.md
last_run: 2026-03-31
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
**Status**: Not started  
**Priority**: Medium — polish, relatively small  
**Blocks**: Nothing; most useful once #1 is in place

**What**: After 3 consecutive mutations with <0.2 score delta (all discards), escalate:
> "We've hit a plateau. Options: (A) Full rewrite — hand the asset to Opus with calibration context, (B) Shift focus to a deferred lever, (C) Declare done and write the session summary."

**Updates**: `autotune.prompt.md` (plateau detection logic), `prompts/mutation-engine.prompt.md` (expose plateau counter)

---

## Build Sequence

```
Week 1:
  [1] Autonomous ratchet loop    — biggest value, synthesis done
  [2] Evaluator hardening        — binary criteria, meta-eval, ASI

Week 2:
  [3] Session flywheel           — compounding calibration
  [4] Plateau breaker            — polish
```

---

## Files to Change

| File | Change | Item |
|---|---|---|
| `prompts/ratchet-loop.prompt.md` | New — autonomous Stage 5 mode | #1 |
| `autotune.prompt.md` | Add mode selection after Stage 4; plateau detection; session resume check | #1, #3, #4 |
| `prompts/evaluator.prompt.md` | Binary criteria primary; meta-eval pass; ASI per lever | #2 |
| `prompts/calibration-generator.prompt.md` | Require adversarial negative in calibration set | #2 |
| `prompts/mutation-engine.prompt.md` | Expose plateau counter; accept ASI from evaluator | #1, #4 |
| `.autotune-session.md` | New spec (written by autotune, not tracked) | #3 |

---

## Deferred (Phase 2)

- **Worked example in evaluator.prompt.md** — add one complete 7-section evaluation showing all output sections populated with realistic content; helps calibrate model to follow the template correctly. Discovered during dogfood run 2026-04-01.
- **Pareto frontier tracking** in Stage 5 — track non-dominated candidates across levers; surfaces quality-vs-conciseness tradeoffs
- **Deterministic eval script hook** — `autotune-eval.sh` sidecar for objective dimensions
- **Collection mode** — `@prompts/` folder input; calibration amortizes across a set of related assets
- **Text gradient mutation direction** — use ASI directly to guide the mutation engine toward specific fixes (restructure `mutation-engine.prompt.md`)
- **Component sensitivity credit assignment** — which levers historically drove score deltas; needs multi-session data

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
| Ratchet loop | Invoke autonomous mode on `prompts/evaluator.prompt.md` (dogfood). Verify `results.tsv` written, mutations are git-traceable, reset correctly undone. |
| Evaluator hardening | Run existing calibration examples through updated evaluator. Binary scores should match human scores from design session. |
| Adversarial negative | Include a superficially-good but criterion-failing output in Stage 4. Verify evaluator fails it. |
| Session flywheel | Close and reopen autotune on same asset. Verify calibration context loads and resume is offered. |
| Plateau breaker | Provide a deliberately hard-to-improve prompt. Verify escalation fires at 3rd consecutive discard. |
