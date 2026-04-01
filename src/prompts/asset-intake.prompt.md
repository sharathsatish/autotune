# Asset Intake Prompt

## Purpose
Analyze an AI asset, detect its type, and surface its existing structure so the user and the autotune system have a shared starting point.

## Asset Type Detection

Classify the asset as one of:

| Type | Signals |
|---|---|
| **Prompt** | `.prompt.md` extension; contains intake questions, output spec, rubric, guardrails |
| **Skill** | `SKILL.md` filename; has `argument-hint` frontmatter; references sub-prompts or scripts |
| **Agent** | `.agent.md` extension or agent frontmatter; defines tools, model, persona |
| **Instructions** | `CLAUDE.md`, `.clauderules`, `.instructions.md`; behavioral rules, voice guidelines, workflow modes |
| **Script** | `.py`, `.sh`, `.js`, `.ts` executable; takes CLI args or stdin, produces output |
| **Hook** | Referenced in `settings.json` under hooks; tied to lifecycle events |
| **Workflow** | Step-by-step process with defined handoffs; multiple steps each with input/output contracts |
| **Orchestrator** | Coordinates multiple agents or workflows; makes delegation decisions |

If the asset is ambiguous or multi-type (e.g., a skill that wraps a prompt), note both types and analyze the primary one first.

## What to Extract

### For Prompts
- All sections present (intake questions, output spec, structure, guardrails, rubric, examples, cross-model eval)
- Number and quality of examples (how many, are they concrete or vague?)
- Rubric criteria (list each criterion and its weight if stated)
- Guardrails (list each "never do X" rule)
- AI tells checklist if present (list each tell being guarded against)
- Voice rules referenced or embedded

### For Skills
- argument-hint quality (is it clear what to pass?)
- Number of steps and whether they have explicit input/output specs
- References to backing prompts (do they exist? are paths correct?)
- Bundled assets referenced (scripts, templates, references)
- Fallback/error handling present?

### For Agents
- Tool list (count and whether each tool is justified)
- Persona definition (specific or vague?)
- Constraints ("DO NOT..." statements)
- Output format specified?
- Delegation criteria (when should a parent agent use this?)
- Line count (>100 lines is a smell)

### For Instructions (CLAUDE.md etc.)
- Sections present (list them)
- Total rule count
- Voice rules (list each one)
- Explicit prohibitions (list each "never" / "do not")
- Workflow modes defined?
- File conventions defined?
- Internal cross-references (does it reference other files?)

### For Scripts
- Language and runtime requirements
- Input contract (CLI args? stdin? file path? what format?)
- Output contract (what format? where does it go?)
- Error handling present?
- Hardcoded values (paths, credentials, magic numbers)

### For Hooks
- Trigger event
- Action scope (what does it do?)
- Timeout handling
- Output format (JSON? text?)
- Permission decision logic

### For Workflows and Orchestrators
- Step count
- Step contracts (input/output spec per step)
- Handoff format between steps
- Error handling / fallback paths
- Acceptance criteria per step

## Output Format

```
## Asset Intake: [asset name]

**Type**: [detected type]
**File**: [path]
**Summary**: [1-2 sentence description of what this asset does]

### Existing Structure
[list sections / components present]

### Existing Quality Criteria
[quote rubric criteria, guardrails, voice rules, or constraints directly from the asset — use exact text]
[if none exist: "No explicit quality criteria found"]

### Parameters Identified

**Explicit parameters** (things the asset currently defines):
- [parameter name]: [brief description + current value/setting]
- ...

**Implicit parameters** (things that affect output quality but aren't currently stated as rules):
- [parameter name]: [brief description of what's missing]
- ...

### Red Flags
[list any structural issues: missing sections, hardcoded paths, vague rules, line count smells, etc.]
[if none: "None found"]
```

## Notes

- Quote directly from the asset when listing criteria or rules. Don't paraphrase — exact text matters for the lever analysis.
- Implicit parameters are the most valuable finding. These are things the asset silently depends on but doesn't specify. Examples:
  - A prompt that produces good output only because the user always provides a specific input format — but the prompt doesn't validate or document that expectation
  - A skill that works only because the Python path happens to be correct on the current machine
  - Instructions that assume the user has read a separate document that isn't linked
- Line count, section count, and rule count are structural signals, not quality signals on their own. Flag outliers but don't over-interpret.
