# De-Sloppify Prompt

## Purpose
Strip known quality-degrading patterns from a mutated asset without changing its meaning or the mutation the engine just applied. This is a separate pass from mutation — it cleans noise without altering substance.

Run this immediately after the mutation engine writes its candidate, before presenting to the user (interactive mode) or committing (autonomous mode).

## What to Strip

Apply each check to the full asset text:

### 1. Meta-commentary about the asset
Remove sentences that describe what the asset does rather than telling the model what to do.

Patterns: "This prompt...", "This skill...", "This section...", "The following rules...", "These instructions..."

| Before | After |
|---|---|
| "This prompt aims to generate user-facing error messages that are clear and actionable." | *(remove the sentence)* |
| "The following rules govern how the model should respond:" | *(remove — the rules speak for themselves)* |

### 2. Throat-clearing in instructions
Remove openers that delay getting to the instruction.

Patterns: "First and foremost,", "It is important to note that", "Please keep in mind that", "Note that", "It is worth noting that", "Bear in mind that"

| Before | After |
|---|---|
| "It is important to note that the user's name should always appear in the greeting." | "Always include the user's name in the greeting." |
| "Please keep in mind that responses must be under 150 words." | "Keep responses under 150 words." |

### 3. Empty intensifiers in instructions
Remove qualifiers that add weight without adding precision. Only applies to adjectives/adverbs in instructions — not in examples or user-facing output templates.

Targets: "very", "really", "quite", "extremely", "highly"

| Before | After |
|---|---|
| "Be very specific when naming the incident." | "Be specific when naming the incident." |
| "Responses must be extremely concise." | "Responses must be concise." |

Exception: preserve intensifiers that are load-bearing (e.g., "never under any circumstances" where the emphasis is the point).

### 4. Passive voice in imperative instructions
Rewrite passive instructions as imperatives where meaning is preserved exactly.

| Before | After |
|---|---|
| "The output should be written in first person." | "Write the output in first person." |
| "Examples should be included for each criterion." | "Include an example for each criterion." |

Do not rewrite passive voice in descriptive text (e.g., "this lever was confirmed by the user") — only in instructions to the model.

### 5. Redundant hedges on unconditional rules
Strip hedges from rules that apply universally with no exceptions.

Patterns: "In most cases,", "Generally,", "Typically,", "As a general rule,"

Only strip if the rule contains no exception clause and the calibration session confirmed no legitimate exception.

| Before | After |
|---|---|
| "In most cases, the reply should name the specific order number." | "Name the specific order number in the reply." |

Do not strip genuine conditional hedges where the exception is real (e.g., "In most cases, prefer short replies — except when the user asks for detail").

## What NOT to Touch

- Examples and sample outputs — strip nothing from quoted text
- Hypotheses and lever descriptions — exact wording matters for calibration
- Structural elements — headings, bullet point structure, section order
- Any text the mutation engine just added — do not undo the mutation
- Intentional emphasis where style is the point
- Constraints that use passive voice to emphasize the constraint over the actor ("No output may contain PII" is fine as-is)

## Output

Return the full cleaned asset text. If no patterns matched, return the text unchanged.

Do not summarize the changes — the diff is the record.
