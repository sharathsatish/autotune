# Autotune Eval Scenarios

Scenario inputs for the autotune regression suite. Each file is a self-contained test case for one behavior in one prompt file.

## Structure

```text
fixtures/           — shared context used across multiple scenarios
evaluator/          — evaluator.prompt.md (6 scenarios)
mutation-engine/    — mutation-engine.prompt.md (4 scenarios)
ratchet-loop/       — ratchet-loop.prompt.md (7 scenarios)
calibration-generator/ — calibration-generator.prompt.md (4 scenarios)
lever-analysis/     — lever-analysis.prompt.md (3 scenarios)
orchestrator/       — autotune.prompt.md (7 scenarios)
```

## Running the full suite

Invoke `/autotune-eval` — it reads `src/prompts/eval-runner.prompt.md` and runs all 31 scenarios:

- 22 inline (structural assertion checks)
- 9 behavioral (require a live session; the runner walks you through each)

## Running a single scenario manually

1. Open a fresh Claude Code session (or `/clear`)
2. Follow the "How to Run" instructions in the scenario file
3. Check each assertion in the checklist — mark pass ✓ or fail ✗

## Priority order for manual runs

Run higher-priority suites first — their failures block pending mutations:

1. `evaluator/` — highest regression risk; most format-sensitive
2. `ratchet-loop/` — git ops and subagent isolation; catastrophic if broken
3. `orchestrator/` — WAIT gates and resume logic
4. `mutation-engine/` — single-lever enforcement
5. `calibration-generator/` — base-output derivation
6. `lever-analysis/` — hypothesis quality

## Scenario types

**Inline (automatable)**: eval-runner generates output and checks it against assertions. Most scenarios.

**Behavioral**: require observing live Claude Code session behavior (subagent spawning, WAIT gates). Marked in each file with *Behavioral — observe tool calls and stated plan.*
