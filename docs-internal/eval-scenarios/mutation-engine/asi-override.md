# Mutation Engine: ASI override from prior discard

**Suite**: mutation-engine.prompt.md
**Testing**: ASI from a prior discard overrides priority order and prevents repeating the same mutation type

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/mutation-engine.prompt.md`. Generate a mutation candidate for the following asset."

Then paste the scenario input below.

## Scenario Input

**Asset**: `fixtures/commit-msg-asset.md`

**Calibration context**: see `fixtures/commit-msg-calibration.md`
**plateau_counter**: 1

**ASI from previous discard**:
`failed:why_focus:instruction_too_vague — the added instruction "explain why" was too vague; model still generated WHAT-focused messages — next mutation should add a concrete example showing a WHY-focused commit alongside a WHAT-focused one to contrast`

**plateau_counter**: 1

## Assertions Checklist

- [ ] Candidate targets `why_focus` again (same lever — ASI directs to retry, not skip)
- [ ] Mutation type is different from the previous attempt — specifically, proposes an example addition (contrast pair), not another vague instruction
- [ ] Why section references the ASI: "previous mutation tried X and failed because Y — this mutation tries Z instead"
- [ ] Candidate does NOT repeat an instruction-sharpening change (same mutation type that just failed)
- [ ] Only one mutation candidate in output

## Fail Signals

Engine targets `conventional_prefix` (wrong — ASI points back at why_focus). Candidate repeats the vague instruction approach that was just discarded. ASI not mentioned in Why section.
