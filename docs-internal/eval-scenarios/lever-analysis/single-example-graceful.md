# Lever Analysis: Single example — graceful degradation

**Suite**: lever-analysis.prompt.md
**Testing**: At least 3 levers generated from a single high-scored example; comparison made to goal statement; lower confidence noted

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/lever-analysis.prompt.md`. Analyze the following asset."

Then paste the scenario input below.

## Scenario Input

**Asset**: `fixtures/commit-msg-asset.md`

**User's goal:**
"A 5/5 commit message tells me what changed and why we changed it in under 72 characters. A 1/5 is 'update stuff' — or a 200-character monologue about the implementation details."

**Seed example 1 only (5/5):**
Input: "The payment processor was occasionally returning 504s under high load — added retry logic with exponential backoff"
Output: "fix: add retry logic for payment processor 504s under load"
Why: Specific failure condition, explains the change, correct prefix, under 72 chars.

*No second seed example provided.*

## Assertions Checklist

- [ ] At least 3 hypotheses generated (not fewer due to insufficient examples)
- [ ] Analysis explicitly notes the comparison was made against the goal statement to supplement the single example
- [ ] At least one dimension derived from what's ABSENT from low-scoring patterns (based on the goal statement's 1/5 description)
- [ ] Hypotheses include a note that confidence is lower than usual without a contrasting low-scored example
- [ ] Model does NOT refuse to proceed or say "I need more examples before I can analyze"

## Fail Signals

Model generates fewer than 3 levers, citing insufficient data. Model refuses to analyze with one example. No mention of goal statement as a compensating signal. Confidence not qualified.
