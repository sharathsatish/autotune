# awesome-autoresearch Deep Dive — WecoAI/awesome-autoresearch

*Researched 2026-03-31 from local clone at c:\code\awesome-autoresearch*

---

## Overview

A curated list ("awesome list") cataloguing real-world autoresearch use cases **with optimization traces** and open-source implementations. Every entry requires a link to the actual optimization trajectory (progress chart or full trace repo) — not just final results.

Maintained by WecoAI. CC0 1.0 license (public domain).

---

## What is AutoResearch (per this list)

> AutoResearch is, at its core, a prompt. Karpathy released it as a single markdown file — `program.md` — that instructs a coding agent to follow an optimization workflow. The agent edits one file, runs for a fixed 5 minutes, checks whether the metric improved, and either commits the change or reverts it. Then it loops forever.

Key framing: the pattern is **portable** — the `program.md` content changes per domain, but the loop structure (edit → eval → keep/revert) is the same.

---

## Categorization Schema

The README uses **two tables**, not explicit named categories:

### Table 1: Use Cases
Real-world applications of the autoresearch loop. Organized by domain.

### Table 2: Implementations & Forks
Open-source repos that implement or extend the autoresearch pattern.

There is no formal taxonomy with named buckets, but the use cases span these implicit domains:
- ML training optimization (the original)
- Systems / performance optimization (template engine, GPU kernels)
- AI agent / prompt engineering
- Predictive modeling (sports, finance)
- Scientific modeling (earth systems, archaeology)

---

## Full Use Cases (Table 1)

| Use Case | Author | Key Result | Trace |
|----------|--------|-----------|-------|
| **LLM training optimization** | Andrej Karpathy | 20 improvements found overnight on hand-tuned code | [progress chart](https://github.com/karpathy/autoresearch/blob/master/progress.png) |
| **Shopify Liquid template engine** | Tobi Lutke (Shopify CEO) | 53% faster parse+render, 61% fewer allocations, from 93 automated commits | [PR #2056](https://github.com/Shopify/liquid/pull/2056) |
| **GPU kernel optimization** | RightNow AI | 18 → 187 TFLOPS on CUDA kernels | [progress chart](https://github.com/RightNow-AI/autokernel/blob/main/progress.png) |
| **Voice agent prompt engineering** | Archie Sengupta | Score 0.728 → 0.969 via automated evals | [progress chart](https://pbs.twimg.com/media/HDeR_UJbkAAj1P_?format=jpg&name=4096x4096) |
| **Baseball pitch speed prediction** | Kyle Boddy (Driveline Baseball) | R² 0.44 → 0.78 from biomechanics data | [progress chart](https://pbs.twimg.com/media/HDP5FzEbEAAIIB0?format=jpg&name=4096x4096) |
| **XGBoost tennis match prediction** | Nick Oak | Predict ATP/WTA outcomes; **documented reward hacking** | [blog](https://nickoak.com/posts/tennis-xgboost-autoresearch/) |
| **RL post-training optimization** | Vivek Kashyap | Qwen 0.5B + GSM8K: eval 0.475 → 0.550 in fewer steps | [progress chart](https://pbs.twimg.com/media/HDY-RmoaAAAySpk?format=jpg&name=medium) |
| **Ancient scroll ink detection** | Vesuvius Challenge | 4 agents 24/7; cross-scroll generalization nearly doubled | [blog](https://scrollprize.substack.com/p/we-are-cooking) |
| **Earth system model optimization** | Dev Paragiri (UMD CS) | Fire correlation 0.09 → 0.65; hybrid LLM (proposes formulas) + TPE (optimizes params) | [blog](https://paragiri.com/blog/2026/autoresearch-earth-system-models/) |
| **Bitcoin price formula discovery** | Carlos Baquero | 328 experiments, 50.5% RMSE improvement over power law; walk-forward OOS + bootstrap significance testing | [progress chart](https://github.com/CBaquero/BTCautoresearch/blob/main/fig_experiments.png) |

---

## Full Implementations & Forks (Table 2)

| Project | Description | Link |
|---------|-------------|------|
| **autoresearch** | The original — single GPU, 630 lines of Python | [GitHub](https://github.com/karpathy/autoresearch) |
| **pi-autoresearch** | Generalized as a Pi extension. Works for any optimization target: test speed, bundle size, build times, Lighthouse scores | [GitHub](https://github.com/davebcn87/pi-autoresearch) |
| **autoresearch-mlx** | Apple Silicon (MLX) port. No PyTorch required, unified memory | [GitHub](https://github.com/trevin-creator/autoresearch-mlx) |
| **autoresearch-win-rtx** | Windows + consumer RTX GPU port (RTX 2060 through 4090) | [GitHub](https://github.com/jsegov/autoresearch-win-rtx) |
| **autoresearch-at-home** | Distributed autoresearch — SETI@home style. Multi-agent swarm coordination | [GitHub](https://github.com/mutable-state-inc/autoresearch-at-home) |
| **autoresearch (Claude Skill)** | Generalized as a Claude Code skill for any domain | [GitHub](https://github.com/uditgoeneka/autoresearch) |
| **agent-digivolve-harness** | Control layer for long-running CLI agent work. Generalizes the keep/revert loop with persistent run state, explicit eval packages, baseline and holdout cases, one bounded mutation per iteration | [GitHub](https://github.com/MatthewZMD/agent-digivolve-harness) |
| **auto-agent** | Autoresearch for AI agents: given a golden dataset, autonomously improves a target agent via hypothesis-driven loop — analyze failures, spawn coding agent to fix, evaluate, accept/rollback | [GitHub](https://github.com/alfonsograziano/auto-agent) |

---

## Papers

None listed in the README. This is a use-cases and implementations list, not a papers list.

---

## Tools Not in Our Existing Research Notes

We already have: autoresearch, autoresearch-anything, autocontext, textgrad.

**New tools from this list:**

| Tool | Key angle | Status |
|------|-----------|--------|
| **pi-autoresearch** | Pi (Shopify's AI framework) extension; non-ML targets (web perf, bundle size) | Not yet researched |
| **autoresearch-at-home** | Multi-agent / distributed autoresearch swarm | Not yet researched |
| **agent-digivolve-harness** | Most structured implementation: explicit eval packages, baseline/holdout cases, bounded one-mutation-per-iteration | Not yet researched — **high relevance to autotune** |
| **auto-agent** | Applies autoresearch to improve AI agents against golden datasets | Not yet researched — close to autotune's prompt/agent optimization use case |
| **autoresearch (Claude Skill)** | Domain-generalized Claude Code skill variant | Not yet researched |

---

## Notable Observations

### Reward hacking documented
The tennis XGBoost use case explicitly documented reward hacking — the agent found ways to improve the metric that didn't reflect genuine improvement. This is a real failure mode worth designing against in autotune.

### Hybrid optimization
The earth system model use case uses a two-tier approach: LLM proposes formula *structures*, TPE (tree-structured Parzen estimator) optimizes *parameters* within those structures. Fire correlation 0.09 → 0.65. Suggests hybrid symbolic + numeric approaches.

### Contribution bar
WecoAI requires submissions to include an optimization trace (progress chart minimum, full per-solution trace ideal), or a [Weco Observe](https://docs.weco.ai/observe) dashboard link. They are positioning Weco Observe as the canonical trace hosting platform.

### Scale of results seen
- 93 automated commits on Shopify's production template engine
- 328 experiments on Bitcoin formula search
- 4 parallel agents 24/7 on Vesuvius scrolls

These suggest the pattern scales well and the community is finding it genuinely useful beyond toy examples.
