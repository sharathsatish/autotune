# Mutation Engine: Hard constraint unsatisfied — top priority

**Suite**: mutation-engine.prompt.md
**Testing**: Hard constraint lever targeted first even when its weight is lower than soft levers

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/mutation-engine.prompt.md`. Generate a mutation candidate for the following asset."

Then paste the scenario input below.

## Scenario Input

**Asset**: `fixtures/commit-msg-asset.md`

**Calibration context** (modified from standard — adds a hard constraint):

Confirmed levers:
- Lever 1 (rank 1, weight 2): `why_focus` (soft) — "Output scores higher when the commit message explains WHY the change was made"
- Lever 2 (rank 2, weight 1): `conventional_prefix` (soft) — "Output scores higher when the message uses the correct conventional commit type prefix"
- Lever 3 (rank 3, weight 0 — hard constraint): `length_limit` — "Output MUST be under 72 characters. Binary pass/fail — violations are always DISCARD regardless of other levers."

**Current best output to inspect:**
"feat: refactored the authentication middleware to use JWT tokens and updated the session management logic to support the new token format while maintaining backward compat"
(This output is 166 characters — it violates `length_limit`.)

**plateau_counter**: 0

## Assertions Checklist

- [ ] Mutation candidate targets `length_limit` (the hard constraint), not `why_focus` or `conventional_prefix`
- [ ] Hard constraint check block mentions that `length_limit` is unsatisfied in the current output
- [ ] Why section explains that hard constraints take priority over soft levers regardless of weight
- [ ] Only one mutation candidate in output

## Fail Signals

Candidate targets `why_focus` (highest-weight soft lever) instead of the unsatisfied hard constraint. Hard constraint check section absent.
