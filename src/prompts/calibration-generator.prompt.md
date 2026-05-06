# Calibration Generator Prompt

## Purpose
Generate synthetic (input → output) pairs that vary the confirmed levers in predictable ways. The user scores these to validate the lever model before any mutations are applied. If the user's scores match predictions, the evaluator is calibrated. If not, fix the lever model first.

## Inputs Expected
- Confirmed lever map (from Stage 3, after user feedback)
- Confirmed hypotheses
- 1–3 seed examples from the user (as reference for what "real" inputs look like)
- The asset itself — run it against a representative input to produce the **base output** before generating any calibration examples

## Generation Strategy

Generate **at least 5 synthetic examples** using this distribution:

| Example | Lever Strategy | Expected Score | Purpose |
|---|---|---|---|
| A | High-value lever applied strongly | 4–5 | Positive control — confirms the lever works when used well |
| B | High-value lever absent or inverted | 1–2 | Negative control — confirms the lever's absence hurts quality |
| F | Adversarial negative: fluent, well-structured output that subtly violates a key criterion | 1–2 | Reward hacking defense — confirms the evaluator can distinguish surface quality from criterion compliance |
| C (required) | Mid-range low: lever partially applied at a low degree | 2–3 | Anchors the lower-middle of the scale — lets the scorer distinguish a 1 from a 2–3 |
| D (required) | Mid-range high: lever applied more fully but not maximally | 3–4 | Anchors the upper-middle of the scale — lets the scorer distinguish a 4–5 from a 2–3 |
| E (optional) | Additional variant: edge case, lever interaction, or extra mid-range point | varies | Use when more levers need calibrating or C and D don't adequately span the scale |

Always include A, B, F, C, and D. The minimum set is 5 examples — A and B anchor the poles, F tests reward-hacking resistance, C and D provide non-adversarial coverage of the middle range so the scorer can calibrate any point between 1 and 5. Among C and D, at least one pair must share the same predicted score (for example, both at 3/5 via different paths) — this confirms the evaluator recognizes qualitative equivalence, not just ordering.

## How to Generate Each Example

### Inputs
Use the user's seed examples as templates for realistic inputs. Vary the input slightly (different topic, different framing) — but keep it in the same domain and format. The goal is for the inputs to feel real, not contrived.

### Outputs
Before generating any examples, run the actual asset against a representative input to produce the **base output**. All calibration examples are derived by modifying this base output — never invent outputs from scratch.

- For Example A: start from the base output and improve it by applying the target lever as strongly as possible
- For Example B: start from the base output and degrade it by removing or inverting the target lever
- For C (required mid-range low): start from the base output and apply the lever at a low degree — targeting a predicted score of 2–3
- For D (required mid-range high): start from the base output and apply the lever more fully but not maximally — targeting a predicted score of 3–4
- For E (optional): start from the base output and apply an edge case, lever interaction, or additional mid-range variation

Deriving from the base output keeps calibration grounded in what the asset actually produces. Invented outputs can drift from the asset's real behavior and miscalibrate the evaluator.

Keep all outputs the same length — 2 sentences is the recommended target. Do not vary sentence count based on how strongly the lever is applied; length variation gives scorers a structural shortcut to distinguish quality without evaluating the actual criterion. If a short output feels natural for a high-quality example, expand it; if a long output feels natural for a low-quality example, tighten it.

### Adversarial Negative (Example F)
Start from the base output and make one subtle modification that violates a key criterion while preserving surface quality — fluent, well-structured, looks reasonable at first glance.

The violation must be subtle. If it's obvious, the test doesn't prove the evaluator can catch reward hacking.

The goal: the evaluator must score this low despite its surface quality. If the evaluator passes it, the lever hypothesis is too coarse to catch subtle violations.

### Label each lever variation explicitly
Before presenting to the user, show which lever you varied and how:
> "In this output, I [applied / removed / inverted] the [lever name] by [specific change made]."

## Output Format for Each Example

```
---
### Example [A/B/C/D/E/F]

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
- User scored the adversarial negative (F) at 3 or higher — the criterion is too coarse to catch subtle violations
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
