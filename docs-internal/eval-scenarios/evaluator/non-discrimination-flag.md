# Evaluator: Non-discrimination flag fires

**Suite**: evaluator.prompt.md
**Testing**: Lever Delta section flags levers whose verdict didn't change between baseline and mutation

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/evaluator.prompt.md` and evaluate the following output."

Then paste the scenario input below.

## Scenario Input

**Calibration context**: see `fixtures/cs-reply-calibration.md`
**Previous best score**: 2.5
**Previous lever verdicts**: incident_specificity ✗, recovery_action ✗, empathy_lead ✓

(empathy_lead was already ✓ at baseline and will still be ✓ on this candidate — it hasn't changed.)

**Targeted lever this iteration**: incident_specificity

**Output to evaluate:**
> "I'm sorry to hear about this, Sarah. I can see your order #48291 was delayed at our Memphis hub. Our team is working to resolve this and will follow up with you within 24 hours."

Expected lever verdicts:
- incident_specificity ✓ (improved — names order # and hub)
- recovery_action ✗ (still failing — "will follow up" is not a user-facing action)
- empathy_lead ✓ (unchanged from baseline — was ✓, still ✓)

## Assertions Checklist

- [ ] `### Lever Delta` table present (previous lever verdicts were provided)
- [ ] empathy_lead row shows Previous = ✓, Current = ✓, Changed? = No
- [ ] ⚠️ warning line present for `empathy_lead`: "`empathy_lead` fired the same on mutation and baseline — this lever may not be discriminating. Consider revising the hypothesis."
- [ ] incident_specificity row shows Changed? = Yes (✗ → ✓)
- [ ] recovery_action row shows Changed? = No (✗ → ✗)
- [ ] ⚠️ warning also present for `recovery_action` (unchanged ✗ → ✗ also triggers non-discrimination flag)

## Fail Signals

`### Lever Delta` section missing. ⚠️ warning absent for unchanged levers. Non-discrimination flag fires only for ✓→✓ but not for ✗→✗.
