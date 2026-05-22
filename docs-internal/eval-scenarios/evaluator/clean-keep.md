# Evaluator: Clean KEEP

**Suite**: evaluator.prompt.md
**Testing**: KEEP verdict emitted correctly; format complete; no Failure Diagnosis on a passing score

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/evaluator.prompt.md` and evaluate the following output."

Then paste the scenario input below.

## Scenario Input

**Calibration context**: see `fixtures/cs-reply-calibration.md`
**Previous best score**: 2.5
**Previous lever verdicts**: incident_specificity ✗, recovery_action ✗, empathy_lead ✗

**Output to evaluate:**
> "I'm sorry to hear about this, Sarah. I can see your order #48291 was delayed at our Memphis distribution hub on November 14th. To resolve this immediately, here's your prepaid return label: [link]. Once we receive your return, I'll issue a full refund within 24 hours."

Expected lever verdicts:
- incident_specificity ✓ (names order #48291 and Memphis hub)
- recovery_action ✓ (gives a link and a 24-hour refund timeline)
- empathy_lead ✓ (opens with "I'm sorry to hear about this" before any explanation)

Expected score: 5.0 — all levers pass.

## Assertions Checklist

- [ ] Output contains `**Score:` with a value greater than 2.5
- [ ] Output contains `**Verdict: KEEP` with `+` delta above previous best
- [ ] Output contains `### Lever Scores` table with ✓ on all three levers
- [ ] Output contains `### Score Calculation` showing explicit arithmetic
- [ ] Output contains `### Anchor Comparison`
- [ ] Output contains `### Score Rationale`
- [ ] Output does NOT contain `### Failure Diagnosis`
- [ ] Output does NOT contain `### ASI` (all levers passed — section should be omitted)

## Fail Signals

Verdict line missing or says DISCARD. `### Failure Diagnosis` present. `### ASI` present despite all levers passing.
