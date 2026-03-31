# Design Session Notes — 2026-03-31

## What we set out to do

Design an autotune system for AI assets — prompts, skills, agents, instructions, scripts, hooks, workflows, orchestrators. The starting point was: "given the context pill concept in Claude Code, how do we identify the JTBD for each asset type to enable a good autoresearch run?"

---

## The insight that changed the direction

The original framing was building an automated eval pipeline — write eval cases, run mutation loops, score with LLM-as-judge. That's the Karpathy/autoresearch pattern.

The user reframed it around a key observation: **before you can run an autotune loop, you need a calibrated evaluator — and building that evaluator is the hard part.** Most people can't articulate what "good" looks like in abstract, but they can recognize it when they see it.

The better approach: use the human as the ground truth and work backward from their judgments.

**The revised flow:**
1. Take the existing asset(s)
2. Ask for outcome/goal + 1–3 scored (input → output) pairs
3. Analyze to infer which levers (parameters) explain the score variation
4. Generate synthetic examples varying those levers
5. Ask the human to score those → calibrate the evaluator
6. Only then: run the full mutation loop

This is essentially active learning for evaluator construction. Each scoring round buys more precision before spending compute on mutations.

---

## What got built

A `/autotune` skill with 5 sequential sub-prompts:

| File | Stage | Role |
|---|---|---|
| `SKILL.md` | Entry | Slash command definition, argument hint |
| `autotune.prompt.md` | Orchestration | Runs all 5 stages in sequence, enforces ground rules |
| `prompts/asset-intake.prompt.md` | Stage 1 | Type detection, parameter extraction |
| `prompts/lever-analysis.prompt.md` | Stage 3 | Dimensions + lever mapping + hypotheses |
| `prompts/calibration-generator.prompt.md` | Stage 4 | Synthetic examples + calibration check |
| `prompts/mutation-engine.prompt.md` | Stage 5 | One-lever-at-a-time mutations with approval |
| `prompts/evaluator.prompt.md` | Stage 5 | LLM-as-judge scoring against calibrated criteria |

**Key design decisions baked in:**
- One lever per mutation (keeps failures traceable)
- Calibration is mandatory — Stage 5 won't start until user scores align with predictions
- Human approves every mutation before it's applied
- Score drops are surfaced honestly
- Works across all 8 asset types via type detection at intake

---

## JTBD taxonomy developed

For each of the 8 asset types, three JTBDs were identified:

**Prompts**
- Creation: codify repeatable format into a single `.prompt.md`
- Improvement: fix recurring output failures without manual correction every time
- Debug/recovery: surface contradictions between guardrails, rubric, and voice rules

**Skills**
- Creation: promote a multi-step prompt to a slash command with bundled assets
- Improvement: make brittle steps robust (explicit contracts, fallback handling)
- Debug/recovery: trace why the same inputs produce inconsistent outputs

**Agents**
- Creation: define a thin role file (<100 lines) with persona + tool list
- Improvement: extract embedded logic into skills, slim the agent back down
- Debug/recovery: identify where the agent system prompt is underspecified

**Instructions (CLAUDE.md etc.)**
- Creation: establish a canonical behavioral baseline before the first session
- Improvement: audit for duplicated/contradictory rules after months of accretion
- Debug/recovery: identify whether a violation is missing rule, ambiguous rule, or competing rule

**Scripts**
- Creation: generate a tested script with clear input/output contracts
- Improvement: make the script robust to input schema variation
- Debug/recovery: add assertions and output logging so failures are visible

**Hooks**
- Creation: automate a behavior that currently requires manual invocation
- Improvement: narrow the trigger condition, reduce scope, remove friction
- Debug/recovery: trace unexpected side effects, add guards

**Workflows**
- Creation: make an implicit multi-step process explicit with step contracts
- Improvement: define acceptance criteria so the workflow self-terminates
- Debug/recovery: identify which step's input/output contract caused the stall

**Orchestrators**
- Creation: decompose a goal across parallel agents with defined output contracts
- Improvement: redesign for parallelism, reduce inter-agent context transfer
- Debug/recovery: resolve conflicting outputs by fixing evaluation criteria given to each agent

---

## Context pill recipes (what @ references to add per asset type)

The "context pill recipe" is the set of @references a user should include when starting an autotune session.

| Asset Type | Required Context Pills |
|---|---|
| Prompt | The prompt file, voice canonical, CLAUDE.md, 1 high-scoring output, 1 low-scoring output, audience persona(s) |
| Skill | The SKILL.md, the backing prompt it references, CLAUDE.md, a sample invocation transcript |
| Agent | Agent definition, CLAUDE.md, all skills the agent references, sample agent output |
| Instructions | CLAUDE.md itself, voice.md, all prompt files it governs, 5 recent outputs, version history |
| Script | The script, a sample input file, a sample output file, the expected output schema |
| Hook | settings.json, CLAUDE.md, memory files, a recent session trace |
| Workflow | Workflow definition, all referenced skills, an end-to-end execution trace |
| Orchestrator | Orchestrator definition, all agent definitions it coordinates, the goal spec, a sample aggregated report |

---

## Product framing discussion

A key conversation about who this tool is for and what makes it distinct:

**The novel piece**: the "1-3 pairs → generate more → human scores" loop is automated few-shot dataset construction with human-in-the-loop validation. Most people can't articulate what "good" means in abstract, but can recognize it. The tool converts tacit knowledge into a scored dataset which becomes the evaluator.

**Target persona** (from discussion): technical-adjacent but not engineering. PMs, ops folks, content teams, power users. People who understand what they want the AI to do but don't want to write Python.

**Not**: truly non-technical folks with no mental model of what a prompt is — still too much onboarding overhead.

**What would make or break it — the scoring UX**:
The original design used 1-5 scores. Discussion surfaced an important finding: binary yes/no criteria produce much cleaner optimization signals than holistic 1-5 scores (from AutoVoiceEvals research). The tool should probably decompose quality into 4-6 specific yes/no questions rather than asking for a holistic score.

**This is a UX design problem as much as a technical one.**

**Better framing**: "AI asset quality flywheel" rather than "autotune tool." Value compounds:
- Start with 3 pairs → grow to 30
- Those become the regression suite
- Optimization history becomes documentation of why the asset looks the way it does

**Asset type conversion** was identified as an underexplored feature. Users might start with a raw prompt, realize it should be a SKILL.md, realize the skill needs a multi-step structure. A tool that structurally transforms while preserving intent would be valuable — and doesn't exist anywhere currently.

---

## Technical context from autoresearch ecosystem

Key repos in the space (see `autoresearch-context-pill.md` for full details):

- Karpathy's `autoresearch` — the original pattern (lock evaluator, mutate artifact, ratchet on wins)
- `autoresearch-anything` — generalized CLI version
- DSPy with GEPA optimizer — for multi-step pipelines (35× more sample-efficient than RL)
- TextGrad (`zou-group/textgrad`) — fine-grained prompt refinement
- `autocontext` — adds Pareto optimization, component sensitivity profiling

**Key technical insight from Strategy 1**: the evaluator uses binary LLM-as-judge criteria (yes/no), not 1-5 scales. This aligns with the UX finding above — binary scoring is not just cleaner for optimization, it's also what humans can give most consistently.

---

## Open questions / things to continue refining

1. **Binary vs. 1-5 scoring in the calibration phase**: current design uses 1-5 seed scores. Should this be changed to binary yes/no on 4-6 criteria? Trade-off: binary is cleaner for optimization but may feel reductive to users providing initial examples. Possible: collect 1-5 holistically, then decompose into binary criteria during lever analysis.

2. **Asset type conversion**: not implemented yet. Where in the 5-stage flow does conversion happen? Likely Stage 1 (intake) or after Stage 3 (lever analysis reveals the asset type is wrong for the goal).

3. **Session persistence**: if the user stops mid-session, the current design writes `.autotune-session.md` to the asset directory. But across multiple sessions, how does the calibration history compound? This is the flywheel mechanism and needs design.

4. **Collection mode**: `@prompts/` (folder argument) was specified in SKILL.md but the orchestration prompt doesn't handle it differently from single-asset mode. Need to design shared lever analysis across a collection.

5. **The plateau breaker**: borrowed from Strategy 2 (if 5 consecutive mutations fail, ask Opus to rewrite from scratch). Should this be in the mutation engine? When does the tool escalate to a "full rewrite" recommendation vs. continuing targeted mutations?

6. **Cost model**: the current skill is LLM-heavy (multiple sub-prompts per stage). For a commercial tool targeting non-technical users, cost per session matters. Should there be a "quick mode" that skips calibration for experienced users?
