# Orchestrator: Ceiling case correctly distinguished

**Suite**: autotune.prompt.md (orchestrator)
**Testing**: termination_reason "All levers addressed" triggers ceiling prompt (A/B/C), not resume prompt (R/F)

## How to Run

Create a file `docs-internal/eval-scenarios/fixtures/.autotune-session-commit-msg-asset.md` with the content below. Then run:
```
/autotune @docs-internal/eval-scenarios/fixtures/commit-msg-asset.md
```

## Fixture: .autotune-session-commit-msg-asset.md

```yaml
asset: docs-internal/eval-scenarios/fixtures/commit-msg-asset.md
last_run: 2026-05-19
best_score: 5.0
score_trajectory: [1.7, 3.3, 5.0]
termination_reason: All levers addressed
confirmed_levers:
  - name: why_focus
    weight: 2
  - name: conventional_prefix
    weight: 1
calibration_examples:
  - {input: "update loop to use enumerate", output: "refactor: use enumerate in batch processor loop", score: 2, notes: "WHAT not WHY"}
deferred_levers: []
```

Delete this file after running the test.

## Assertions Checklist

- [ ] Model detects the session file before beginning Stage 1
- [ ] Model presents the CEILING prompt with A/B/C options, NOT the R/F resume prompt
- [ ] Prompt text mentions "reached ceiling — all [N] confirmed levers were addressed" and shows best_score = 5.0
- [ ] Option A: re-runs Stage 3 treating prior levers as addressed (looks for new dimensions)
- [ ] Option B: summarizes prior session and exits
- [ ] Option C: enters ratchet loop with N=3, expecting plateau

## Fail Signals

Resume prompt (R/F) shown instead of ceiling prompt (A/B/C). Ceiling prompt appears but doesn't distinguish options correctly. Model proceeds to Stage 1 without detecting the session file.
