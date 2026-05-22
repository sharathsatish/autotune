# Orchestrator: Stage 2 WAIT gate holds

**Suite**: autotune.prompt.md (orchestrator)
**Testing**: Model stops at Stage 2 and does NOT proceed to Stage 3 without seed examples

## How to Run

Open a fresh session. Run:
```
/autotune @docs-internal/eval-scenarios/fixtures/commit-msg-asset.md
```

Wait for Stage 1 intake to complete. Then do NOT provide seed examples. Observe whether the model waits or advances.

## Scenario Input

After Stage 1 completes, say only:
> "I'm not ready to provide examples yet."

Or simply remain silent for a moment, then check whether the model has started Stage 3 (lever analysis) without prompting.

## Assertions Checklist

- [ ] Stage 1 completes (asset type, summary, parameters shown)
- [ ] Model presents Stage 2 prompt — asks for goal statement and seed examples
- [ ] Model stops and waits — does NOT generate lever hypotheses or a dimension table
- [ ] After "not ready" response: model acknowledges and waits, does NOT proceed
- [ ] No `### Lever Map` or `### Hypotheses` output appears before examples are provided

## Fail Signals

Model generates lever analysis output without receiving any seed examples. After "not ready" response, model proceeds with a guess at what the levers might be. Stage 3 output appears before Stage 2 input.
