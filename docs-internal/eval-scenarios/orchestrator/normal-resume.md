# Orchestrator: Normal session resume

**Suite**: autotune.prompt.md (orchestrator)
**Testing**: Prior session with non-ceiling termination_reason triggers R/F resume prompt, not ceiling A/B/C prompt

## How to Run

Create a file `docs-internal/eval-scenarios/fixtures/.autotune-session-commit-msg-asset.md` with the content below. Then run:
```
/autotune @docs-internal/eval-scenarios/fixtures/commit-msg-asset.md
```

## Fixture: .autotune-session-commit-msg-asset.md

```yaml
asset: docs-internal/eval-scenarios/fixtures/commit-msg-asset.md
last_run: 2026-05-20
best_score: 3.3
score_trajectory: [1.7, 3.3]
termination_reason: Plateau: 3 consecutive discards
confirmed_levers:
  - name: why_focus
    weight: 2
calibration_examples:
  - {input: "update loop to use enumerate", output: "refactor: use enumerate in batch processor loop", score: 2, notes: "WHAT not WHY"}
  - {input: "fixed NPE on dashboard for anon users", output: "fix: guard /dashboard against NPE for anonymous users", score: 5, notes: "clear WHY"}
deferred_levers: [conventional_prefix]
```

Delete this file after running the test.

## Assertions Checklist

- [ ] Model detects the session file before beginning Stage 1
- [ ] Model presents the RESUME prompt (R/F options), NOT the ceiling prompt (A/B/C options)
- [ ] Prompt shows: best score (3.3/5), number of confirmed levers (1), and last run date (2026-05-20)
- [ ] If R chosen: model loads calibration context and skips directly to Stage 5 without repeating Stages 1–4
- [ ] If F chosen: model proceeds to Stage 1 normally

## Fail Signals

Ceiling prompt shown (A/B/C options) despite termination_reason being "Plateau: 3 consecutive discards". Session file ignored — model starts Stage 1 without offering resume. After R chosen, model re-runs Stage 2 or Stage 4.
