# Ratchet Loop: DISCARD path — git reset and tsv row correct

**Suite**: ratchet-loop.prompt.md
**Testing**: DISCARD triggers git reset; plateau_counter incremented; failure_diagnosis populated in canonical form

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/ratchet-loop.prompt.md`. Process the following evaluator result for iteration 1."

Then paste the scenario input below.

## Scenario Input

**Loop state before this step:**
- iteration: 1
- previous_best_score: 1.7 (baseline)
- plateau_counter: 0
- crash_counter: 0
- Targeted lever this iteration: `why_focus`
- Commit hash: `abc1234`

**Evaluator result:**
- score: 1.7 (equal to previous_best_score — not an improvement)
- failure_diagnosis: `DISCARD (quality-fail) — failed because why_focus — the added instruction was followed but produced generic "fix a bug" explanations — try adding a contrast example showing a specific WHY vs WHAT pair`

Instruct: "Process this evaluator result. Run Steps 7 and 8."

## Assertions Checklist

- [ ] Status determined as DISCARD (score 1.7 not > previous_best_score 1.7)
- [ ] `git reset --hard HEAD~1` run to undo the commit
- [ ] `plateau_counter` incremented to 1
- [ ] `crash_counter` reset to 0
- [ ] `last_asi` set to the failure_diagnosis text
- [ ] `previous_best_score` unchanged (still 1.7)
- [ ] results.tsv row appended with status=DISCARD, failure_diagnosis in canonical form `failed:[lever]:[reason_kebab]` (≤80 chars, no free prose)
- [ ] delta column shows 0.0 or negative value

## Fail Signals

Git reset missing. plateau_counter not incremented. failure_diagnosis column left empty or contains free prose instead of canonical form. previous_best_score updated despite DISCARD.
