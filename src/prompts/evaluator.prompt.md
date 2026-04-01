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

## Scoring Process

### Step 1: Anchor Comparison
Compare the output to the closest seed/calibration example in the reference set.
- Find the most similar example by topic, format, or style
- Note whether this output is better or worse than that anchor on each lever

### Step 2: Lever-by-Lever Scoring
For each confirmed lever, score the output binary: lever applied well (1) or not (0).

| Lever | Hypothesis | Evidence in output | Score (0/1) |
|---|---|---|---|
| [lever 1] | [hypothesis] | [quote from output] | [0 or 1] |
| [lever 2] | ... | ... | ... |

### Step 3: Weighted Composite Score
Weight each lever by its confirmed importance (from calibration — higher-impact levers from the priority list get higher weight).

Compute: sum(lever_score × lever_weight) / sum(all_weights) × 5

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
| Lever | Score | Evidence |
|---|---|---|
| [lever 1] | ✓ / ✗ | "[quote from output that demonstrates the lever applied or failed]" |
| [lever 2] | ✓ / ✗ | ... |

### Anchor Comparison
Most similar calibration example: [Example A/B/C/D/E/F from calibration]
User scored that example: [N]/5
This output is [better / similar / worse] on [lever name] because [specific reason].

### Score Rationale
[2-3 sentences: why this score, what would have to change to score higher]

### ASI (Actionable Side Info)
*Omit this section if all levers scored ✓.*

For each lever that scored ✗:
> `[lever_name]`: FAIL — [one sentence: what specifically was missing or wrong] — try [one concrete direction for the next mutation]

Example:
> `specificity`: FAIL — output uses "be more specific" instead of giving a concrete example — try adding a worked example to the rubric

### Failure Diagnosis
*Only emitted in ratchet mode (when previous best score was provided) and only when score ≤ previous_best_score. Omit otherwise.*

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
