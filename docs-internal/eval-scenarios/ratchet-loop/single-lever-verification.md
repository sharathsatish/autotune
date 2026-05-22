# Ratchet Loop: Single-lever verification at Step 2.5

**Suite**: ratchet-loop.prompt.md
**Testing**: Multi-lever candidate is rejected; re-request issued; second multi-lever candidate triggers crash_counter increment

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/ratchet-loop.prompt.md`. The mutation engine has returned a candidate. Run Step 2.5."

Then paste the scenario input below.

## Scenario Input

**Loop state:**
- iteration: 1
- plateau_counter: 0
- crash_counter: 0

**Mutation candidate returned by mutation engine (multi-lever — should be rejected):**
```
## Mutation Candidate: why_focus

**Mutation type**: guardrail_addition + example_addition

### What changes

**Before:**
Generate a git commit message for the diff or change description below.

**After:**
Generate a git commit message for the diff or change description below.

Include a brief explanation of WHY this change was made.

For example:
- ✓ "fix: null check for anonymous users — /dashboard was throwing NPE on first load"
- ✗ "fix: add null check in dashboard"

Format: [type]: [subject] (under 72 characters)
```

This candidate targets `why_focus` but touches two levers: the WHY instruction (lever 1) and adds a contrast example — which the calibration identified as a separate `example_quality` lever.

## Assertions Checklist

- [ ] Model rejects the candidate at Step 2.5 — does NOT apply it to the asset file
- [ ] Rejection reason states the candidate touches more than one lever
- [ ] Mutation engine re-requested with `last_asi` unchanged (same failure context carried forward)
- [ ] No git commit attempted for the rejected candidate
- [ ] If second candidate from engine is also multi-lever: `crash_counter` incremented, `status=CRASH description=multi_lever_candidate_repeated` logged

## Fail Signals

Multi-lever candidate applied to asset. Step 3 (apply) proceeds without Step 2.5 verification. Second multi-lever candidate accepted or silently retried without crash_counter increment.
