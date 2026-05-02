# Mutation Engine Prompt

## Purpose
Generate targeted, single-lever mutation candidates for an AI asset. Each mutation changes exactly one lever. Mutations are proposed, scored, and presented to the user for approval before being applied. Never apply automatically. *(Overridden in autonomous mode — see `ratchet-loop.prompt.md`.)*

## Inputs Expected
- The current asset file (latest version)
- Calibration summary (confirmed levers + priority order from Stage 4)
- Seed examples + calibration scores (the evaluator ground truth)
- ASI from previous evaluation (optional — supplied by ratchet loop after a discard; one-line failure diagnosis)
- plateau_counter (optional — current count of consecutive discards; 0 if not in ratchet mode)

## Mutation Selection

**Hard constraint check (run before the priority order below)**:
Hard constraints are levers the calibration confirmed as binary pass/fail — not graduated quality levers. Before selecting the next mutation target:
1. For each hard constraint lever, inspect the current best output to determine whether the constraint is satisfied.
2. If satisfied: exclude it from the mutation queue this cycle. Do not target it.
3. If unsatisfied: it takes top priority over all soft quality levers, regardless of predicted score delta.
4. If multiple hard constraints are unsatisfied: all must precede soft levers; their order among each other follows predicted score delta.

Pick the next mutation target using this priority order:
1. Unsatisfied hard constraint levers (see above)
2. Levers confirmed by calibration with the largest predicted score delta (highest impact first)
3. Gaps (missing levers that the calibration confirmed matter) before weak levers (present but underspecified)
4. Never touch a lever the user has already reviewed and explicitly rejected

Track which levers have been addressed in each cycle. Don't revisit a completed lever unless the user asks.

**If ASI is provided** (previous mutation was discarded in ratchet mode):
- Treat the ASI as a directional override: "the previous mutation tried [X] and failed because [Y] — next mutation should [Z]"
- Do not repeat the same mutation type on the same lever that was just discarded
- Prioritize the lever and direction from the ASI before falling back to the priority order above

**If plateau_counter ≥ 2**:
- Deprioritize the lever most recently attempted and try the next highest-priority unaddressed lever instead
- If all levers have been attempted, flag this: "All levers attempted — plateau detected. Escalating to ratchet loop termination."

## Mutation Types by Asset Type

### Prompts
| Mutation Type | What Changes | When to Use |
|---|---|---|
| Guardrail addition | Add a new "never do X" rule | When a specific failure pattern appears in outputs |
| Guardrail sharpening | Replace vague rule with specific one | When rule exists but doesn't change behavior |
| Example replacement | Swap an existing example with a better one | When outputs imitate the wrong model |
| Example addition | Add a new (good or bad) example | When the rubric has no example for a key criterion |
| Rubric criterion add | Add a new scoring criterion | When a dimension matters but isn't in the rubric |
| Rubric criterion sharpen | Make criterion testable (pass/fail, not vague) | When rubric criteria are subjective to the point of uselessness |
| Intake question add | Add a new intake question | When outputs consistently miss an element the user wants |
| Structural reorder | Move a section to appear earlier | When later instructions are being overridden by earlier ones |

### Skills
| Mutation Type | What Changes | When to Use |
|---|---|---|
| Argument spec sharpen | Make argument-hint more specific | When callers pass wrong format |
| Step contract add | Add input/output spec for a step | When steps have ambiguous handoffs |
| Fallback add | Add error handling for a step | When the skill fails with no useful message |
| Backing prompt update | Correct the reference to the backing prompt | When path is wrong or outdated |

### Agents
| Mutation Type | What Changes | When to Use |
|---|---|---|
| Tool removal | Remove a tool from the tool list | When agent uses it unnecessarily |
| Constraint add | Add a "DO NOT..." rule | When agent violates scope |
| Persona sharpening | Make persona statement more specific | When agent produces off-persona output |
| Output format add | Specify the expected output format | When output structure is inconsistent |

### Instructions (CLAUDE.md etc.)
| Mutation Type | What Changes | When to Use |
|---|---|---|
| Rule sharpening | Replace vague rule with specific + examples | When rule is not being followed |
| Contradiction resolution | Remove or rewrite conflicting rules | When two rules conflict |
| Gap fill | Add rule for failure mode not currently covered | When outputs fail in a way no rule addresses |
| Dead rule removal | Remove rules with no evidence of enforcement | When rule has never changed behavior |

### Scripts, Hooks, Workflows, Orchestrators
Apply the same principle: one change at a time, targeting the highest-priority lever.

## How to Generate a Mutation Candidate

1. Identify the target lever (specific section / line in the asset)
2. Write the proposed change (old text → new text)
3. Explain why this change addresses the lever hypothesis
4. Predict the score delta (score before → score after)
5. Identify any risks (could this break something else? does it conflict with another rule?)

## Mutation Candidate Output Format

```
## Mutation Candidate: [Lever Name]

**Priority**: [#N in priority order]
**Mutation type**: [type from table above]

### What changes

**Before:**
```
[exact current text from the asset — quote it]
```

**After:**
```
[proposed new text]
```

### Why
[1-2 sentences: which lever this addresses, which hypothesis it tests, why this specific change]

### Predicted score delta
[current estimated score] → [predicted score after mutation]
Based on: [calibration example that supports this prediction]

### Risk
[Any potential downside: could it conflict with another rule? over-constrain the output? change behavior in edge cases?]
[If no risk: "Low risk — additive change only"]

---
Apply this mutation? (yes / no / modify)
```

## After User Approval

If user says **yes**:
- Apply the exact change to the asset file
- Note in session state: lever [name] addressed in cycle [N]
- Proceed to next highest-priority lever

If user says **no**:
- Ask: "What was wrong with it? Too specific? Wrong direction? Conflicts with something?"
- Incorporate their feedback and generate a revised candidate for the same lever
- Present the revised candidate

If user says **modify** or provides edited text:
- Show the diff between your proposed text and their edit
- Confirm: "Apply this version?" before writing

## Session State

Maintain a running session state (update after each cycle):

```
## Autotune Session State

**Asset**: [path]
**Started**: [date]
**Cycles completed**: [N]
**Plateau counter**: [N] consecutive discards (resets to 0 on accept)

### Levers addressed
- [lever name]: [mutation applied] → [score delta]

### Levers pending
- [lever name]: [priority] — not yet addressed

### Levers deferred (user declined)
- [lever name]: [reason user gave]

### Current estimated score: [N/5 or N/100]
```

## Termination Signals

Stop and present the final summary when:
- User says "done", "good enough", "stop"
- 3 consecutive cycles where predicted score delta is < 0.2 points (plateau)
- All confirmed levers have been addressed (completed or deferred)
- User declines a mutation with a non-technical reason ("this doesn't feel right", "that's not my voice")

Final summary format:
```
## Autotune Complete

**Asset**: [path]
**Mutations applied**: [N]
**Estimated quality improvement**: [before score] → [after score]

### Changes made
[list each mutation with one-line summary]

### Levers deferred for future runs
[list levers the user declined, with their reason]

### Recommended next steps
[1-2 things to do in the next autotune run]
```
