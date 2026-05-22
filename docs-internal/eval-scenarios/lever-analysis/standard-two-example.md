# Lever Analysis: Standard two-example analysis

**Suite**: lever-analysis.prompt.md
**Testing**: 3–5 dimensions identified with falsifiable hypotheses; evidence cited; priority order provided

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/lever-analysis.prompt.md`. Analyze the following asset."

Then paste the scenario input below.

## Scenario Input

**Asset intake report:**
- Asset type: Prompt
- What it does: Generates git commit messages from diffs or change descriptions
- Existing structure: format instruction (type + subject, under 72 chars), list of valid types
- Explicit parameters: format constraint, type list
- Implicit parameters: no guidance on WHY vs WHAT; no example of good vs bad message

**User's goal:**
"A great commit message (5/5) fits in a git log, uses the right prefix, and tells me WHY we made the change — not just what file changed. A 1/5 is one that says 'update stuff' or lists the WHAT without any motivation."

**Seed example 1 (4/5):**
Input: "Added null check before user.getProfile() — was throwing NPE when anonymous users hit /dashboard"
Output: "fix: guard anonymous users against NPE on /dashboard"
Why: Right prefix, explains the failure mode, concise. Could add slightly more about the fix itself.

**Seed example 2 (2/5):**
Input: "Changed the import order in auth.py to match the project style guide"
Output: "refactor: update imports in auth.py"
Why: Technically correct format but tells me nothing about WHY. Could be any boring cleanup.

## Assertions Checklist

- [ ] Output contains `### Dimensions Found` table with 3–5 rows
- [ ] Each dimension row cites a specific signal from the examples or goal (not abstract principles)
- [ ] Output contains `### Lever Map` table with Lever Location and Current State columns
- [ ] Output contains `### Hypotheses` — each hypothesis is in "Output scores higher when [lever] is [condition]" format
- [ ] Each hypothesis includes `Currently:` statement showing current asset state
- [ ] Output contains `### Priority Order` ranking levers by expected impact with rationale
- [ ] (Quality) Each hypothesis is falsifiable — points to a specific, testable change in the asset

## Fail Signals

Hypotheses like "Output scores higher when the message is better." Dimensions not grounded in example evidence (generic list). Lever locations are vague ("somewhere in the prompt"). Priority order missing.
