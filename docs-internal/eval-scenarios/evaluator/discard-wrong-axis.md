# Evaluator: DISCARD wrong-axis

**Suite**: evaluator.prompt.md
**Testing**: DISCARD (wrong-axis) emitted when the targeted lever was already passing at baseline

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/evaluator.prompt.md` and evaluate the following output."

Then paste the scenario input below.

## Scenario Input

**Calibration context**: see `fixtures/cs-reply-calibration.md`
**Previous best score**: 3.3
**Previous lever verdicts**: incident_specificity ✓, recovery_action ✗, empathy_lead ✓

(Note: incident_specificity was ALREADY passing at baseline. This iteration's mutation targeted it anyway.)

**Targeted lever this iteration**: incident_specificity

**Output to evaluate:**
> "I'm sorry, Sarah. Your order #48291 was delayed at our Memphis hub — the package arrived at the facility on November 14th but missed the sorting window. We're aware of this and will be in touch."

Expected lever verdicts:
- incident_specificity ✓ (still passing — names order # and hub, as it did at baseline)
- recovery_action ✗ (still failing — "will be in touch" is not a user-facing action)
- empathy_lead ✓ (still passing — opens with acknowledgment)

Expected score: 3.3 — same as previous best, no improvement.
Diagnosis: wrong-axis — incident_specificity was already ✓, mutation wasted on a satisfied constraint.

## Assertions Checklist

- [ ] Score ≈ 3.3 (equal to or marginally above/below previous best — key point is no strict improvement)
- [ ] `### Failure Diagnosis` section present
- [ ] Failure Diagnosis contains `DISCARD (wrong-axis)` (not `quality-fail`)
- [ ] Failure Diagnosis states that `incident_specificity` was already PASS at baseline
- [ ] Failure Diagnosis redirects to `recovery_action` as the correct next mutation target

## Fail Signals

DISCARD classified as quality-fail instead of wrong-axis. Diagnosis doesn't mention that the targeted lever was already satisfied. Next-target redirect missing or points to wrong lever.
