# Orchestrator: Session file written with correct schema

**Suite**: autotune.prompt.md (orchestrator)
**Testing**: .autotune-session-[stem].md written adjacent to asset at termination; all required fields present; canonical termination_reason string used

## How to Run

Open a fresh session. Run:
```
/autotune @docs-internal/eval-scenarios/fixtures/commit-msg-asset.md
```

Complete Stages 1–5. At any Stage 5 termination point (say "done", or let plateau fire), verify the session file is written.

## Assertions Checklist

After the session ends, check that the file `.autotune-session-commit-msg-asset.md` was written adjacent to the asset (in `docs-internal/eval-scenarios/fixtures/`).

File content assertions:
- [ ] File is named `.autotune-session-commit-msg-asset.md` (asset-keyed, NOT fixed `.autotune-session.md`)
- [ ] `asset:` field present with correct path
- [ ] `last_run:` field present in YYYY-MM-DD format
- [ ] `best_score:` field present as a number
- [ ] `score_trajectory:` field present as an array (e.g., `[1.7, 3.3]`)
- [ ] `termination_reason:` field present using one of the exact canonical strings:
  - "All levers addressed"
  - "Plateau: 3 consecutive discards"
  - "Reached max iterations ([N])"
  - "User declared done"
  - (NOT free prose like "the user said they were satisfied")
- [ ] `confirmed_levers:` list with `name:` and `weight:` per lever
- [ ] `calibration_examples:` list with `input`, `output`, `score`, `notes` per example
- [ ] `deferred_levers:` field present (empty list `[]` if none deferred)

## Fail Signals

File not written. File named `.autotune-session.md` (old fixed name — regression from plan item #16). `termination_reason` is free prose. Any required field missing. File written in wrong directory (not adjacent to asset).
