---
name: autotune
description: Human-in-the-loop bootstrapper for tuning AI assets (prompts, skills, agents, instructions, scripts, hooks, workflows, orchestrators). Collects your goal + 1-3 scored examples, infers which levers explain quality variation, generates calibration examples for you to score, then runs a targeted mutation loop with your approval before applying changes.
argument-hint: "@path/to/asset.md (or @folder/) — the asset or collection to autotune"
---

# autotune

Autotunes an AI asset using human-calibrated evaluation. Works across all 8 asset types.

## How it works

1. **Intake** — reads your asset and extracts its existing structure, rubrics, and constraints
2. **Seed examples** — asks you for 1–3 (input → output → score) pairs as ground truth
3. **Lever analysis** — identifies which parameters explain the score variation; confirms with you
4. **Calibration round** — generates 3–5 synthetic examples varying those levers; you score them
5. **Autotune loop** — proposes mutations one lever at a time, scores them, asks your approval before applying

## Usage

```
/autotune @prompts/my-prompt.md
/autotune @.claude/skills/my-skill/SKILL.md
/autotune @CLAUDE.md
/autotune @prompts/   (runs on a collection; analyzes shared levers)
```

## Steps

1. Read the referenced asset file(s)
2. Read and follow `src/autotune.prompt.md` in this skill directory
3. Proceed through each stage interactively, waiting for user input at Stages 2 and 4

## Notes

- Never apply mutations without explicit user approval
- One lever changed per mutation candidate (keeps failures traceable)
- The calibration round (Stage 4) must complete before Stage 5 begins
- If the user's scores in Stage 4 don't match the lever hypotheses, revisit lever analysis before proceeding
