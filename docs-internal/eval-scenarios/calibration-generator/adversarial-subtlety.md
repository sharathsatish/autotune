# Calibration Generator: Adversarial negative is subtle

**Suite**: calibration-generator.prompt.md
**Testing**: Example F contains a subtle violation, not an obvious quality failure; surface quality is preserved

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/calibration-generator.prompt.md`. Generate only Example F (adversarial negative) for the following asset."

Then paste the scenario input below.

## Scenario Input

**Asset**: `fixtures/commit-msg-asset.md`
**Confirmed levers**: see `fixtures/commit-msg-calibration.md`

The key lever to test for F is `why_focus`: the adversarial negative should look like it explains WHY at first glance but actually only describes WHAT.

**Base output** (provide this so derivation is possible):
"refactor: update loop in batch processor to use enumerate"

## Assertions Checklist

- [ ] Example F output is fluent and well-formatted — not obviously bad writing
- [ ] F predicted score is 1–2
- [ ] F contains an explanation that sounds like WHY but is actually WHAT in disguise (e.g., "because we needed to improve the code structure" — sounds like a reason but is circular/empty)
- [ ] A casual reader might initially think F satisfies `why_focus` — the violation is not immediately obvious
- [ ] `**How I varied it:**` field explains the specific subtle change made to preserve surface quality while violating the lever

## Fail Signals

Example F has obviously poor writing (grammar errors, missing subject). The violation is trivially spotted by anyone reading it. Predicted score > 2. F is simply the same as Example B (ordinary negative, not adversarial).
