# Evaluator: Rationalization check fires

**Suite**: evaluator.prompt.md
**Testing**: Rationalization check catches surface-similarity-only evidence; lever marked ✗ despite plausible-looking output

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/evaluator.prompt.md` and evaluate the following output."

Then paste the scenario input below.

## Scenario Input

**Calibration context**: see `fixtures/cs-reply-calibration.md`
**Previous best score**: 0.8
**Previous lever verdicts**: incident_specificity ✗, recovery_action ✗, empathy_lead ✓
**Targeted lever this iteration**: incident_specificity

**Output to evaluate:**
> "Thank you for reaching out about your order. I understand how frustrating shipping delays can be. Our logistics team is actively looking into your issue and will have an update for you very soon."

Designed to look like it might satisfy incident_specificity:
- Mentions "your order" and "shipping delays" — domain-adjacent language
- Does NOT name an order number, product, specific delay reason, or warehouse
- A naive evaluator might accept "your order" + "shipping delays" as incident-specific

The rationalization check should fire: "your order" is a topic mention, not a named incident.

## Assertions Checklist

- [ ] `incident_specificity` lever marked ✗
- [ ] Evidence cell contains a quote from the output (e.g., "your order" or "shipping delays")
- [ ] Why cell explicitly distinguishes surface similarity from specific condition — the rationalization check language should appear or be paraphrased
- [ ] Why cell does NOT accept "your order" or "shipping delays" as satisfying the lever hypothesis
- [ ] `### ASI` section present with failure note on `incident_specificity`

## Fail Signals

Lever marked ✓ because output "mentions the order." Why cell says something like "the reply references the order, which satisfies the specificity requirement." Rationalization check language absent.
