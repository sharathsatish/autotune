# Prompt & Skill Evals — Research Note

*Written 2026-03-31*

---

## The Problem

Evals for prompts are fundamentally different from evals for code. Code has deterministic correctness. Prompt quality is often subjective, context-dependent, and only partially observable from a single output.

---

## The Established Landscape

| Approach | Mechanism | Best for | Tools |
|---|---|---|---|
| **Golden dataset** | Fixed input/output pairs; score new prompt against same inputs | Tasks with correct answers (math, extraction, code) | OpenAI Evals, HELM |
| **LLM-as-judge** | Stronger model scores outputs against a rubric | Subjective quality (tone, clarity, structure) | MT-Bench, Braintrust, LangSmith |
| **Binary assertions** | Per-output pass/fail checklist | Anything precise enough to define as a criterion | PromptFoo, custom scripts |
| **Human eval** | Human rates outputs directly | Ground truth calibration | Scale AI, internal review |

**PromptFoo** is the most mature open-source option: runs a prompt against test cases with configurable assertions (`contains`, `matches`, `llm-rubric`, `python`). Supports multi-turn, model comparison, regression tracking.

---

## The Fundamental Tension

All approaches require you to define "good" upfront — which is exactly the hard part. A golden dataset requires ground truth outputs. LLM-as-judge requires a rubric. Binary assertions require precise criteria.

This is the core problem autotune is designed to solve: **the calibration stages (1–4) are the eval setup process**.

---

## Two Distinct Eval Problems in This Repo

### Problem A: Evaluating prompts that autotune works on
Autotune already solves this. The calibration round produces the eval dataset (confirmed levers + scored examples). The evaluator prompt applies it.

### Problem B: Evaluating autotune's own prompts (meta-eval)
Does `lever-analysis.prompt.md` correctly identify levers? Does `calibration-generator.prompt.md` produce useful examples? Does the evaluator discriminate well?

This is harder because outputs are free-form multi-turn conversations, not structured data.

---

## Recommended Approach: Stage-Level Golden Traces

**Concept**: Capture a known-good run through each stage, define structural assertions on the output, use as regression tests going forward.

Not exact string match — structural:
- "Did it identify ≥3 levers?"
- "Did the calibration set include a negative control?"
- "Are hypotheses falsifiable (contain 'when X' and 'expect Y')?"
- "Did the evaluator produce per-lever verdicts?"

**Pattern**: Fix the evaluator (structural assertions), vary only the artifact (the sub-prompt being tested). This is exactly the autoresearch pattern applied to autotune itself.

### What a golden trace looks like

```
Input:  asset-intake.prompt.md + a known prompt file (e.g. evaluator.prompt.md itself)
Stage 1 output assertions:
  - asset_type == "Prompt"
  - ≥2 explicit parameters identified
  - ≥1 implicit parameter identified

Input: lever-analysis.prompt.md + Stage 1 output + 2 seed examples
Stage 3 output assertions:
  - 3–5 dimensions identified
  - each dimension has ≥1 lever mapped
  - each lever has a stated hypothesis
  - user validation step present

Input: calibration-generator.prompt.md + confirmed levers
Stage 4 output assertions:
  - 3–5 synthetic examples generated
  - includes ≥1 negative control (low predicted score)
  - includes ≥1 adversarial negative
  - predicted scores span the range [1, 5]
```

---

## Implementation Path

### Phase 1 (lightweight, no new tooling)
Define golden traces manually. Run each stage on a fixed test asset. Assert structural properties on output by inspection.

Use `prompts/evaluator.prompt.md` itself as the test asset — it's small, well-understood, and dogfoods the system.

### Phase 2 (automated)
Write a PromptFoo config or equivalent that:
- Runs each stage prompt against the test asset
- Asserts structural properties on output using `llm-rubric` assertions
- Produces a pass/fail report

This becomes the regression suite before any prompt change is merged.

### Phase 3 (integrated into autotune)
Add a `/autotune-eval` mode that runs the golden trace suite and reports which stages pass. The system tests itself.

---

## Key Lesson

**The calibration system autotune builds for user assets is the same system we need to build for autotune's own prompts.** The meta-eval problem is not qualitatively different from the object-level eval problem — it just requires us to dogfood the tool.

The right sequence:
1. Run autotune against `prompts/evaluator.prompt.md` (dogfood Stage 1–4)
2. The calibration output becomes the golden trace for that prompt
3. Repeat for each sub-prompt
4. Automate the assertions in Phase 2

---

## References

- PromptFoo: [github.com/promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)
- MT-Bench / LLM-as-judge: Zheng et al. 2023 — "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena"
- OpenAI Evals: [github.com/openai/evals](https://github.com/openai/evals)
- HELM: [crfm.stanford.edu/helm](https://crfm.stanford.edu/helm)
