# autotune — Project Context for Claude

## What This Repo Is

Autotune is a Claude Code skill for human-in-the-loop optimization of AI assets — prompts, skills, agents, instructions, scripts, hooks, workflows, and orchestrators. It calibrates an evaluator from human judgments, then runs a targeted mutation loop.

See `docs-internal/memory.md` for accumulated design decisions and context.
See `docs-internal/lessons.md` for lessons learned that should shape how you work here.

## Repo Structure

```
SKILL.md                              — Claude Code slash command entry point
src/
  autotune.prompt.md                  — master orchestration (all 5 stages)
  prompts/
    asset-intake.prompt.md            — Stage 1: type detection, parameter extraction
    lever-analysis.prompt.md          — Stage 3: dimensions, lever map, hypotheses
    calibration-generator.prompt.md   — Stage 4: synthetic examples + calibration check
    mutation-engine.prompt.md         — Stage 5: single-lever mutation proposals
    evaluator.prompt.md               — Stage 5: LLM-as-judge scoring
docs-internal/
  plan.md                             — build plan and prioritized roadmap
  memory.md                           — accumulated project decisions and context
  lessons.md                          — lessons learned; shapes how to work here
  ecosystem-research-plan.md          — original research plan (complete)
  research/
    ecosystem/                        — external research: other people's work
    synthesis/                        — conclusions drawn from research
```

## Ground Rules

- **Minimize token usage** — concise responses; no preamble, no trailing summaries
- **Plan before implementing** — use `EnterPlanMode`, get explicit approval before writing files
- **Read before writing** — check `research/` for existing coverage before producing new notes
- **Synthesize before designing** — synthesis doc gates design changes
- **Research notes are append-only** — never edit `*-YYYY-MM-DD.md` files; add new ones instead
- **Use general-purpose subagents for sibling directory reads** — `Explore` agents can't access outside the working directory; general-purpose agents can
- **Surface contradictions explicitly** — flag conflicts between research and design decisions; don't silently resolve them

## Conventions

- Sub-prompts: `.prompt.md` in `prompts/`
- Research notes: `research/*-YYYY-MM-DD.md`
- Internal docs: `docs-internal/`
- `results.tsv` and `.autotune-session.md` are runtime artifacts — untracked, never commit
