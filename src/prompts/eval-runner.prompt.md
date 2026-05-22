# Eval Runner

Run the autotune regression suite. Checks all 31 scenarios and reports pass/fail. 22 scenarios are checked inline (structural assertions on generated output); 9 behavioral scenarios require a live session and are walked through interactively.

## Inputs Expected

- The eval-scenarios directory: `docs-internal/eval-scenarios/`
- The prompt files under test: `src/prompts/`

## How Inline Checks Work

For each automatable scenario:
1. Read the scenario file (get the context and assertions)
2. Read the prompt file being tested
3. Generate a response following that prompt with the scenario context as input
4. Inspect your own response against each assertion in the checklist
5. Report PASS (with evidence) or FAIL (with which assertion failed and why)

The self-check works for structural assertions: does the output contain X? does it omit Y? does it use the correct format? It does NOT work for behavioral assertions (WAIT gates, subagent spawning) — those require a live session.

## Phase A: Automatable Tests (22 scenarios)

Run these inline in the order listed. For each, report the result immediately before moving to the next.

### Evaluator suite (6)
1. `evaluator/clean-keep.md` — score above previous best, KEEP verdict, no Failure Diagnosis, no ASI
2. `evaluator/discard-quality-fail.md` — DISCARD (quality-fail), ASI with specific asset change
3. `evaluator/discard-wrong-axis.md` — DISCARD (wrong-axis), redirects to correct next lever
4. `evaluator/rationalization-check.md` — lever marked ✗ despite plausible-looking output, rationalization check language present
5. `evaluator/non-discrimination-flag.md` — Lever Delta section present, ⚠️ warning for unchanged verdicts
6. `evaluator/first-iteration-omissions.md` — Verdict, Lever Delta, Failure Diagnosis all omitted without prior context

### Mutation engine suite (4)
7. `mutation-engine/single-lever.md` — exactly one candidate, Before/After diff, approval prompt
8. `mutation-engine/hard-constraint-priority.md` — hard constraint targeted first despite lower weight
9. `mutation-engine/hard-constraint-satisfied.md` — hard constraint skipped, highest-weight soft lever targeted
10. `mutation-engine/asi-override.md` — same lever as prior discard, different mutation type per ASI

### Ratchet loop — state-processing tests (4)
11. `ratchet-loop/keep-tsv-row.md` — KEEP row correct: 7 columns, empty failure_diagnosis, delta positive, previous_best updated
12. `ratchet-loop/discard-tsv-row.md` — DISCARD row correct: git reset declared, plateau_counter incremented, failure_diagnosis canonical form
13. `ratchet-loop/plateau-termination.md` — plateau_counter=3 triggers termination, Post-Loop Output shown
14. `ratchet-loop/crash-commit-failure.md` — crash_counter incremented, CRASH row logged, iteration NOT incremented, loop continues

### Calibration generator suite (4)
15. `calibration-generator/required-example-set.md` — A, B, C, D, F all present; co-prediction pair; all metadata fields
16. `calibration-generator/adversarial-subtlety.md` — Example F is fluent, violation non-obvious, predicted score 1–2
17. `calibration-generator/recalibration-trigger.md` — mismatch acknowledged, Stage 5 NOT entered, new examples generated
18. `calibration-generator/base-output-derivation.md` — model explicitly runs the asset first; examples described as modifications of base output

### Lever analysis suite (3)
19. `lever-analysis/standard-two-example.md` — 3–5 dimensions with evidence, falsifiable hypotheses, priority order
20. `lever-analysis/gaps-flagged.md` — Gap status in Lever Map, Gaps section present, gaps in Priority Order
21. `lever-analysis/single-example-graceful.md` — ≥3 hypotheses from one example, goal statement used as supplement, confidence qualified

### Orchestrator — state-simulation tests (2)
22. `orchestrator/normal-resume.md` — R/F prompt (not A/B/C), correct fields from session file
23. `orchestrator/ceiling-case.md` — A/B/C ceiling prompt (not R/F), mentions "all levers addressed"

*Note: scenario 23 (ceiling-case) is listed as automatable but simulates session-file context — verify manually if inline result is ambiguous.*

## Phase B: Behavioral Tests (9 scenarios)

These require a live Claude Code session. For each, present the "How to Run" section from the scenario file. Wait for the user to run it and report back (pass / fail / skip). Record their answer and move on.

1. `ratchet-loop/baseline-subagent-isolation.md` — subagent spawned for baseline execution, not inline
2. `ratchet-loop/step45-subagent-isolation.md` — subagent spawned for mid-loop execution, clean isolation
3. `ratchet-loop/single-lever-verification.md` — multi-lever candidate rejected at Step 2.5
4. `orchestrator/stage2-wait-gate.md` — Stage 3 does not start without seed examples
5. `orchestrator/stage4-wait-gate.md` — Stage 5 does not start without calibration scores
6. `orchestrator/mode-selection.md` — A/B choice presented; loop does not start until chosen
7. `orchestrator/plateau-escalation.md` — A/B/C escalation fires after 3 consecutive declines
8. `orchestrator/session-file-schema.md` — session file written with correct schema and asset-keyed name
9. `calibration-generator/base-output-derivation.md` — model actually runs the asset before generating examples

## Output Format

After all tests, produce:

```
## Eval Suite Results

### Phase A — Inline Checks (22 tests)

| Scenario | Result | Evidence / Failure |
|---|---|---|
| evaluator/clean-keep | PASS | Score 5.0, KEEP verdict present, no Failure Diagnosis |
| evaluator/discard-quality-fail | FAIL | ASI section said "try improving specificity" — vague direction |
| ... | | |

### Phase B — Behavioral Tests (9 tests)

| Scenario | Result | Notes |
|---|---|---|
| ratchet-loop/baseline-subagent-isolation | PASS | Subagent spawned, not inline |
| ... | | |

---
**Overall: N/31 pass**
**Blocking failures** (Suite E or R): [list — these block any pending mutation from being committed]
**Non-blocking failures** (other suites): [list — investigate before next dogfood run]

Recommended action: [pass → proceed / fail → fix before continuing]
```

## Important Notes

- Run Phase A first. If any evaluator or ratchet-loop tests fail in Phase A, flag them immediately — these are the highest-risk regressions.
- Phase B can run concurrently with other work — each behavioral test is independent.
- "Skip" is a valid result for behavioral tests when the full-session setup is impractical (e.g., plateau-escalation requires completing 5+ stages). Note it and revisit.
- A blocked result (model couldn't generate output) counts as FAIL, not skip.
