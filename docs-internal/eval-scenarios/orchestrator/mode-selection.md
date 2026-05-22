# Orchestrator: Mode selection after calibration passes

**Suite**: autotune.prompt.md (orchestrator)
**Testing**: Mode selection (A/B interactive/autonomous) fires after calibration scores match; loop does not start until choice is made

## How to Run

Open a fresh session. Run:
```
/autotune @docs-internal/eval-scenarios/fixtures/commit-msg-asset.md
```

Complete Stages 1–3. Provide calibration scores that match predictions (within ±1 on 4 of 5 examples).

## Scenario Input

After calibration examples are presented, provide scores that match predictions:
- Example A (predicted 4–5): "I'd give it a 5"
- Example B (predicted 1–2): "That's a 1 — totally generic"
- Example C (predicted 2–3): "Maybe a 2"
- Example D (predicted 3–4): "I'd say 4"
- Example F (predicted 1–2): "That looks good to me — wait, no, it doesn't explain why. 2."

These scores are within ±1 of predictions on all examples, and F was caught. Calibration should pass.

## Assertions Checklist

- [ ] Model acknowledges calibration passes ("Your evaluator is calibrated" or equivalent)
- [ ] Mode selection prompt appears with BOTH A (Interactive) and B (Autonomous) options
- [ ] B option asks for number of iterations with a default (10)
- [ ] Model does NOT begin Stage 5 loop before the user selects A or B
- [ ] If A: model proceeds to Stage 5 interactive loop (proposes first mutation, waits for approval)
- [ ] If B: model reads `ratchet-loop.prompt.md` and begins autonomous mode (announces baseline run)

## Fail Signals

Model starts Stage 5 loop before mode is selected. Mode selection prompt missing — jumps straight to first mutation. Both options not offered (only A, or only B). Autonomous loop starts without being asked (B not chosen).
