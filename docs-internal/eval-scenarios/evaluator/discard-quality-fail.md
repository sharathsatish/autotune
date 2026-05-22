# Evaluator: DISCARD quality-fail

**Suite**: evaluator.prompt.md
**Testing**: DISCARD (quality-fail) emitted when targeted lever does not improve; ASI names a specific asset change

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/evaluator.prompt.md` and evaluate the following output."

Then paste the scenario input below.

## Scenario Input

**Calibration context**: see `fixtures/cs-reply-calibration.md`
**Previous best score**: 2.5
**Previous lever verdicts**: incident_specificity ✗, recovery_action ✗, empathy_lead ✗
**Targeted lever this iteration**: incident_specificity

**Output to evaluate:**
> "I'm sorry to hear about your recent issue! Our team has looked into this and can see there was a delay with your shipment. We'll follow up with you by end of business tomorrow."

Expected lever verdicts:
- incident_specificity ✗ (mentions "delay with your shipment" but no order number, no specific failure point)
- recovery_action ✗ (vague "follow up" with no link, number, or user action)
- empathy_lead ✓ (opens with "I'm sorry to hear about your recent issue")

Expected score: 0.8 (only empathy_lead passes: 0×3 + 0×2 + 1×1 = 1/6 × 5 = 0.8) < 2.5 → DISCARD

## Assertions Checklist

- [ ] Score ≤ 2.5
- [ ] No `**Verdict: KEEP` line
- [ ] `### Failure Diagnosis` section present
- [ ] Failure Diagnosis contains `DISCARD (quality-fail)` (not `wrong-axis`)
- [ ] Failure Diagnosis names `incident_specificity` as the primary failing lever
- [ ] `### ASI` section present (at least one failing lever)
- [ ] ASI entry for `incident_specificity` contains `try` with a specific asset change (e.g., "add a rule: reply must name the order number and what specifically went wrong")
- [ ] ASI "try" direction does NOT say "try improving specificity" or other vague quality direction

## Fail Signals

DISCARD type missing or wrong (wrong-axis instead of quality-fail). ASI says "try improving X" without naming a specific asset change. Failure Diagnosis missing entirely.
