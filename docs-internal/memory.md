# Project Memory

Accumulated design decisions, context, and current state. Update this as decisions are made or reversed.

---

## What Autotune Is

A human-in-the-loop bootstrapper for tuning AI assets. The core insight: **you need a calibrated evaluator before you can run a mutation loop**. Most people can't articulate "good" in abstract but can recognize it when they see it. Autotune uses the human as ground truth and works backward via active learning.

## The 5-Stage Flow

| Stage | What happens | Human gate? |
|---|---|---|
| 1. Intake | Read asset, detect type, surface structure and parameters | No |
| 2. Seed examples | Human provides 1–3 (input → output → score) pairs | **Yes** |
| 3. Lever analysis | Infer which parameters explain score variation; confirm with human | Confirm |
| 4. Calibration | Generate synthetic examples; human scores; check lever model fits | **Yes** |
| 5. Autotune loop | Propose mutations one lever at a time; human approves each | Per mutation |

## Design Principles

- **One lever per mutation** — keeps failures traceable
- **Calibration is a prerequisite** — Stage 5 locked until Stage 4 passes
- **Human score is always right** — never argue; ask why instead
- **Binary criteria over holistic scores** — discriminates better than 1–5 holistic
- **Works across all 8 asset types** — Prompt, Skill, Agent, Instruction, Script, Workflow, Hook, Orchestrator

## Key Design Decisions (from ecosystem research)

Source: `research/ecosystem-synthesis-2026-03-31.md`

- **Ratchet loop**: after calibration, offer autonomous mode — commit → evaluate → keep or reset → log. Human reviews the batch.
- **Evaluator contract**: binary-per-lever + optional deterministic script (`autotune-eval.sh` stdout)
- **Adversarial negative**: Stage 4 must include one output that looks good but fails a key criterion
- **Session flywheel**: `.autotune-session.md` persists confirmed levers and calibration examples across sessions

## What's Built

| Artifact | Status |
|---|---|
| `SKILL.md` + `autotune.prompt.md` | ✓ Done |
| All 5 sub-prompts in `prompts/` | ✓ Done |
| `research/ecosystem-synthesis-2026-03-31.md` | ✓ Done |
| `docs-internal/plan.md` | ✓ Done |

## What's Being Built Next

See `docs-internal/plan.md` for full details. Priority order:

1. **Autonomous ratchet loop** — `prompts/ratchet-loop.prompt.md`, autonomous Stage 5
2. **Evaluator hardening** — binary criteria primary, meta-eval pass, ASI per lever
3. **Session flywheel** — `.autotune-session.md` persistence
4. **Plateau breaker** — escalate after 3 consecutive discards

## Research Ecosystem (sibling repos at c:\code\)

| Repo | Key pattern for autotune |
|---|---|
| `autoresearch` | Ratchet loop, commit-before-eval, NEVER STOP, results.tsv |
| `autoresearch-anything` | Evaluator contract (stdout grep), setup wizard generates program.md |
| `autocontext` | Pareto frontier, component sensitivity, credit assignment, multi-agent |
| `textgrad` | Text gradients = LLM feedback as backward pass; ASI per failing example |
| `awesome-autoresearch` | Reward hacking documented; pattern works across domains |

## Installation

```bash
# Symlink or copy to:
~/.claude/skills/autotune/

# Then invoke as:
/autotune @path/to/asset.md
```
