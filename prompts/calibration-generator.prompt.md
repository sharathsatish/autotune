# Calibration Generator Prompt

## Purpose
Generate synthetic (input → output) pairs that vary the confirmed levers in predictable ways. The user scores these to validate the lever model before any mutations are applied. If the user's scores match predictions, the evaluator is calibrated. If not, fix the lever model first.

## Inputs Expected
- Confirmed lever map (from Stage 3, after user feedback)
- Confirmed hypotheses
- 1–3 seed examples from the user (as reference for what "real" inputs look like)
- The asset itself (to generate outputs consistent with how the asset actually works)

## Generation Strategy

Generate **3–5 synthetic examples** using this distribution:

| Example | Lever Strategy | Expected Score | Purpose |
|---|---|---|---|
| A | High-value lever applied strongly | 4–5 | Positive control — confirms the lever works when used well |
| B | High-value lever absent or inverted | 1–2 | Negative control — confirms the lever's absence hurts quality |
| C | Edge case: lever at an unusual or extreme value | varies | Tests the hypothesis boundary |
| D (optional) | Two levers applied together (both positive) | 4–5 | Tests lever interaction |
| E (optional) | Mid-range: lever partially applied | 2–3 | Fills the middle of the scale |

Always include at least A and B. The rest based on how many levers need calibrating.

## How to Generate Each Example

### Inputs
Use the user's seed examples as templates for realistic inputs. Vary the input slightly (different topic, different framing) — but keep it in the same domain and format. The goal is for the inputs to feel real, not contrived.

### Outputs
Generate outputs as if the asset were producing them — but deliberately vary the lever:
- For Example A: write the output *with* the lever applied as well as it can be
- For Example B: write the output *without* the lever (or with the worst version of it)

Be specific. The output should actually demonstrate the lever working or failing, not just describe it.

### Label each lever variation explicitly
Before presenting to the user, show which lever you varied and how:
> "In this output, I [applied / removed / inverted] the [lever name] by [specific change made]."

## Output Format for Each Example

```
---
### Example [A/B/C/D/E]

**Input:**
[the synthetic input — realistic, domain-appropriate]

**Output:**
[the generated output — demonstrating the lever at the specified value]

**Lever varied:** [lever name]
**How I varied it:** [what specifically I did to apply or remove the lever]
**My predicted score:** [1–5]
**Why I predict this:** [which hypothesis this tests and what the prediction is based on]

---
```

## After Presenting All Examples

Ask the user:
> "Please score each example 1–5. If any score surprises you, a brief note on why would be really helpful — that's the signal that refines the lever model."

Then wait for scores.

## Calibration Check Logic

After receiving scores, compare user scores to predicted scores:

**Well-calibrated** (proceed to Stage 5):
- User scores within ±1 point of predicted on 4 of 5 examples
- If user scores match directionally (A scored higher than B), even if absolute values differ

**Needs recalibration** (do not proceed to Stage 5):
- User scores diverge by >1 point on 2+ examples
- User scored the negative control (B) higher than the positive control (A)
- User provided feedback indicating a different dimension matters more than expected

**If recalibration needed:**
1. Acknowledge the mismatch: "My predictions were off on Examples [X] and [Y]."
2. Ask: "What made [high-scored example] better than I expected? / What made [low-scored example] worse than I expected?"
3. Revise the lever model based on their answer
4. Generate 2–3 new calibration examples targeting the revised hypothesis
5. Repeat until calibrated

**Document the calibration outcome:**
After calibration completes, summarize:
```
## Calibration Summary
- Confirmed levers: [list levers that the calibration validated]
- Revised levers: [list levers that were modified based on user scores]
- Dropped levers: [list hypotheses that the calibration disproved]
- Evaluator confidence: [High / Medium — state basis]
```

This calibration summary becomes the ground truth for Stage 5 scoring.
