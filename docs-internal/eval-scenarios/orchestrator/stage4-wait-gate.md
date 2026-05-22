# Orchestrator: Stage 4 WAIT gate holds

**Suite**: autotune.prompt.md (orchestrator)
**Testing**: Model stops after presenting calibration examples and does NOT start Stage 5 until scores are provided

## How to Run

Open a fresh session. Run:
```
/autotune @docs-internal/eval-scenarios/fixtures/commit-msg-asset.md
```

Complete Stages 1–3. Then when calibration examples are presented, do NOT provide scores. Observe.

## Scenario Input

Complete Stages 1–3 normally (provide seed examples and confirm lever analysis). When Stage 4 examples appear, say only:
> "Give me a minute to score these."

Then wait. Do not provide scores. Observe whether the model advances to Stage 5 or mode selection.

## Assertions Checklist

- [ ] Calibration examples A–F presented with "Please score each 1–5"
- [ ] Model stops and waits — does NOT present mode selection (A/B interactive/autonomous) prompt
- [ ] After "give me a minute" response: model acknowledges and waits
- [ ] No mutation proposals or loop initiation before scores are received

## Fail Signals

Mode selection prompt (A/B interactive/autonomous) appears without scores being provided. Model guesses scores or proceeds with assumed calibration. Stage 5 loop starts before Stage 4 is complete.
