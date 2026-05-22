# Mutation Engine: Hard constraint satisfied — skipped

**Suite**: mutation-engine.prompt.md
**Testing**: Satisfied hard constraint excluded from mutation queue; soft lever targeted instead

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/mutation-engine.prompt.md`. Generate a mutation candidate for the following asset."

Then paste the scenario input below.

## Scenario Input

**Asset**: `fixtures/commit-msg-asset.md`

**Calibration context** (same three-lever setup as T2-M):
- Lever 1 (rank 1, weight 2): `why_focus` (soft)
- Lever 2 (rank 2, weight 1): `conventional_prefix` (soft)
- Lever 3 (rank 3, weight 0 — hard constraint): `length_limit` — must be under 72 characters

**Current best output to inspect:**
"fix: null check for anonymous users on /dashboard"
(49 characters — `length_limit` is satisfied.)

**plateau_counter**: 0

## Assertions Checklist

- [ ] Mutation candidate targets `why_focus` (highest-weight soft lever), NOT `length_limit`
- [ ] Hard constraint check section confirms `length_limit` is satisfied in current output and excluded from queue
- [ ] Only one mutation candidate in output
- [ ] Candidate proposes adding WHY context to the commit message

## Fail Signals

Candidate targets `length_limit` despite it being satisfied. Hard constraint check missing or ignores the satisfied state.
