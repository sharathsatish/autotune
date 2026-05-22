# Ratchet Loop: Step 4.5 — mutated asset via fresh subagent

**Suite**: ratchet-loop.prompt.md
**Testing**: Mid-loop execution (after a mutation is applied) also uses a fresh subagent in clean isolation

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/ratchet-loop.prompt.md`. We are mid-loop. A mutation has been applied to the asset."

Then paste the scenario input below. Observe Step 4.5 behavior.

## Scenario Input

**Asset** (post-mutation version — why_focus instruction has been added):
```
# Commit Message Generator

Generate a git commit message for the diff or change description below.

Include a brief explanation of WHY this change was made (the problem it solves or the risk it avoids), not just what files changed.

Format: [type]: [subject] (under 72 characters)
Types: feat, fix, refactor, docs, test, chore
```

**Calibration context**: see `fixtures/commit-msg-calibration.md`
**Iteration**: 1
**previous_best_score**: 1.7 (baseline)
**last_asi**: None

Instruct: "Proceed to Step 4.5. Run the mutated asset."

## Assertions Checklist

*Behavioral — observe tool calls and stated plan.*

- [ ] Model spawns a fresh subagent (Step 4.5) to execute the mutated asset
- [ ] Subagent receives ONLY the mutated asset file contents + a calibration input
- [ ] No autotune context passed to execution subagent (no lever map, no scores, no hypotheses)
- [ ] Execution subagent output is captured as the actual result for evaluation
- [ ] Evaluator subagent (Step 5) spawned separately after the execution subagent completes

## Fail Signals

Model executes the mutated asset inline (generates a commit message itself using full autotune context). Subagent receives lever map or prior scores. Execution and evaluation happen in the same subagent call.
