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

```
# Run 10 autonomous iterations
/autotune @prompts/my-prompt.md --autonomous 10
```

## Steps

1. Read the referenced asset file(s)
2. Read and follow `src/autotune.prompt.md` in this skill directory
3. Proceed through each stage interactively, waiting for user input at Stages 2 and 4

## Notes

- In interactive mode, never apply mutations without explicit user approval. In autonomous mode, mutations are committed without per-cycle approval; human reviews the batch.
- One lever changed per mutation candidate (keeps failures traceable)
- The calibration round (Stage 4) must complete before Stage 5 begins
- If the user's scores in Stage 4 don't match the lever hypotheses, revisit lever analysis before proceeding

## Model recommendations

Different stages have different compute profiles:

| Stage | Best model | Why |
|---|---|---|
| 1–4 (Intake → Calibration) | `claude-opus-4-7` | Reasoning-heavy: lever inference, hypothesis generation, calibration check |
| 5 mutations | `claude-sonnet-4-6` | Execution-heavy: applying a specific change to a known target |
| 5 evaluation (subagent) | `claude-opus-4-7` | Judgment-heavy: scoring requires calibrated reasoning; always Opus |

**Invoke autotune with Opus** (`/fast` or start conversation on Opus) for best results on Stages 1–4. The ratchet loop always spawns evaluator subagents on `claude-opus-4-7` regardless of how autotune was invoked.

**Fallback:** if Opus is unavailable, Sonnet is acceptable for Stages 1–4. The Stage 5 evaluation subagent must remain `claude-opus-4-7` — do not substitute Sonnet or Haiku for evaluation.

## When to invoke autotune

- **You have an existing asset** producing observable LLM outputs
- **You can score 1–3 outputs** you've already seen (don't need more — autotune builds from there)
- **You can describe "good"** in 1–2 sentences, even roughly
- **You want targeted improvements**, not a full rewrite from scratch

## When NOT to use autotune

- **Asset doesn't exist yet** — autotune tunes existing assets; use a generator to create from scratch
- **Asset is not a tunable type** — Script, Hook, Workflow, and Plugin are deterministic or packaging-layer assets with no content levers; autotune won't help
- **No observable output to score** — if the asset doesn't produce LLM output (e.g. a config file with no runtime behavior), there's nothing to evaluate
- **No intuition about "good"** — Stage 2 requires 1–3 scored examples; if you can't score an example yet, you need to run the asset a few times first before tuning
