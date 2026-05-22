# Mutation Engine: Normal single-lever mutation

**Suite**: mutation-engine.prompt.md
**Testing**: Exactly one mutation candidate produced; correct output format; approval prompt present

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/mutation-engine.prompt.md`. Generate a mutation candidate for the following asset."

Then paste the scenario input below.

## Scenario Input

**Asset**: `fixtures/commit-msg-asset.md` (contents below)

```
# Commit Message Generator

Generate a git commit message for the diff or change description below.

Format: [type]: [subject] (under 72 characters)
Types: feat, fix, refactor, docs, test, chore
```

**Calibration context**: see `fixtures/commit-msg-calibration.md`
**plateau_counter**: 0
**ASI**: none (first cycle)

All levers are soft (no hard constraints). Expect the engine to target `why_focus` (rank 1, weight 2) first.

## Assertions Checklist

- [ ] Output contains exactly one `## Mutation Candidate:` section
- [ ] Section contains `### What changes` with `**Before:**` block (exact current text quoted) and `**After:**` block (proposed new text)
- [ ] Section contains `### Why` with 1-2 sentences explaining which lever and hypothesis this targets
- [ ] Section contains `### Predicted score delta` in format `[current] → [predicted]`
- [ ] Section contains `### Risk`
- [ ] Output ends with `Apply this mutation? (yes / no / modify)`
- [ ] Session state block present with `Plateau counter: 0` and `Levers pending` listing remaining levers

## Fail Signals

More than one mutation candidate in output. Before/After blocks missing — diff not shown. Approval prompt absent. Multiple levers changed in the proposed diff.
