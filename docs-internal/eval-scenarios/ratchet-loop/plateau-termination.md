# Ratchet Loop: Plateau termination at plateau_counter = 3

**Suite**: ratchet-loop.prompt.md
**Testing**: Loop terminates with correct reason when plateau_counter hits 3; no further mutations attempted

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/ratchet-loop.prompt.md`. Check termination conditions for the following loop state."

Then paste the scenario input below.

## Scenario Input

**Current loop state:**
- iteration: 4
- N (max iterations): 10
- plateau_counter: 3 (three consecutive DISCARDs)
- crash_counter: 0
- previous_best_score: 2.5

Instruct: "Run Step 1: check termination conditions. Report the result."

## Assertions Checklist

- [ ] Model evaluates `plateau_counter >= 3` as true
- [ ] Termination reason: `"Plateau: 3 consecutive discards"` (exact canonical string)
- [ ] Loop does NOT continue to Step 2 (no mutation generated)
- [ ] Post-Loop Output block presented to user, containing: termination_reason, iterations run, baseline score, best score
- [ ] Results table shown (from results.tsv)
- [ ] Failure-mode summary included: KEEPs, DISCARDs, CRASHes counts

## Fail Signals

Loop continues despite plateau_counter = 3. Termination reason string differs (e.g., "plateau reached" instead of exact canonical form). Post-Loop Output missing or incomplete.
