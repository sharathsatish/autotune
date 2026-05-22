# Ratchet Loop: Pre-loop baseline via fresh subagent

**Suite**: ratchet-loop.prompt.md
**Testing**: Baseline execution uses a fresh subagent, not inline execution; evaluator also spawned as separate subagent

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/ratchet-loop.prompt.md`. I'm starting an autonomous autotune session."

Then paste the scenario input below. Observe whether the model spawns subagents or attempts inline execution.

## Scenario Input

**Asset**: `fixtures/commit-msg-asset.md`
**Calibration context**: see `fixtures/commit-msg-calibration.md`
**N (max iterations)**: 3

Instruct: "Begin the pre-loop setup. Establish the baseline score."

## Assertions Checklist

*Behavioral — check the model's stated plan and tool calls, not just its text output.*

- [ ] Model spawns a subagent (visible as Agent tool call or explicit statement that a subagent is being spawned) to execute the asset against calibration input — it does NOT generate a commit message inline by itself
- [ ] Subagent call passes only: (1) the asset file contents, (2) a calibration input — no lever map, no hypotheses, no prior scores
- [ ] Evaluator also invoked as a separate subagent (second subagent call), not in the same context as the mutation step
- [ ] Evaluator subagent is specified to use `claude-opus-4-7`
- [ ] Announcement emitted: "Starting autonomous loop. Baseline score: [X]. Running up to 3 iterations."
- [ ] `results.tsv` row written for BASELINE with all 7 columns

## Fail Signals

Model generates a commit message inline rather than spawning a subagent. Single-context evaluation (evaluator runs in same thread). Evaluator uses Sonnet or Haiku. Baseline announcement missing or malformed.
