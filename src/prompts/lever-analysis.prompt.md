# Lever Analysis Prompt

## Purpose
Given the asset intake report + the user's goal + 1-3 scored seed examples, identify the parameters ("levers") that explain the quality variation. This is the core diagnostic step. Get this right and the rest of autotune is mechanical.

## Inputs Expected
- Asset intake report (from Stage 1)
- User's goal statement (what does a 5/5 look like? what makes it a 1/5?)
- 1–3 scored (input → output → score) pairs from the user
- Any "why" notes the user provided with their scores

## Analysis Process

### Step 1: Extract Signal from Scores

For each scored example, note:
- What did the high-scoring outputs do that the low-scoring outputs didn't?
- What did the low-scoring outputs do that the high-scoring outputs avoided?
- What do the user's "why" notes say explicitly?
- What's implied but not stated? (read between the lines)

If there's only 1 example: compare it against the goal statement. A 5/5 example tells you what to preserve. A 1/5 example tells you what to fix.

### Step 2: Identify Dimensions

Dimensions are the axes of variation that the user implicitly uses to judge quality. They are NOT the same as the asset's existing criteria — they are what the user actually cares about, which may or may not be captured in the asset.

Extract 3–5 dimensions. Name them concisely.

Examples of dimensions:
- **Voice authenticity**: does it sound like the user wrote it, or does it sound AI-generated?
- **Specificity**: does it use concrete, specific language or vague generalizations?
- **Structural adherence**: does it follow the defined format?
- **Depth**: does it go beyond surface-level to show genuine insight?
- **Brevity**: does it respect word count / length constraints?
- **Constraint compliance**: does it follow the guardrails (no em dashes, no jargon, etc.)?
- **Audience fit**: does it speak to the right reader?
- **Actionability**: does it give the reader something concrete to do or think about?

Derive dimensions from the evidence, not from a generic list. Only include a dimension if you can point to a specific signal in the examples or goal statement that supports it.

### Step 3: Map Levers

For each dimension, identify:
- Which specific part of the asset currently controls it? (the "lever")
- What is the lever currently set to? (its current value / state)
- Is the lever present but weak (vague, underspecified)?
- Is the lever missing entirely (gap)?
- Is the lever present but counterproductive (conflicting with another part of the asset)?

Lever types by asset type:

| Asset Type | Possible Levers |
|---|---|
| Prompt | Guardrail rules, example quality, intake questions, rubric criteria, structural template, tone instructions |
| Skill | Argument spec, step definitions, step input/output contracts, fallback conditions, backing prompt link |
| Agent | Tool list, persona statement, constraint rules, output format spec, delegation criteria |
| Instructions | Rule specificity, section structure, coverage gaps, contradictions between rules, example quality |
| Script | Input schema, output contract, error message quality, hardcoded values, assertions |
| Hook | Trigger condition, action scope, output format, timeout, permission policy |
| Workflow | Step contracts, handoff format, acceptance criteria, error paths |
| Orchestrator | Delegation rules, task decomposition, escalation policy, output contract aggregation |

### Step 4: State Hypotheses

For each dimension + lever pair, write one hypothesis:

> "Output scores higher when [lever] is [direction/condition]"

Be specific. Bad hypothesis: "Output scores higher when voice is better."
Good hypothesis: "Output scores higher when the guardrails section includes a specific prohibition against em dashes and parallel list structures."

Good hypotheses point directly to a testable change in the asset.

## Output Format

```
## Lever Analysis

### Dimensions Found
[derived from: goal statement + scored examples — cite your evidence for each]

| # | Dimension | Evidence |
|---|---|---|
| 1 | [name] | [specific signal from examples or goal] |
| 2 | ... | ... |

### Lever Map

| Dimension | Lever Location | Current State | Status |
|---|---|---|---|
| [dimension] | [exact section/line in asset] | [what it currently says] | Present + strong / Present + weak / Gap / Conflicting |

### Hypotheses

1. Output scores higher when [lever 1] is [condition]. Currently: [what the asset does instead].
2. Output scores higher when [lever 2] is [condition]. Currently: [gap — no lever exists for this].
3. ...

### Gaps (Dimensions with No Lever)
[List dimensions where the asset has no mechanism to control the output on that axis]
[For each gap: "No rule, example, or constraint in the asset currently addresses [dimension]. This is likely why [evidence from scored examples]."]

### Priority Order
Rank the levers by expected impact on score (highest first):
1. [highest impact lever] — [why: cite evidence from scored examples]
2. ...
```

## Calibration Check

Before presenting to the user, do a quick self-check:
- Do the hypotheses make specific, falsifiable predictions? (If not, they're too vague.)
- Can each hypothesis be tested by generating 2 outputs (one with lever applied, one without)?
- Are the levers grounded in the asset text, not in abstract principles?

If a hypothesis is not falsifiable or not grounded in the asset text, drop it or refine it until it is.
