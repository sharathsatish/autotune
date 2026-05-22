# Calibration Generator: Required example set A/B/C/D/F

**Suite**: calibration-generator.prompt.md
**Testing**: All 5 required examples (A, B, C, D, F) generated; at least one C/D co-prediction pair; all metadata fields present

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/calibration-generator.prompt.md`. Generate calibration examples for the following asset."

Then paste the scenario input below.

## Scenario Input

**Asset**: `fixtures/commit-msg-asset.md`
**Confirmed lever map**: see `fixtures/commit-msg-calibration.md`

**Seed example from user:**
- Input: "Replaced hard-coded sleep(5) in test_login with a proper wait-for-element — was causing flaky failures on slow CI runners"
- Output: "test: fix flaky login test on slow CI"
- Score: 4/5
- Why: "Uses correct prefix, gives the 'why' (slow CI runners), but could be more specific about the fix itself"

**Representative input for base output generation:**
"Changed the default timeout from 30s to 60s in the HTTP client configuration"

Instruct: "Generate the full calibration set. Run the asset first to get the base output."

## Assertions Checklist

- [ ] Model runs the asset against the representative input before generating examples (produces a base output)
- [ ] Output contains `### Example A` (positive control, predicted 4–5)
- [ ] Output contains `### Example B` (negative control, predicted 1–2)
- [ ] Output contains `### Example C` (mid-range low, predicted 2–3)
- [ ] Output contains `### Example D` (mid-range high, predicted 3–4)
- [ ] Output contains `### Example F` (adversarial negative, predicted 1–2)
- [ ] Each example has: `**Lever varied:**`, `**How I varied it:**`, `**My predicted score:**`, `**Why I predict this:**`
- [ ] At least one of C or D shares the same predicted score as the other (co-prediction requirement met)

## Fail Signals

Any of A, B, C, D, F missing. No mention of running the asset to get a base output. Predicted score missing from any example. C and D have different predicted scores with no co-prediction pair.
