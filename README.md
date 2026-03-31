# autotune

Human-in-the-loop bootstrapper for tuning AI assets — prompts, skills, agents, instructions, scripts, hooks, workflows, orchestrators.

## What it does

Takes an AI asset, collects 1-3 scored examples from you, infers which parameters ("levers") explain quality variation, generates synthetic examples for you to score, then runs a targeted mutation loop — proposing one change at a time, with your approval before anything is applied.

## Structure

```
SKILL.md                          — Claude Code slash command entry point
autotune.prompt.md                — orchestration (all 5 stages)
prompts/
  asset-intake.prompt.md          — Stage 1: type detection, parameter extraction
  lever-analysis.prompt.md        — Stage 3: dimensions, lever mapping, hypotheses
  calibration-generator.prompt.md — Stage 4: synthetic examples + calibration check
  mutation-engine.prompt.md       — Stage 5: single-lever mutation loop
  evaluator.prompt.md             — Stage 5: LLM-as-judge scoring
research/
  autoresearch-context-pill.md    — source material: Karpathy autoresearch pattern + 4 strategies
  design-session-2026-03-31.md    — design session notes, JTBD taxonomy, open questions
```

## Usage (as a Claude Code skill)

Install by symlinking or copying this directory to `~/.claude/skills/autotune/`, then:

```
/autotune @prompts/my-prompt.md
/autotune @CLAUDE.md
/autotune @.claude/skills/my-skill/SKILL.md
```

## The 5 stages

1. **Intake** — reads the asset, detects type, surfaces existing structure and parameters
2. **Seed examples** — you provide 1-3 (input → output → score) pairs
3. **Lever analysis** — infers which parts of the asset explain the score variation
4. **Calibration round** — generates synthetic examples varying the levers; you score them
5. **Autotune loop** — one mutation per cycle, scored, proposed, applied only on your approval

## Design principles

- One lever changed per mutation (keeps failures traceable)
- Calibration is mandatory — Stage 5 won't start until scores align with predictions
- Human approves before every write
- Works across all 8 asset types via type detection at intake
- Binary criteria produce cleaner optimization signal than holistic scores (see research notes)
