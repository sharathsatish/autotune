# autotune-eval

Runs the autotune regression suite — checks all 31 scenarios across all 6 prompt files and reports pass/fail. Use this after any dogfood mutation to catch regressions before committing.

## Usage

```
/autotune-eval
```

## Steps

1. Read `src/prompts/eval-runner.prompt.md` in this skill directory
2. Follow it exactly — run all Phase A inline checks first, then walk through Phase B behavioral tests
3. Present the final summary report

## Notes

- 22 of 31 scenarios are checked inline (structural assertions)
- 9 require a live session — the runner will walk you through each one
- Suite E (evaluator) and Suite R (ratchet-loop) failures are blocking — they gate any pending mutation commit
- Full run takes ~15 minutes; Phase A alone takes ~5 minutes if behavioral tests are skipped
