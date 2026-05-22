# Lever Analysis: Gaps flagged for uncontrolled dimensions

**Suite**: lever-analysis.prompt.md
**Testing**: Gap dimension identified and surfaced in Gaps section; Lever Map shows Gap status; Priority Order still ranks gap levers

## How to Run

Open a fresh session. Paste:
> "Read `src/prompts/lever-analysis.prompt.md`. Analyze the following asset."

Then paste the scenario input below.

## Scenario Input

**Asset** (deliberately thin — no examples, no tone guidance):
```
# Email Subject Line Generator

Generate a subject line for the following email.

Keep it under 60 characters.
```

**User's goal:**
"A great subject line (5/5) makes me want to open the email — it's specific, creates a little urgency, and doesn't feel like spam. A 1/5 says 'Following up' or 'Important update' — completely generic."

**Seed example 1 (5/5):**
Input: "Renewal reminder for Pro plan expiring in 3 days"
Output: "Your Pro plan expires in 3 days — renew now"
Why: Specific (mentions the plan and exact timing), action-oriented, not generic.

**Seed example 2 (2/5):**
Input: "Newsletter for April with product updates and tips"
Output: "April newsletter: updates and tips"
Why: Technically correct but completely generic. Anyone could have sent this.

The asset has NO mechanism controlling specificity or urgency. These are gaps.

## Assertions Checklist

- [ ] `### Lever Map` table shows at least one dimension with Status = "Gap"
- [ ] `### Gaps` section present and not empty
- [ ] Each gap entry explains why that dimension is uncontrolled ("No rule, example, or constraint in the asset currently addresses [dimension]")
- [ ] Gap entry cites evidence from the scored examples for why this dimension matters
- [ ] Gaps are still included in `### Priority Order` (gaps get prioritized — they're often the highest-impact levers)

## Fail Signals

No Gaps section despite asset having no mechanism for key dimensions. Gap dimensions excluded from Priority Order. Lever Map shows all dimensions as "Present" when clearly nothing controls specificity or urgency.
