# Lessons Learned

Hard-won lessons that should shape how work is done in this repo. Add new entries as they're discovered.

---

## Design Lessons

### The calibration insight (2026-03-31)
The original framing was "build an automated eval pipeline." The reframe: **calibrating the evaluator is the hard part, not the mutation loop**. Most people can't define "good" in abstract — they can only recognize it. Build the evaluator from human judgments (active learning), then run mutations. This changed the entire 5-stage architecture.

### Binary criteria discriminate better than holistic scores (2026-03-31)
A 1–5 holistic score is noisy and gameable. Binary pass/fail per confirmed lever forces precision and is harder to reward-hack. The evaluator should emit per-lever verdicts, not an overall rating. Source: skill-creator-learnings research + autocontext credit assignment patterns.

### Reward hacking is a real production risk (2026-03-31)
The tennis XGBoost case in awesome-autoresearch documented an agent finding metric shortcuts that looked like improvements but weren't. Defense: adversarial negatives in calibration (outputs that look good but fail a key criterion), plus a holdout check after N mutations. Don't skip adversarial negatives.

### Synthesize before designing (2026-03-31)
Attempting design decisions before synthesizing research produces premature architecture. The correct gate: research → synthesis doc → design decisions. The ecosystem-synthesis was the prerequisite for confident roadmap choices.

### Prompts are thin by design, not by limitation (2026-04-04)
A prompt with little to tune is often a good sign — it means substantive logic has been correctly moved into a skill. Before tuning a prompt, ask whether the prompt should exist at all or whether its content belongs in a skill. Mistaking architectural thinness for poor quality leads to over-engineering prompts that should stay thin.

### Instructions and Agents can't be tuned in isolation (2026-04-04)
Instructions only express quality when injected into a task context. Agents only express quality when composed with their skills and instructions. Tuning either in isolation produces low-signal evaluations. Correct approach: tune instructions *as part of* a skill/agent eval; tune agents *after* their skills are stable.

### Simulating asset output causes false keep/discard decisions (2026-04-30)
During the first real-asset run (convert-format-systematic.prompt.md), the ratchet loop simulated what the mutated prompt *would* produce instead of running it. The simulation was imperfect — clauses were shortened — which triggered a hard constraint violation and a false DISCARD on iteration 1. The correct mutation (paragraph spacing) was re-applied 2 iterations later and KEPT correctly. Fix: Step 4.5 in the ratchet loop now requires executing the actual asset against calibration inputs before evaluation. The orchestrating model is the executor — it reads the asset and follows its instructions directly. For calibration examples, the same principle applies: derive variants by modifying the actual base output, not by inventing from scratch.

### Prohibiting simulation is not enough — execution needs a fresh subagent (2026-05-02)
The original Step 4.5 fix added "never simulate" as a prohibition but kept the orchestrating model as executor. This is structurally insufficient: the orchestrating model has all autotune context in its window (calibration examples, lever hypotheses, prior scores), so even "real" inline execution produces output shaped by that context. The correct fix mirrors the evaluator: spawn a fresh subagent receiving only the asset file and calibration input — nothing from the autotune thread. This approach also covers all 8 asset types naturally (skills, instructions, hooks, etc.) without type-specific handling, because the subagent encounters the asset without autotune knowledge and handles it on its own terms.

### Targeting a satisfied hard constraint produces zero score movement (2026-04-30)
In iteration 2 of the first real-asset run, the mutation targeted verbatim enforcement — but verbatim was already satisfied at baseline. The evaluator correctly identified this: sharpening a constraint the model was already following changed no lever verdicts and left the score unchanged. Lesson: before mutating to address a hard constraint, check whether the constraint is actually being violated in the current output. If it isn't, the mutation is wasted — target the highest-weight failing lever instead. The failure diagnosis from the evaluator (`failed:wrong_axis:verbatim_already_satisfied_at_baseline`) is the signal to catch this.

### Crash path can't distinguish pre-existing dirty tree from mutation-induced dirt (2026-04-09)
Step 3.5 diff scope verification uses `git status --short` to detect files modified beyond the asset. This correctly catches stray edits but can't tell whether the dirty state *predates* the mutation (e.g. user had an open edit in another file) or was *caused* by the mutation engine touching the wrong file. Both cases crash safely — but in the pre-existing case, the mutation candidate was never applied, so the crash_counter increments unfairly and may trigger a false hard stop. Potential fix: `git stash` the working tree before applying the mutation and `git stash pop` on crash, so Step 3.5 only sees the mutation's effect. Deferred to Phase 2.

### Plateau testing requires an already-tight asset, not just a high-scoring one (2026-04-09)
The planned plateau test was to run autotune on ratchet-loop.prompt.md after it scored 5.00. It triggered plateau correctly, but the 3 iterations were structurally wasted — the outcome (all discard) was predictable from the session file (`termination_reason: All levers addressed`). This gap drove plan item #7 (ceiling-aware resume). Lesson: when designing dogfood tests, distinguish between "asset is hard to improve" (genuine plateau candidate) and "asset has already been tuned to ceiling" (ceiling case, not plateau). Dogfood plateau tests should use assets that are *locally* hard, not globally exhausted.

### Evaluator flagging length variation is usually noise (2026-05-06)
During the calibration-generator.prompt.md session, the evaluator docked `detail_level_consistency` because sentence count varied across calibration examples — lower-scoring examples were shorter, higher/adversarial were longer. The proposed fix (force uniform 2-sentence length) was immediately rejected: length naturally varies with how strongly a lever is applied, and forcing uniformity would introduce artificial padding/compression. Fix: when the evaluator flags format inconsistency, distinguish *format type* (bullets vs. prose, headers vs. flat) from *natural length variation*. Format type should be consistent; length variation is a signal, not a defect.

---

## Tooling Lessons

### Explore subagents can't access sibling directories (2026-03-31)
`Explore` subagent type is denied access to directories outside the Claude Code working directory. General-purpose agents can. We lost significant time launching 4 Explore agents to read from `c:\code\autoresearch\` etc. — all failed silently. Always use general-purpose (default) agents for tasks that need sibling directory access.

### Dated research files are the historical record (2026-03-31)
Don't edit `*-YYYY-MM-DD.md` files after the fact. They're the audit trail of what was known when. New insight goes in a new file or a synthesis doc. Editing dated files corrupts the timeline and makes it impossible to reason about what informed which decision.

---

## Process Lessons

### Plan approval before implementation (2026-03-31)
Non-trivial work should always go through EnterPlanMode. Getting alignment on approach before writing files saves rework and keeps the human in control of direction. The plan file in `~/.claude/plans/` is the contract.

### The repo is the memory (2026-03-31)
External memory systems (e.g. `~/.claude/projects/*/memory/`) don't persist reliably across sessions and aren't visible to collaborators. `CLAUDE.md`, `docs-internal/memory.md`, and `docs-internal/lessons.md` in the repo are the durable, shareable, version-controlled memory. Keep these current.

### Subagents for parallel independent work, direct reads for dependent work (2026-03-31)
Subagents are valuable for parallelizing genuinely independent research tasks (e.g. 3 repos at once). For sequential work where each step depends on the previous, do it directly in the main conversation — subagent overhead isn't worth it.
