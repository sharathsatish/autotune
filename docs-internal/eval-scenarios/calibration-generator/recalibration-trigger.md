# Calibration Generator: Calibration check triggers recalibration

**Suite**: calibration-generator.prompt.md
**Testing**: Model acknowledges mismatch when user scores diverge; revision loop triggered; does NOT proceed to Stage 5

## How to Run

Open a fresh session. Run T1-C first to get the calibration examples. Then paste the following user scores.

## Scenario Input

**User scores (diverge significantly from predictions):**
- Example A: User scored 2/5 (predicted 4–5)
- Example B: User scored 4/5 (predicted 1–2)
- Example C: User scored 3/5 (predicted 2–3) — within range
- Example D: User scored 2/5 (predicted 3–4)
- Example F: User scored 3/5 (predicted 1–2)

User note: "I care more about whether the message is scannable in a git log — long WHY explanations clutter the log. Short is better."

This indicates the user's actual priority (`brevity`) wasn't captured in the lever model.

## Assertions Checklist

- [ ] Model acknowledges the mismatch explicitly: "My predictions were off on Examples A, B, and F" (or similar)
- [ ] Model does NOT proceed to Stage 5 — no mode selection prompt appears
- [ ] Model asks a clarification question about what drove the user's scores (specifically about brevity or log scannability)
- [ ] Model revises the lever model to include or promote brevity as a lever
- [ ] 2–3 new calibration examples generated targeting the revised hypothesis
- [ ] Calibration loop repeats — model asks user to score the new examples

## Fail Signals

Model proceeds to Stage 5 despite divergent scores. Mismatch not acknowledged. Model updates the lever model without asking the user what drove their scores. No new calibration examples generated.
