# Autoresearch Context Pill — AI Asset Optimization Project

## What I want to do

Use Karpathy's autoresearch pattern to automatically tune and improve AI assets — specifically **prompts**, **SKILL.md instruction files**, and **multi-step agent workflows** — using an autonomous experiment loop. The goal is improving output quality.

---

## What autoresearch is

Andrej Karpathy released `github.com/karpathy/autoresearch` in March 2026. It's an autonomous experiment loop that:

1. Takes an **editable artifact** (originally `train.py`, a PyTorch model)
2. Has an **immutable evaluator** (`prepare.py`) that produces a single quality metric
3. Has an **instruction document** (`program.md`) — a markdown file that tells the agent how to behave and what to try
4. Runs a loop: propose mutation → commit → evaluate → if metric improves, keep; else `git reset`

Claude Code is the primary agent used (Karpathy himself uses it, @claude is listed as a contributor). The insight is: **lock the evaluator, let the agent mutate the artifact, ratchet forward on wins.**

---

## Four strategies I want to implement

### Strategy 1 — Ratchet loop for single prompts
- **Editable artifact**: `prompt.txt`
- **Evaluator**: a Python script running the prompt against 10–30 test cases, scoring with binary LLM-as-judge criteria (yes/no questions, not 1–5 scales)
- **Mutation agent**: Claude proposes one targeted change per cycle, based on failure analysis and optimization history
- **Version control**: every mutation is a `git commit`, discards are `git reset --hard HEAD~1`
- **Cost**: ~$0.50–2.00 per cycle; run 30–50 cycles overnight

### Strategy 2 — Evolutionary SKILL.md optimization
- **Editable artifact**: `SKILL.md` (or any markdown instruction document)
- **Six mutation operators**: `add_constraint`, `add_negative_example`, `restructure`, `tighten_language`, `remove_bloat`, `add_counterexample`
- **Evaluator**: scenario matrix of 10–20 diverse inputs × 4–6 binary criteria each
- **Key addition**: track which operators are most productive; shift selection distribution toward them
- **Plateau breaker**: after 5 consecutive discards, ask Claude Opus to rewrite from scratch given only the eval criteria and failure history
- **Reference results**: Universal Skill Improver went 24/40 → 40/40 in 14 cycles

### Strategy 3 — DSPy GEPA for multi-step agent pipelines
- **Use DSPy** (supports Claude via `dspy.LM('anthropic/claude-sonnet-4-5-20250929')`)
- Define each pipeline step as a DSPy `Signature` with typed inputs/outputs
- Use **GEPA optimizer** (ICLR 2026 Oral) — maintains a Pareto frontier, uses LLM reflection on execution traces, 35× more sample-efficient than RL approaches
- Optimizes all pipeline steps **jointly** against the final output metric — prevents local optimum per-step that degrades the whole pipeline
- Budget: ~$5–15 per full optimization run; 50–200 evaluations to converge

### Strategy 4 — Adversarial hardening (finishing pass)
- **Red Team agent**: generates adversarial inputs targeting failure modes (ambiguous inputs, edge cases, instruction conflicts)
- **Blue Team agent**: analyzes failures, proposes one defensive mutation
- Keep mutation only if: adversarial performance improves AND standard performance doesn't regress >2%
- Red Team escalates after each defense cycle — generates new attacks targeting the defense just added
- Builds a **permanent regression test suite** as a byproduct
- Reference: AutoVoiceEvals went 25% → 100% success rate with this pattern

---

## Recommended starting point

Use **existing repos** rather than building from scratch:

| Asset type | Recommended repo | Custom work needed |
|---|---|---|
| Single prompts | `autoresearch-anything` (zkarimi22) | Eval cases + judge criteria |
| SKILL.md files | Universal Skill Improver / Balu Kosuri fork on Medium | Swap in your SKILL.md + eval criteria |
| Multi-step workflows | DSPy directly (`dspy.ai`) | Pipeline module definitions + training examples |
| Hardening (all types) | Build as finishing pass on top of any of the above | Adversarial scenario design |

**The one thing no repo can give you** — always write yourself:
- `eval_cases.json` — 10–30 test inputs with expected outputs
- `judge_criteria.txt` — binary yes/no rubric for scoring outputs
- `optimize.md` — constraints and goals specific to your asset

This is where 80% of human effort should go. The quality of the evaluator determines everything.

---

## Relevant repos and resources

- `github.com/karpathy/autoresearch` — original (ML training context, but read `program.md` carefully)
- `github.com/zkarimi22/autoresearch-anything` — generalized CLI, run `npx autoresearch-anything`
- `github.com/WecoAI/awesome-autoresearch` — curated list of use cases and open source implementations
- `github.com/greyhaven-ai/autocontext` — adds Pareto optimization, component sensitivity profiling
- `dspy.ai` — DSPy framework with GEPA optimizer, Claude-compatible
- `github.com/zou-group/textgrad` — TextGrad for fine-grained prompt refinement (complementary to DSPy)

---

## First task suggestion

Start with **Strategy 1** on one simple prompt as a learning exercise before tackling SKILL.md or pipelines:

1. Pick one prompt you use regularly
2. Write 15–20 eval cases with expected outputs
3. Write 5–6 binary judge criteria
4. Run `npx autoresearch-anything` and configure it to point at your prompt file
5. Let it run 20–30 cycles and review the optimization trace

This gives you intuition for the loop before scaling to more complex assets.
