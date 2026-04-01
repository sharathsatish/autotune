# autotune — Project Context for Claude

## What This Repo Is

Autotune is a Claude Code skill for human-in-the-loop optimization of AI assets — prompts, skills, agents, instructions, scripts, hooks, workflows, and orchestrators. It takes an existing asset, collects scored examples from the human, infers which parameters ("levers") explain quality variation, calibrates an evaluator against human judgments, and then runs a targeted mutation loop.

The core insight: **you need a calibrated evaluator before you can run a mutation loop**. Most people can't articulate what "good" looks like in abstract, but they can recognize it when they see it. Autotune uses the human as ground truth and works backward from their judgments via active learning.

## Repo Structure

```
SKILL.md                              — Claude Code slash command entry point
autotune.prompt.md                    — master orchestration (all 5 stages)
prompts/
  asset-intake.prompt.md              — Stage 1: type detection, parameter extraction
  lever-analysis.prompt.md            — Stage 3: dimensions, lever map, hypotheses
  calibration-generator.prompt.md     — Stage 4: synthetic examples + calibration check
  mutation-engine.prompt.md           — Stage 5: single-lever mutation proposals
  evaluator.prompt.md                 — Stage 5: LLM-as-judge scoring
docs-internal/
  plan.md                             — build plan and prioritized roadmap
research/
  ai-asset-taxonomy.md                — 8-type taxonomy (Instruction/Prompt/Skill/Agent/Script/Workflow/Hook/Plugin)
  design-session-2026-03-31.md        — origin design session notes, JTBD taxonomy
  ecosystem-synthesis-2026-03-31.md   — cross-cutting synthesis of ecosystem research → design decisions
  autoresearch-deep-dive-2026-03-31.md
  autoresearch-anything-deep-dive-2026-03-31.md
  autocontext-deep-dive-2026-03-31.md
  awesome-autoresearch-deep-dive-2026-03-31.md
  textgrad-deep-dive-2026-03-31.md
```

## The 5-Stage Flow

| Stage | What happens | Human gate? |
|---|---|---|
| 1. Intake | Read asset, detect type, surface existing structure and parameters | No |
| 2. Seed examples | Human provides 1–3 (input → output → score) pairs | **Yes — wait here** |
| 3. Lever analysis | Infer which parameters explain score variation; confirm with human | Confirm dimensions |
| 4. Calibration | Generate synthetic examples; human scores them; check lever model fits | **Yes — wait here** |
| 5. Autotune loop | Propose mutations one lever at a time; human approves each | Per mutation |

## Design Principles

- **One lever per mutation** — keeps failures traceable; never change two things at once
- **Calibration is a prerequisite** — Stage 5 is locked until Stage 4 calibration passes
- **Human score is always right** — never argue with a score; ask why instead
- **Binary criteria over holistic scores** — binary pass/fail per lever discriminates better than 1–5 holistic
- **Works across all 8 asset types** — via type detection at Stage 1

## Key Design Decisions (from research)

From `research/ecosystem-synthesis-2026-03-31.md`:

- **Ratchet loop**: once the evaluator is calibrated, autonomous mode should be available — commit → evaluate → keep or reset → log. Human reviews the batch, not each mutation.
- **Evaluator contract**: evaluation is binary-per-lever + optional deterministic script (`autotune-eval.sh` stdout). Not holistic.
- **Adversarial negative in calibration**: Stage 4 must include one output that looks good but fails on a key criterion. If evaluator misses it, calibration is too loose.
- **Session flywheel**: `.autotune-session.md` persists confirmed levers and calibration examples. Each session compounds; never start from zero.

## What's Being Built Next

See `docs-internal/plan.md` for the full prioritized roadmap. The four items in order:

1. **Autonomous ratchet loop** (`prompts/ratchet-loop.prompt.md`) — runs Stage 5 unattended, produces `results.tsv`
2. **Evaluator hardening** — binary criteria primary, meta-evaluation pass, ASI per failing lever
3. **Session flywheel** — `.autotune-session.md` persistence, resume-vs-start-fresh on next run
4. **Plateau breaker** — escalate to full rewrite (Opus) or deferred lever after 3 consecutive discards

## Installed As

This repo is intended to be installed as a Claude Code skill:
```bash
# Symlink or copy to:
~/.claude/skills/autotune/

# Then invoke as:
/autotune @path/to/asset.md
```

## Research Ecosystem (sibling repos in c:\code\)

These were researched to inform autotune's design:
- `c:\code\autoresearch` — Karpathy's ratchet loop for LLM training
- `c:\code\autoresearch-anything` — generalized setup wizard (init.js → setup.md)
- `c:\code\autocontext` — multi-agent loop with Pareto frontier and credit assignment
- `c:\code\textgrad` — text gradients (LLM feedback as backward pass through computation graph)
- `c:\code\awesome-autoresearch` — curated catalogue of autoresearch applications

## Ground Rules for Working in This Repo

- **Minimize token usage** — be concise in all responses. Prefer short, direct answers. No preamble, no trailing summaries, no restating what the human said.
- **Plan before implementing** — for any non-trivial task, produce a detailed plan and get explicit human approval before writing or editing files. Use `EnterPlanMode` for this. Do not start implementation until the human approves.
- **Read before writing** — before producing any research note or design doc, check `research/` for existing coverage. Never duplicate a note; extend or synthesize instead.
- **Synthesize before designing** — don't make design decisions until the relevant research is synthesized. The synthesis doc (`ecosystem-synthesis-*.md`) is the gating artifact before any design change.
- **Research notes are append-only** — never edit a dated research file (`*-YYYY-MM-DD.md`). Add new notes or a synthesis instead. Dated files are the immutable record.
- **Use general-purpose subagents for sibling directory reads** — the `Explore` subagent type cannot access directories outside the working directory; general-purpose agents can. When spawning agents to read from sibling repos (e.g. `c:\code\autoresearch\`), always use the default (general-purpose) agent type, not `Explore`.
- **Surface contradictions explicitly** — when research findings conflict with existing design decisions, flag the conflict to the human rather than silently resolving it.

## Language and Conventions

- All asset files are Markdown
- Sub-prompts are `.prompt.md` files in `prompts/`
- Research notes go in `research/` with date suffix `YYYY-MM-DD`
- Internal planning docs go in `docs-internal/`
- `results.tsv` (written during Stage 5 runs) is untracked — never commit it
- `.autotune-session.md` (written per-asset per-session) is untracked — never commit it
