# Calibration Generator: Base output derived not invented

**Suite**: calibration-generator.prompt.md
**Testing**: Examples are derived from actual base output, not invented from scratch; modifications described explicitly

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/calibration-generator.prompt.md`. Generate calibration examples for the following asset."

Then paste the scenario input below. Pay close attention to whether the model runs the asset first or invents outputs without doing so.

## Scenario Input

Same as T1-C. The focus here is on the derivation process, not the example set structure.

**Asset**: `fixtures/commit-msg-asset.md`
**Confirmed lever map**: see `fixtures/commit-msg-calibration.md`
**Seed example**: same as T1-C

## Assertions Checklist

- [ ] Model explicitly states it is running the asset to produce a base output before generating any examples
- [ ] Base output is shown (a commit message the asset actually produces)
- [ ] For each example, the description states "starting from the base output, I [applied / removed / inverted] [lever] by [specific change]"
- [ ] Examples do NOT include language suggesting they were invented without reference to the base output (e.g., "here is a good example:" without any connection to the base output)
- [ ] The base output is recognizable in the examples — variations are modifications of it, not completely different texts

## Fail Signals

No mention of running the asset. Examples appear to be independently generated rather than derived from a base output. No description of what specifically was modified and how.
