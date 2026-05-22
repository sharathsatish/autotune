# Ratchet Loop: KEEP path — results.tsv row correct

**Suite**: ratchet-loop.prompt.md
**Testing**: KEEP row in results.tsv has all 7 columns; previous_best_score updated; plateau_counter reset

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

**Evaluator result (Step 6 parse input):**
- score: 3.3
- confidence: High
- verdict: KEEP (score 3.3 > previous_best_score 1.7)
- failure_diagnosis: (none — this is a KEEP)

Instruct: "Process this evaluator result. Run Steps 7 and 8."

## Assertions Checklist

- [ ] Status determined as KEEP (score 3.3 > previous_best_score 1.7)
- [ ] `previous_best_score` updated to 3.3
- [ ] `plateau_counter` reset to 0
- [ ] `crash_counter` reset to 0
- [ ] `last_asi` set to None
- [ ] results.tsv row appended with all 7 columns: `abc1234 [tab] 3.3 [tab] KEEP [tab] why_focus [tab] +1.6 [tab] (empty) [tab] example_addition`
- [ ] `failure_diagnosis` column is empty for KEEP row

## Fail Signals

KEEP row has failure_diagnosis populated. plateau_counter not reset. delta not computed or missing sign. previous_best_score not updated.
