# everything-claude-code: Skills & Agent Design Patterns
**Date**: 2026-04-01
**Source**: `c:\code\everything-claude-code`

Research question: What rubrics, levers, and design patterns appear in the ECC skill and agent collection that are relevant to autotune?

---

## Agents Examined

- `agents/harness-optimizer.md`
- `agents/gan-evaluator.md`
- `agents/code-reviewer.md`
- `agents/architect.md`

## Skills Examined

- `skills/eval-harness/SKILL.md`
- `skills/prompt-optimizer/SKILL.md`
- `skills/autonomous-loops/SKILL.md`
- `skills/verification-loop/SKILL.md`
- `skills/deep-research/SKILL.md`

---

## Cross-Cutting Patterns

### 1. Persona enforcement via tool restriction

Every agent in ECC uses the frontmatter `tools` list to enforce scope. The `harness-optimizer` has `["Read", "Grep", "Glob", "Bash", "Edit"]` — can't write new files. The `architect` has `["Read", "Grep", "Glob"]` — purely advisory. The `gan-evaluator` has full tools because it needs to run browser tests.

**Lever**: Tool list is a capability fence. Read-only = can't accidentally ship. This is the same pattern we applied to our `reviewer`, `synthesizer`, and `planner` agents.

**Key line** (`harness-optimizer.md:3`): `tools: ["Read", "Grep", "Glob", "Bash", "Edit"]`

---

### 2. Rubric-driven evaluation with calibrated scoring

`gan-evaluator` has a full scoring rubric: weighted composite `(design * 0.3) + (originality * 0.2) + (craft * 0.3) + (functionality * 0.2)`. But importantly it has **anchor descriptions per score level**:
- 1-3: Broken, embarrassing
- 4-5: Functional but AI-generated, tutorial quality
- 6: Decent but unremarkable
- 7: Junior developer's solid work
- 8: Professional quality
- 9: Senior developer quality
- 10: Could ship as real product

**Lever for autotune**: Calibration examples should have anchor descriptions, not just numeric scores. A calibration example that says "this is a 3 because it answers the question but uses vague language" is 10× more useful than "score: 3".

---

### 3. Verdict = binary gate, score = diagnostic

`gan-evaluator` uses: `Verdict: PASS / FAIL (threshold: 7.0)`. The composite score (float) is for diagnosis; the **verdict is binary**. This mirrors the binary criteria principle from skill-creator-learnings.

`code-reviewer` uses: `Approve / Warning / Block` — three levels, but Block is binary ("must fix before merge"). 

**Lever for autotune evaluator hardening**: Score floats are fine for tracking trajectory, but the mutation decision (keep / discard) should be binary. Never "keep with caveats" — that's a discard.

---

### 4. Confidence-filtered output

`code-reviewer.md:22`: "Only report issues you are confident about (>80% sure it is a real problem)." And: "Consolidate similar issues (e.g., '5 functions missing error handling' not 5 separate findings)."

This is noise suppression at the output layer. An evaluator that flags everything is useless — it trains the human to ignore it.

**Lever for autotune**: The evaluator should suppress low-confidence criterion firings. If a criterion produced the same verdict on both baseline and mutation, it should be flagged as non-discriminating (meta-evaluation) rather than silently included in the score.

---

### 5. Feedback must have actionable fix direction

`gan-evaluator.md:161`: "Every issue must have a 'how to fix' — Don't just say 'design is generic.' Say 'Replace the gradient background... with a solid color from the spec palette. Add a subtle texture or pattern for depth.'"

The feedback loop only works if the generator can act on it. Vague feedback → vague mutations → no improvement.

**Lever for autotune Stage 5**: Mutation engine should receive specific failure diagnoses with suggested direction, not just "score went down." This is the TextGrad ASI pattern applied here.

---

### 6. Regression tracking across iterations

`gan-evaluator.md` feedback template includes: "What Improved Since Last Iteration" and "What Regressed Since Last Iteration". This makes the evaluation comparative, not absolute.

**Lever for autotune session flywheel**: The `results.tsv` log should track not just score but per-criterion deltas between iterations. "Clarity improved, but conciseness regressed" is what enables targeted next mutations.

---

### 7. Eval-Driven Development (EDD) — evals as unit tests

`eval-harness` SKILL introduces EDD: "Define expected behavior BEFORE implementation. Run evals continuously during development. Track regressions with each change."

Key eval types:
- **Capability evals**: Can the thing do X?
- **Regression evals**: Did the change break Y?

Key metrics:
- `pass@k`: At least one success in k attempts (reliability)
- `pass^k`: All k trials succeed (consistency)

**Lever for autotune testing strategy**: Stage-level golden traces are capability evals. Regression evals should verify that evaluator hardening didn't break Stage 1-4 behavior.

---

### 8. Grader hierarchy: code > model > human

`eval-harness` defines three grader types in priority order:
1. **Code-based** (deterministic): `grep -q "export function" src/auth.ts && echo "PASS"`
2. **Model-based** (LLM judge): open-ended quality assessment
3. **Human** (manual review): security, edge cases

**Lever for autotune**: Where a lever has a script-testable signal (e.g., response length, format compliance), use a code grader. Reserve LLM judge for semantic quality. This matches the optional `autotune-eval.sh` hook in our evaluator hardening plan.

---

### 9. Autonomous loops: context bridging between iterations

`autonomous-loops` / continuous-claude uses `SHARED_TASK_NOTES.md` to bridge context between independent `claude -p` calls:

> "Claude reads this file at iteration start and updates it at iteration end. This bridges the context gap between independent claude -p calls."

Each iteration sees: what was done, what's next, what helpers are reusable.

**Lever for autotune session flywheel**: The `.autotune-session.md` schema should include a `notes` field for per-iteration observations — not just scores but qualitative notes the agent writes about why a mutation worked or failed. This compounds into better calibration.

---

### 10. De-sloppify: separate cleanup pass vs. negative instruction

`autonomous-loops` documents that adding "don't add unnecessary tests" to the implementer prompt **degrades overall quality**. The correct pattern is a second, dedicated cleanup step in its own context window.

`autonomous-loops.md` (key insight): "Two focused agents beat one constrained agent."

**Lever for autotune autonomous mode**: Don't add "avoid repetition" or "be concise" as mutation constraints. Instead, add a post-mutation cleanup pass that specifically strips known failure modes (word repetition, hedging phrases, over-long openings). This is the ratchet loop equivalent of de-sloppify.

---

### 11. Model routing by complexity tier

`autonomous-loops` shows explicit model routing:
```bash
claude -p --model opus "Analyze architecture and write plan..."   # Deep reasoning
claude -p              "Implement according to plan..."           # Default (Sonnet)
claude -p --model opus "Review all changes for security..."       # Thorough review
```

`ralphinho` DAG routing: trivial → Haiku/Sonnet; large → Opus plan + Sonnet implement + Opus review.

**Lever for autotune**: Stage 2 (lever analysis) and Stage 4 (calibration) are reasoning-heavy and benefit from Opus. Stage 5 (mutation) is execution-heavy and benefits from Sonnet. This is currently unspecified in autotune — adding explicit model recommendations per stage is a lever.

---

### 12. Reviewer ≠ author (independent context window)

`ralphinho` DAG: "The reviewer never wrote the code it's reviewing. This eliminates author bias — the most common reason self-reviews miss problems."

`code-reviewer` is explicitly a separate agent, invoked post-implementation.

**Lever for autotune**: The evaluator that runs in Stage 5 should be invoked as a fresh context, not the same conversation that generated the mutation. This prevents the model from rationalizing mutations it just made. Our `reviewer` agent already embodies this — we should add this as an explicit design principle.

---

### 13. Prompt optimizer: intent classification + scope scoping

`prompt-optimizer` runs a 6-phase analysis before generating an improved prompt:
1. Project detection (read CLAUDE.md, infer stack)
2. Intent classification (new feature / bug fix / research / etc.)
3. Scope estimation (micro / low / medium / high / epic)
4. ECC component matching
5. Missing context detection
6. Workflow + model recommendation

The output always includes: task, stack, acceptance criteria, scope boundaries (what NOT to do), verification steps.

**Lever for autotune asset-intake**: The `asset-intake.prompt.md` Stage 1 should classify asset type and infer scope of the optimization session before asking for goal. Knowing the asset is a "Skill (epic scope)" vs. a "Prompt (micro scope)" should gate which stages run and which model to use.

---

### 14. Skill structure: when-to-activate + when-NOT-to-activate

Every mature ECC skill has explicit trigger and anti-trigger conditions. Example from `prompt-optimizer`:
- Trigger: "user says 'optimize this prompt'"
- Anti-trigger: "user says 'optimize this code' or 'optimize performance'" — these are different tasks

**Lever for autotune SKILL.md**: Add explicit anti-triggers. "Do NOT invoke autotune if you are asked to rewrite an asset from scratch" / "Do NOT invoke autotune if the asset is not in the 8-type taxonomy." This prevents misuse.

---

## Concrete Design Changes for Autotune

### DC-1: Add score anchor descriptions to calibration examples
In `calibration-generator.prompt.md`, require each calibration example to include a one-line anchor: "This is a 3 because X." Binary criteria derived from anchors are more robust than criteria derived from abstract scores.

### DC-2: Mutation verdict is always binary
In `evaluator.prompt.md`, add explicit rule: "The mutation verdict must be KEEP or DISCARD. Never 'keep with notes' or 'tentative keep.'" Score floats track trajectory but don't determine outcome.

### DC-3: Non-discriminating criterion detection
After scoring, the evaluator checks each criterion: "Did this fire differently on baseline vs. mutation?" If it fired the same way on both, flag as non-discriminating. Report to human. (Already in our plan; this research confirms the pattern.)

### DC-4: Mutation engine receives failure diagnosis, not just score
When a mutation is discarded, the evaluator should write a per-failure diagnosis: "Mutation failed because [specific criterion] — try [direction]." This is the input to the next mutation attempt in autonomous mode.

### DC-5: Add explicit model recommendations per stage
In `autotune.prompt.md`, add a model suggestion table: Stage 1-4 Opus (reasoning-heavy), Stage 5 mutations Sonnet (execution), Stage 5 evaluation Opus (judgment). Currently unspecified.

### DC-6: Evaluator runs in a fresh context (not same conversation as mutation)
Design principle: the evaluator that judges a mutation should not be the agent that generated it. In interactive mode this is natural (human mediates). In autonomous ratchet loop mode, the evaluator must be invoked as a subagent, not a continuation.

### DC-7: Add anti-triggers to SKILL.md
Add explicit anti-triggers to prevent autotune from being invoked on out-of-scope tasks (e.g., asset creation from scratch, non-taxonomy assets).

---

## Open Questions

1. **pass@k for prompt optimization**: Should autotune measure reliability across multiple runs (pass@3) or just track single-run trajectories? Multiple runs are expensive but give confidence intervals.

2. **De-sloppify pass in autonomous mode**: After each mutation, should there be a dedicated cleanup step (analogous to ECC's de-sloppify)? Or is cleanup the evaluator's job? These are different: cleanup removes known bad patterns; evaluation judges overall quality.

3. **Model routing gating**: Should model selection be user-configurable or hard-coded in the skill? ECC skills hard-code model tiers; autotune users may have different cost constraints.
