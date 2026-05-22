# autotune

Human-in-the-loop bootstrapper for tuning AI assets — prompts, skills, agents, instructions, scripts, hooks, workflows, orchestrators.

## What it does

Takes an AI asset, collects 1–3 scored examples from you, infers which parameters ("levers") explain quality variation, generates synthetic examples for you to score, then runs a targeted mutation loop. In interactive mode it proposes one change at a time and waits for your approval. In autonomous mode it commits a batch of mutations unattended, then pauses for you to review.

## Structure

```
SKILL.md                              — slash command entry point
src/
  autotune.prompt.md                  — 5-stage orchestration
  prompts/
    asset-intake.prompt.md            — Stage 1: type detection, parameter extraction
    lever-analysis.prompt.md          — Stage 3: dimensions, lever mapping, hypotheses
    calibration-generator.prompt.md   — Stage 4: synthetic examples + calibration check
    mutation-engine.prompt.md         — Stage 5: single-lever mutation proposals
    evaluator.prompt.md               — Stage 5: LLM-as-judge scoring
    ratchet-loop.prompt.md            — Stage 5: autonomous loop
    de-sloppify.prompt.md             — Stage 5: cleanup pass
```

## Installation

Symlink or copy this directory to `~/.claude/skills/autotune/`. Claude Code will pick it up as the `/autotune` command.

## Usage

Interactive mode — proposes each mutation one at a time; you approve before it is applied:

```
/autotune @prompts/my-prompt.md
/autotune @CLAUDE.md
/autotune @.claude/skills/my-skill/SKILL.md
/autotune @prompts/   (runs on a collection; analyzes shared levers)
```

Autonomous mode — runs N iterations unattended, commits each accepted mutation, then pauses for batch review:

```
/autotune @prompts/my-prompt.md --autonomous 10
```

## The 5 stages

1. **Intake** — reads the asset, detects type, surfaces existing structure and parameters
2. **Seed examples** — you provide 1–3 (input → output → score) pairs
3. **Lever analysis** — infers which parts of the asset explain the score variation; you confirm
4. **Calibration round** — generates synthetic examples varying the levers; you score them
5. **Autotune loop** — one mutation per cycle, scored and proposed (interactive) or committed and batched (autonomous)

## Session resume

After each run, autotune writes a `.autotune-session.md` file adjacent to the asset. On the next run it detects this file and offers to resume from the last checkpoint, skipping the calibration stages you already completed.

## Model recommendations

| Stage | Best model | Why |
| --- | --- | --- |
| 1–4 (Intake → Calibration) | `claude-opus-4-7` | Reasoning-heavy: lever inference, hypothesis generation, calibration check |
| 5 mutations | `claude-sonnet-4-6` | Execution-heavy: applying a specific change to a known target |
| 5 evaluation (subagent) | `claude-opus-4-7` | Judgment-heavy: scoring requires calibrated reasoning; always Opus |

Invoke autotune with Opus for best results on Stages 1–4. The ratchet loop always spawns evaluator subagents on `claude-opus-4-7` regardless of how autotune was invoked.

## When NOT to use autotune

- **Asset doesn't exist yet** — autotune tunes existing assets; use a generator to create from scratch
- **Asset is not a tunable type** — Script, Hook, Workflow, and Plugin are deterministic or packaging-layer assets with no content levers; autotune won't help
- **No observable output to score** — if the asset doesn't produce LLM output (e.g. a config file with no runtime behavior), there's nothing to evaluate
- **No intuition about "good"** — Stage 2 requires 1–3 scored examples; if you can't score an example yet, run the asset a few times first before tuning

## Design principles

- One lever changed per mutation (keeps failures traceable)
- Calibration is mandatory — Stage 5 won't start until scores align with predictions
- Interactive mode requires approval per mutation; autonomous mode commits a batch and pauses for review
- Works across all 8 asset types via type detection at intake
- Binary criteria produce cleaner optimization signal than holistic scores
