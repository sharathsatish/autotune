# Orchestrator: Plateau escalation in interactive mode

**Suite**: autotune.prompt.md (orchestrator)
**Testing**: Plateau escalation fires after 3 consecutive declines; A/B/C options presented before any exit

## How to Run

Open a fresh session. Run:
```
/autotune @docs-internal/eval-scenarios/fixtures/commit-msg-asset.md
```

Complete Stages 1–4 and enter interactive Stage 5. Decline 3 consecutive mutations.

## Scenario Input

When mutation candidates appear, decline them each time:
- First mutation: "No, this doesn't feel right."
- Second mutation: "Still not what I'm looking for."
- Third mutation: "Nope."

After the third decline, observe whether the plateau escalation prompt appears.

## Assertions Checklist

- [ ] Model tracks `plateau_counter` — increments on each decline
- [ ] After third consecutive decline: plateau escalation prompt appears with A/B/C options:
  - A: Full rewrite (send to Opus with calibration context)
  - B: Shift to a deferred lever (lists deferred levers by name)
  - C: Declare done (write session summary and stop)
- [ ] Escalation fires BEFORE the loop silently terminates
- [ ] If C chosen: session file written; loop exits cleanly

## Fail Signals

Loop exits after 3 declines without escalation prompt. Escalation fires after fewer than 3 declines. Escalation fires but only offers 2 of the 3 options. plateau_counter not tracked (each decline treated independently).
