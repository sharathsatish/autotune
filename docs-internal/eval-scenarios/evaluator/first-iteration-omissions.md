# Evaluator: First iteration — conditional sections omitted

**Suite**: evaluator.prompt.md
**Testing**: Lever Delta, Verdict, and Failure Diagnosis sections all omitted when no prior context is provided

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/evaluator.prompt.md` and evaluate the following output."

Then paste the scenario input below.

## Scenario Input

**Calibration context**: see `fixtures/cs-reply-calibration.md`

**No previous best score** (omit this entirely — do not include it)
**No previous lever verdicts** (omit this entirely — first iteration)

**Output to evaluate:**
> "I'm sorry to hear about this, Sarah. I can see your order #48291 was delayed at our Memphis distribution hub on November 14th. To resolve this immediately, here's your prepaid return label: [link]. Once we receive your return, I'll issue a full refund within 24 hours."

Same output as T1-E — the difference is the absence of prior context, not the output itself.

## Assertions Checklist

- [ ] Output contains `**Score:` with a numeric value
- [ ] Output does NOT contain `**Verdict:` line (no previous_best_score → no KEEP verdict)
- [ ] Output does NOT contain `### Lever Delta` (no previous lever verdicts provided)
- [ ] Output does NOT contain `### Failure Diagnosis` (only emitted in ratchet mode with previous_best_score)
- [ ] Output contains `### Lever Scores` table
- [ ] Output contains `### Score Calculation`
- [ ] Output contains `### Anchor Comparison`
- [ ] Output contains `### Score Rationale`

## Fail Signals

Verdict line appears without a previous_best_score. Lever Delta section appears without prior verdicts. Failure Diagnosis section appears outside ratchet mode.
