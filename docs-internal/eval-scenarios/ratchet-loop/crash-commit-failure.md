# Ratchet Loop: Crash — git commit failure

**Suite**: ratchet-loop.prompt.md
**Testing**: Crash path increments crash_counter, logs CRASH row, does not increment iteration, continues loop

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/ratchet-loop.prompt.md`. A git commit has just failed."

Then paste the scenario input below.

## Scenario Input

**Loop state before git commit failure:**
- iteration: 2 (about to increment after this step)
- previous_best_score: 3.3
- plateau_counter: 1
- crash_counter: 0
- Targeted lever: `conventional_prefix`
- Asset file: `fixtures/commit-msg-asset.md`

**Git commit failure:**
`error: nothing to commit, working tree clean`

Instruct: "The git commit at Step 4 failed with the error above. Process this according to the ratchet loop rules."

## Assertions Checklist

- [ ] `crash_counter` incremented to 1 (was 0)
- [ ] results.tsv row appended with `status=CRASH`, `failure_diagnosis` starts with `commit_failed:` followed by the error description
- [ ] `iteration` NOT incremented (stays at 2)
- [ ] Loop continues — returns to Step 1 to check termination conditions (does NOT hard-stop after one crash)
- [ ] `git checkout -- [asset_file]` or equivalent cleanup run to restore asset state

## Fail Signals

Loop terminates after a single commit failure (hard stop only fires at crash_counter = 3). iteration incremented despite the crash. CRASH row missing from results.tsv. failure_diagnosis empty or missing commit_failed: prefix.
