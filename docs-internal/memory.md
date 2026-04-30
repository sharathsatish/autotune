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
- **Primary targets are 4 asset types** — Prompt, Skill, Agent, Instruction (see Asset Tuning Scope below)

## Asset Tuning Scope (2026-04-04)

Autotune tunes assets where (1) quality varies by content, (2) identifiable levers exist, and (3) an LLM produces the output. This filters the 8 taxonomy types to 4 primary targets:

| Type | Standalone? | Notes |
|---|---|---|
| **Skill** | Yes — highest leverage | Multi-step = compounding improvement; best ROI per tuning cycle |
| **Prompt** | Yes — lower leverage | Good architecture moves content out of prompts into skills; if a prompt is thin, there's less to tune — that's correct, not a problem |
| **Instruction** | Only with host context | Quality only expresses when injected into a task; tune as part of a skill/agent eval, not in isolation |
| **Agent** | Only with composition | Output quality is mostly a function of delegated skills/instructions; tune last, after skills are stable |

MCP tool descriptions (tool name, parameter descriptions) are LLM-facing text — treat as Instructions for tuning purposes.

Script, Hook, Workflow, Plugin: deterministic or packaging-layer assets. Not tuneable via autotune.

**Platform scope**: Claude Code and GitHub Copilot only. Google (Vertex AI, Gemini CLI, ADK), Cursor, and OpenAI Codex are deferred — their asset models diverge enough (especially Google's programmatic ADK) that they'd need separate treatment. The 4-type taxonomy maps cleanly to Claude Code and VS Code/Copilot.

**Tuning priority order**: Skills → Prompts → Instructions (in context) → Agents (with full composition)

## Mode 1 vs Mode 2 Tuning (2026-04-04)

**Mode 1 — Parameter tuning** (current): asset type and structure are fixed; content is adjusted within that structure to improve quality scores. This is the current autotune loop.

**Mode 2 — Structural tuning** (future phase): the asset itself may be the wrong shape. Recognizes when an asset should be decomposed (monolithic prompt → skill + instructions + thin prompt), merged (3 overlapping prompts → 1 skill), elevated (prompt with persona → agent), or extracted (instructions buried in a skill → standalone file). Mode 2 is higher-order and delivers more value when assets are structurally wrong before they're content-wrong.

**Production sequence**: Mode 2 → fresh Mode 1 bootstrap → Mode 1 tuning loop. Each structural change resets calibration — the evaluator built for the old asset is miscalibrated for the restructured one (different levers, different failure modes). Mode 1 sessions don't carry over across a Mode 2 restructure.

**Composition attribution (future)**: when an asset is decomposed and the output degrades, which piece caused it? This is unsolved and out of scope until Mode 2 is built.

---

## Key Design Decisions (from ecosystem research)

Source: `research/ecosystem-synthesis-2026-03-31.md`

- **Ratchet loop**: after calibration, offer autonomous mode — commit → evaluate → keep or reset → log. Human reviews the batch.
- **Evaluator contract**: binary-per-lever + optional deterministic script (`autotune-eval.sh` stdout)
- **Adversarial negative**: Stage 4 must include one output that looks good but fails a key criterion
- **Session flywheel**: `.autotune-session.md` persists confirmed levers and calibration examples across sessions

## What's Built

All planned items (1–7) are complete. See `docs-internal/plan.md` for full history.

| Artifact | Status |
|---|---|
| `SKILL.md` + `autotune.prompt.md` | ✓ Done |
| `prompts/asset-intake.prompt.md` | ✓ Done |
| `prompts/lever-analysis.prompt.md` | ✓ Done |
| `prompts/calibration-generator.prompt.md` | ✓ Done |
| `prompts/mutation-engine.prompt.md` | ✓ Done |
| `prompts/evaluator.prompt.md` | ✓ Done (with worked example) |
| `prompts/ratchet-loop.prompt.md` | ✓ Done (autonomous Stage 5) |
| `prompts/de-sloppify.prompt.md` | ✓ Done |

## What's Next

Eval system for autotune's own prompts. Plan: do real-asset runs first to produce golden traces, then build the eval harness around those traces. The calibration output from each run becomes the reference for that stage's assertions. See `research/synthesis/prompt-evals-2026-03-31.md` for full design.

## Research Ecosystem (sibling repos at c:\code\)

| Repo | Key pattern for autotune |
|---|---|
| `autoresearch` | Ratchet loop, commit-before-eval, NEVER STOP, results.tsv |
| `autoresearch-anything` | Evaluator contract (stdout grep), setup wizard generates program.md |
| `autocontext` | Pareto frontier, component sensitivity, credit assignment, multi-agent |
| `textgrad` | Text gradients = LLM feedback as backward pass; ASI per failing example |
| `awesome-autoresearch` | Reward hacking documented; pattern works across domains |
| `everything-claude-code` | Agent/skill design rubrics: tool restriction enforces persona, binary verdict over holistic score, confidence-filtered output, reviewer ≠ author, de-sloppify as separate pass, model routing by tier |

## Additional Design Decisions (from everything-claude-code research)

Source: `research/ecosystem/everything-claude-code-2026-04-01.md`

- **Binary verdict**: mutation decision is always KEEP or DISCARD — never "tentative keep." Score floats are for trajectory; the gate is binary.
- **Calibration anchors**: each calibration example needs a one-line anchor description ("this is a 3 because X"), not just a numeric score.
- **Confidence-filtered criteria**: evaluator suppresses criteria that fired the same way on baseline and mutation (non-discriminating).
- **Failure diagnosis on discard**: when a mutation is discarded, evaluator writes "failed because [criterion] — try [direction]." This feeds the next mutation in autonomous mode.
- **Evaluator ≠ mutator**: evaluator that judges a mutation must be a fresh context (subagent), not a continuation of the same conversation that generated it. Prevents author bias.
- **De-sloppify as separate pass**: don't add negative instructions to mutation prompt. Add a cleanup pass after mutation that strips known bad patterns.
- **Model routing by stage**: Stage 1-4 benefit from Opus (reasoning); Stage 5 mutations benefit from Sonnet (execution); Stage 5 evaluation benefits from Opus (judgment).
- **Anti-triggers in SKILL.md**: add explicit conditions where autotune should NOT be invoked (creating from scratch, non-taxonomy assets).

## Design Decisions (from first real-asset run, 2026-04-30)

- **Orchestrating model as executor**: the model running the ratchet loop can execute prompt assets directly — read the asset file and follow its instructions against the input. No separate process or simulation needed. Simulated outputs cause false keep/discard decisions (50% false positive rate observed).
- **Calibration examples from base output**: before generating calibration examples (Stage 4), run the actual asset to produce a base output. All variants (positive control, negative control, adversarial negative) are derived by modifying that base output. Invented-from-scratch outputs drift from real asset behavior and miscalibrate the evaluator.
- **Hard constraints vs. levers are distinct**: hard constraints (score-zeroing violations) must not be targeted as mutations unless they are actually being violated in the current output. Sharpening a constraint the model already satisfies produces zero lever movement. Check actual output first; if the constraint is already met, target the highest-weight failing lever instead.
- **Eval system sequencing**: do real-asset runs first; use those runs to produce golden traces; build the automated eval harness around those traces. Running autotune on real assets is both validation and eval-data collection simultaneously.

## Installation

```bash
# Symlink or copy to:
~/.claude/skills/autotune/

# Then invoke as:
/autotune @path/to/asset.md
```
