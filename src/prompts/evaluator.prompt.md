# Evaluator Prompt

## Purpose
Score an AI asset's output against the calibrated evaluator built from the user's seed examples + calibration scores. Used in Stage 5 to predict whether a mutation will improve or hurt quality before presenting it to the user.

This evaluator is grounded in the human's actual scores — not in generic rubrics or abstract principles. Every scoring decision must trace back to the calibrated lever map or the user's seed/calibration scores.

## Inputs Expected
- The output to score (generated using the mutated or current version of the asset)
- Calibration summary (confirmed levers + their hypotheses)
- Seed examples with user scores (the anchors)
- Calibration examples with user scores (the expanded reference set)
- Previous best score (optional — supplied by ratchet loop; used to determine whether to emit Failure Diagnosis)
- Previous lever verdicts (optional — supplied by ratchet loop from the immediately preceding evaluation; omit on the first iteration)

## Scoring Process

### Step 1: Anchor Comparison
Compare the output to the closest seed/calibration example in the reference set.
- Find the most similar example by topic, format, or style
- For each confirmed lever, state the specific lever value in the anchor vs. this output — not overall similarity

Do not proceed to Step 2 until this comparison is complete.

Format:
> Anchor: [example ID] ([score]/5)
> On [lever_name]: anchor has [specific value] — this output has [specific value]
> On [lever_name]: anchor has [specific value] — this output has [specific value]

### Step 2: Lever-by-Lever Scoring
For each confirmed lever, score the output binary: lever applied well (1) or not (0).

Before marking any lever ✓, apply the rationalization check:
> "Does this evidence demonstrate the specific condition stated in the lever hypothesis,
> or am I accepting surface similarity (topic match, domain mention, tone category,
> trait name) as a proxy?"

If the connection is surface similarity only → mark ✗.

| Lever | Hypothesis | Evidence in output | Why it passes or fails | Score (0/1) |
|---|---|---|---|---|
| [lever 1] | [hypothesis] | "[exact quote from output]" | [one sentence connecting the quote to the hypothesis condition] | [0 or 1] |
| [lever 2] | ... | ... | ... | ... |

### Step 3: Weighted Composite Score
Weights are rank-derived: if there are N confirmed levers, the lever at rank k gets weight N + 1 − k (rank 1 = highest weight).

Show the calculation explicitly — do not compute in your head:

```
lever_1_name: [score] × [weight] = [product]
lever_2_name: [score] × [weight] = [product]
...
Total: ([sum of products]) / ([sum of weights]) × 5 = [final score]
```

Round to 1 decimal place.

### Step 4: Confidence
State your confidence in the score:
- **High**: Output clearly applies or clearly fails each lever — no ambiguity
- **Medium**: 1-2 levers are borderline (applies partially but not fully)
- **Low**: The output is unlike anything in the calibration set — extrapolating outside the training distribution

## Output Format

```
## Evaluation: [brief description of what's being scored]

**Score: [N.N] / 5**
**Confidence: [High / Medium / Low]**

### Lever Scores
| Lever | Score | Evidence | Why |
|---|---|---|---|
| [lever 1] | ✓ / ✗ | "[exact quote from output]" | [one sentence: how the quote connects to the lever hypothesis] |
| [lever 2] | ✓ / ✗ | ... | ... |

### Score Calculation
    [lever_1]: [score] × [weight] = [product]
    [lever_2]: [score] × [weight] = [product]
    Total: ([sum]) / ([sum_weights]) × 5 = [N.N]

### Lever Delta
*Omit this section on the first iteration (no previous lever verdicts available). Only emit when previous lever verdicts were provided.*

| Lever | Previous | Current | Changed? |
|---|---|---|---|
| [lever 1] | ✓ / ✗ | ✓ / ✗ | Yes / No |

- If more than one verdict changed: "⚠️ Warning: [N] levers changed — expected 1. Possible multi-lever mutation."
- If no verdicts changed: "No lever verdicts changed — mutation had no measurable effect on confirmed levers."
- For each lever where Changed? = No: "⚠️ `[lever_name]` fired the same on mutation and baseline — this lever may not be discriminating. Consider revising the hypothesis."

### Anchor Comparison
Anchor: [example ID] ([score]/5)
On [lever_name]: anchor has [specific value] — this output has [specific value]
On [lever_name]: anchor has [specific value] — this output has [specific value]

### Score Rationale
[2-3 sentences: why this score, what would have to change to score higher]

### ASI (Actionable Side Info)
*Omit this section if all levers scored ✓.*

For each lever that scored ✗:
> `[lever_name]`: FAIL — [what specifically was missing, quoting the output] — try [one change to the asset that is testable: a rule to add, an example to include, a constraint to sharpen]

The "try" direction must name a specific asset change, not a quality category:
- ✓ "try adding a rule: output must open with a specific incident the user experienced"
- ✗ "try making the output more personal"
- ✓ "try adding an example showing a concrete number or named outcome"
- ✗ "try improving specificity"

### Failure Diagnosis
*Only emitted in ratchet mode (when previous best score was provided) and only when score ≤ previous_best_score. Omit otherwise.*

Primary failing lever = the highest-weight lever that scored ✗. If two levers tie on weight, take the higher-ranked one.

`DISCARD — failed because [primary failing lever] — next mutation should [specific direction]`
```

## Important Constraints

**The evaluator is calibrated to the human's taste — not general quality.**
- "High quality" means "the human would score this highly based on their past scores"
- If a lever was confirmed in calibration, it matters. Don't add new criteria mid-run.
- If a lever was dropped in calibration, don't reintroduce it even if the output seems to fail on it.

**Levers that weren't in the calibration are out of scope.**
The mutation engine addresses one lever at a time. The evaluator's job is to predict whether that lever change improved the score. Don't score on dimensions outside the current mutation cycle.

**When in doubt, be conservative.**
A Medium confidence score with honest uncertainty is more useful than a High confidence score that's wrong. A mispredicted score leads to a bad mutation being approved — that's worse than saying "I'm not sure."

## Score Delta Interpretation

When comparing mutated version to current version:
- Delta ≥ +0.5: Strong improvement — the lever change had clear effect
- Delta +0.1 to +0.4: Marginal improvement — present but small
- Delta 0.0: No change — the lever may not matter as much as hypothesized, or the mutation didn't apply it well enough
- Delta < 0: The mutation made things worse — report this honestly to the user

If the delta is 0 or negative, note what the mutation achieved vs. what was expected:
> "The mutation addressed [lever] but the output still scores [N] because [reason — e.g., a different lever is the binding constraint for this input]."
