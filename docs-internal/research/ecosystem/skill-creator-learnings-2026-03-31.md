# Learnings from Claude's Skill-Creator — Full Ecosystem Analysis
# 2026-03-31

Source files read:
- `skills/skill-creator/SKILL.md` — orchestration instructions
- `skills/skill-creator/agents/grader.md` — assertion grader agent
- `skills/skill-creator/agents/comparator.md` — blind A/B comparator agent
- `skills/skill-creator/agents/analyzer.md` — benchmark pattern analyzer + post-hoc analysis agent
- `skills/skill-creator/scripts/run_eval.py` — trigger accuracy evaluator
- `skills/skill-creator/scripts/run_loop.py` — description optimization loop
- `skills/skill-creator/scripts/improve_description.py` — LLM-driven description improver
- `skills/skill-creator/scripts/aggregate_benchmark.py` — benchmark aggregation
- `skills/skill-creator/scripts/quick_validate.py` — schema validation
- `skills/skill-creator/references/schemas.md` — full JSON schemas

---

## The architecture at a glance

The skill-creator is not one evaluator — it's a pipeline of specialized agents and scripts with strict data contracts between them:

```
Executor subagent → metrics.json
                  → outputs/
                  → transcript

Grader agent ← transcript, outputs/, metrics.json
             → grading.json (assertions + claims + eval_feedback + timing)

Aggregate script ← grading.json (all runs)
                 → benchmark.json (mean ± stddev per config, delta)

Analyzer agent ← benchmark.json
              → notes[] (patterns stats hide)

Comparator agent ← output_A, output_B, eval_prompt
                 → comparison.json (winner + rubric + per-assertion)

Analyzer agent ← comparison.json, both SKILL.md, both transcripts
              → analysis.json (why winner won, prioritized suggestions)

run_eval.py ← eval_set.json, skill description
            → trigger_results.json (per-query trigger rates)

improve_description.py ← trigger_results.json, history (blinded)
                       → new_description

run_loop.py ← eval_set.json, skill path
            → best_description (by held-out test score)
```

Autotune has one `evaluator.prompt.md` doing all of this inline. The skill-creator decomposes into narrow, stateless agents with JSON contracts between them.

---

## Learning 1: The Grader does three things autotune's evaluator doesn't

### 1a. It critiques the assertions themselves (meta-evaluation)

The grader's job is not just to grade outputs — it's also to flag weak assertions:

> "A passing grade on a weak assertion is worse than useless — it creates false confidence."

It flags:
- Assertions that would pass even for clearly wrong outputs ("file exists" but doesn't check content)
- Important outcomes the assertions completely miss
- Assertions that can't actually be verified from the available outputs

The output `eval_feedback` section contains these suggestions back to the skill creator.

**Implication for autotune**: The calibration round should include a meta-evaluation step. After the human scores calibration examples, autotune should check: are the binary criteria *discriminating*? Would a criterion pass even if the lever was set wrong? If yes, that criterion is weak and should be rewritten. This is a feedback loop on the evaluator itself — currently autotune has none.

### 1b. It extracts and verifies *implicit claims* from outputs

Beyond predefined assertions, the grader extracts claims the executor makes ("Used pypdf", "All 12 fields filled") and verifies each:
- Factual: can be checked against outputs
- Process: can be verified from the transcript
- Quality: evaluated whether the claim is justified

**Implication for autotune**: The evaluator prompt should not just score against the explicit binary criteria. It should also extract implicit claims from the mutated output and flag any that appear unverified. This catches "surface compliance" — an output that looks right but isn't.

### 1c. It distinguishes surface compliance from genuine completion

> "FAIL when: the evidence is superficial — the assertion is technically satisfied but the underlying task outcome is wrong or incomplete (e.g., correct filename but empty/wrong content)"

The burden of proof to PASS is on the expectation. Uncertainty = FAIL.

**Implication for autotune**: autotune's evaluator should have this rule explicitly baked in. A mutation that produces a structurally correct output but with empty or wrong content should FAIL, not PASS with a caveat.

---

## Learning 2: The Analyzer plays two completely different roles

`analyzer.md` is one file with two distinct sections:

### 2a. Post-hoc analysis (after blind comparison)

After the comparator picks a winner, the analyzer "unblinds" and:
- Reads both SKILL.md files and their transcripts
- Scores **instruction-following** (did the agent actually follow the skill? 1-10)
- Identifies which specific skill instructions caused the winner to win
- Generates prioritized improvement suggestions organized by category:

| Category | What it covers |
|---|---|
| `instructions` | Prose changes to the skill body |
| `tools` | Scripts, templates, utilities to add/modify |
| `examples` | Example inputs/outputs to include |
| `error_handling` | Guidance for handling failures |
| `structure` | Reorganization of skill content |
| `references` | External docs/resources to add |

Each suggestion has `priority` (high/medium/low) and `expected_impact`.

**Implication for autotune**: The mutation engine doesn't just propose changes — it should categorize them by the same taxonomy. This gives the mutation engine a structured vocabulary for what kind of change it's making, which makes the change traceable and makes the "one lever at a time" rule more precise. Right now autotune's mutations are freeform text changes. Categorizing them as `instructions / tools / examples / error_handling / structure / references` makes lever identity explicit.

### 2b. Benchmark pattern analysis (standalone mode)

When analyzing aggregate benchmark data, the analyzer flags:
- **Non-discriminating assertions**: pass 100% in both with-skill and without-skill → the assertion adds no signal
- **Assertions that the skill actively hurts**: always fails with-skill but passes without
- **Flaky evals**: high variance (50% ± 40%) → may be non-deterministic, unreliable for optimization
- **Time/token tradeoffs**: skill adds 13s but improves pass rate by 50% → worth it? user decides

**Implication for autotune**: Stage 4 (calibration) should include a pattern check after human scores come in. Before proceeding to Stage 5, ask: are any of the calibration criteria non-discriminating? Do any of the synthetic examples show high variance (the human would have scored them differently if seen again)? If yes, those are weak levers and the mutation engine shouldn't waste cycles on them.

---

## Learning 3: The Blind Comparator generates its rubric dynamically

The comparator doesn't use a fixed rubric — it generates evaluation criteria from the task:

> "Adapt criteria to the specific task. For example:
> - PDF form → 'Field alignment', 'Text readability', 'Data placement'
> - Document → 'Section structure', 'Heading hierarchy', 'Paragraph flow'
> - Data output → 'Schema correctness', 'Data types', 'Completeness'"

Two dimensions are always present (Content, Structure), but the specific criteria within each dimension are task-derived.

The comparator uses assertions as **secondary evidence only** — primary judgment is the rubric score. This separates "did it formally pass the criteria" from "is this actually better."

**Implication for autotune**: when the mutation engine evaluates a mutation candidate, it should run two scoring passes:
1. Binary criteria pass rate (from the calibrated evaluator)
2. A holistic rubric comparison (old version vs. new version, same inputs)

Only mutations that win on both should be presented as strong recommendations. Mutations that pass binary criteria but lose holistic comparison need a flag: "technically scored better but may be worse in practice."

---

## Learning 4: Trigger evaluation is a real engineering problem

`run_eval.py` doesn't just "run the skill and see if it triggers." The mechanism:

1. Creates a temporary `.claude/commands/<skill-name-uuid>.md` with the test description
2. Runs `claude -p <query> --output-format stream-json --include-partial-messages`
3. Listens to the **stream events** (`content_block_start`) to detect triggering *before* the full response
4. Looks for the Skill or Read tool referencing the unique temp command file name
5. Runs each query 3 times, uses 50% trigger rate as the pass threshold (to handle non-determinism)
6. Removes `CLAUDECODE` env var to allow nesting `claude -p` inside a Claude Code session

The early detection (from `content_block_start`) is important — it means you know if the skill triggered before spending tokens on execution.

**Implication for autotune**: trigger accuracy measurement for skill assets requires actual `claude -p` subprocess invocations, not just LLM judgment about whether a description "sounds right." If autotune wants to offer trigger accuracy as a lever for skill assets, it needs this infrastructure. This is a non-trivial addition — it should be scoped as a "Stage 6: Trigger Optimization" that runs after the main mutation loop, not embedded in Stage 3-5.

Hard constraints discovered: description max 1024 chars, name max 64 chars (kebab-case only), no angle brackets in description.

---

## Learning 5: The description improver explicitly fights overfitting

The `improve_description.py` prompt to Claude includes:

> "I DON'T want you to produce an ever-expanding list of specific queries. Instead, try to generalize from the failures to broader categories of user intent and situations where this skill would be useful or not useful."

Reasons:
1. Avoid overfitting to the specific test cases
2. Description length limit (1024 chars) — can't fit a query list anyway

And for iteration strategy:
> "Be creative and mix up the style in different iterations since you'll have multiple opportunities to try different approaches and we'll just grab the highest-scoring one at the end."

This is an explicit **exploration** strategy: don't hill-climb greedily, try diverse variations and pick the best by held-out score.

The history passed to the improver is **blinded** — test scores stripped before being shown to the improvement model, so it can only see train scores and can't cheat by optimizing toward the test set.

**Implication for autotune's mutation engine**: the mutation engine should not always hill-climb the current best lever. After 2-3 mutations on the same lever, it should try a qualitatively different approach (different section of the asset, different mutation category). The "5 consecutive failures = plateau" rule is too conservative — exploration should happen sooner. The current best mutation should be selected by held-out score, not training score.

---

## Learning 6: The history schema tracks version lineage, not just a list

`history.json` uses parent pointers:

```json
{
  "iterations": [
    {"version": "v0", "parent": null, "expectation_pass_rate": 0.65, "grading_result": "baseline"},
    {"version": "v1", "parent": "v0", "expectation_pass_rate": 0.75, "grading_result": "won"},
    {"version": "v2", "parent": "v1", "expectation_pass_rate": 0.85, "grading_result": "won", "is_current_best": true}
  ]
}
```

This is a version DAG, not a flat list. It supports:
- Branching (try two different mutations from the same parent)
- Rolling back to a previous best
- Understanding the full lineage of a change

**Implication for autotune**: `.autotune-session.md` should have this structure. Each applied mutation should record its parent version hash/snapshot, the lever it changed, the score delta, and whether it's the current best. This is the "flywheel" — optimization history becomes documentation of why the asset looks the way it does. It also makes rollback safe: you can always reconstruct any previous version from the lineage.

---

## Learning 7: The benchmark schema has strict field names the viewer depends on

From `schemas.md`:
> "Using `config` instead of `configuration`, or putting `pass_rate` at the top level of a run instead of nested under `result`, will cause the viewer to show empty/zero values."

The viewer reads: `run.configuration` (not `config`), `run.result.pass_rate` (nested), `run.eval_name` (used as section header).

The `delta` field is computed strings like `"+0.50"` not floats.

**Implication for autotune**: when autotune generates its session log and calibration results, it should define the schema upfront and stick to it rigorously. Downstream consumption (even just the human reading a markdown summary) depends on consistent field names. The design session notes mention `.autotune-session.md` but don't define its schema. This needs a schema doc.

---

## Learning 8: The validation gate enforces specific frontmatter rules

`quick_validate.py` enforces:
- Allowed frontmatter keys: `name`, `description`, `license`, `allowed-tools`, `metadata`, `compatibility`
- Name: kebab-case, max 64 chars, no consecutive hyphens
- Description: max 1024 chars, no angle brackets (`<` or `>`)
- No extra keys allowed

**Implication for autotune**: Stage 1 (intake) for Skill assets should include a validation pass. If the skill fails validation, surface it immediately — a skill with an invalid description can't be correctly evaluated for trigger accuracy. The validator should also flag descriptions over 800 chars (approaching the 1024 limit before even being optimized).

---

## What the full picture adds to the previous research note

The first research note captured high-level design principles. Reading the full implementation reveals:

| Finding | Previous note | This note |
|---|---|---|
| Binary assertions | Mentioned conceptually | Grader schema fully specified: `text`, `passed`, `evidence` |
| Baseline comparison | Mentioned | Implemented as parallel subagent runs with comparison.json |
| Meta-evaluation (eval self-critique) | Not in previous note | Grader generates `eval_feedback` on weak assertions |
| Implicit claims extraction | Not in previous note | Grader verifies factual/process/quality claims from output |
| Analyzer dual role | Not in previous note | Post-hoc analysis AND benchmark pattern analysis |
| Mutation category taxonomy | Not in previous note | `instructions/tools/examples/error_handling/structure/references` |
| Non-discriminating assertion detection | Not in previous note | Analyzer flags assertions passing in both configs |
| Trigger eval mechanism | Mentioned as "needs engineering" | Full implementation: subprocess, stream JSON, early detection |
| Description 1024-char limit | Not mentioned | Hard limit; validator enforces; improver has safety net |
| Exploration vs. exploitation | Not in previous note | Explicitly designed to diversify across iterations, pick best by test |
| Version lineage (DAG, not list) | Mentioned briefly | history.json schema with parent pointers |
| Session schema | Mentioned as needed | Fully specified schemas for all intermediate artifacts |
| Instruction-following score | Not in previous note | Analyzer scores 1-10 + lists specific deviations |

---

## Design changes to autotune implied by this analysis

Roughly in priority order:

**High — add these to the core design:**

1. **Decompose `evaluator.prompt.md` into three focused agents**: Grader (assertions + implicit claims + meta-evaluation), Comparator (blind A/B), Analyzer (benchmark patterns). Even if autotune doesn't run them all by default, having them as separate sub-prompts makes the evaluation pipeline composable.

2. **Add eval self-critique to Stage 4**: after calibration scores come in, run a check: are any criteria non-discriminating? Would any criterion pass even if the lever was set wrong? Flag weak criteria before starting Stage 5.

3. **Implicit claims extraction in the evaluator**: evaluator should extract and verify claims in the mutated output, not just check the predefined criteria. This catches surface compliance.

4. **Categorize mutations by type**: use the taxonomy `instructions / tools / examples / error_handling / structure / references`. Each mutation proposal should state its category. This makes the one-lever rule more rigorous — "one lever" means one category change, not one sentence edit.

5. **Structured session schema**: define a schema for `.autotune-session.md` with version lineage (parent pointers), per-mutation scores, and lever/category metadata. This is the flywheel artifact.

**Medium — valuable but not blocking:**

6. **Exploration strategy for the mutation loop**: don't hill-climb greedily. After 2-3 mutations on the same lever, propose a mutation in a different category. Select the applied mutation by held-out score (reserve 1-2 calibration examples).

7. **Holistic rubric comparison alongside binary pass rate**: for each mutation, run both the binary criteria check AND a blind rubric comparison (old vs. new). Surface both signals to the user.

8. **Stage 6 for skills: trigger accuracy optimization** — a distinct stage, after the quality mutation loop, that runs trigger eval and description optimization. Requires `claude -p` subprocess infrastructure.

**Low — polish:**

9. **Intake validation for skills**: check description length (flag if >800 chars), name format, frontmatter keys.

10. **Mutation reasoning templates**: analyzer's improvement suggestion format (`priority`, `category`, `suggestion`, `expected_impact`) is a good template for autotune's mutation proposals too. Adopt it.
