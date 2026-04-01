# Ecosystem Synthesis — Cross-Cutting Patterns

*Written 2026-03-31. Synthesizes all 5 deep-dives against autotune's current design.*

---

## Cross-Cutting Pattern Map

| Pattern | Source | Autotune Implication |
|---------|--------|----------------------|
| **Ratchet loop** (commit → eval → keep or reset) | karpathy/autoresearch | Stage 5 needs an autonomous mode. After calibration, offer N iterations unattended. Human reviews the log, not each mutation. |
| **NEVER STOP** (agent runs indefinitely until interrupted) | karpathy/autoresearch | Autonomous Stage 5 should loop until a plateau or a user-set iteration cap — not wait for approval after each cycle. |
| **Evaluator contract** (eval script prints `<metric>: <float>` to stdout) | zkarimi22/autoresearch-anything | `evaluator.prompt.md` should support an optional `autotune-eval.sh` / `autotune-eval.js` sidecar. If present, its stdout score overrides the LLM judge for objective dimensions. |
| **Single editable file, fixed evaluator** | karpathy/autoresearch | Autotune's "one lever per mutation" principle already mirrors this. The evaluator must be immutable during a Stage 5 run — no revising criteria mid-loop. |
| **results.tsv** (tab-separated, untracked by git) | karpathy/autoresearch | Add `results.tsv` output to Stage 5. Schema: `commit | score | status | description`. Untracked so resets don't erase the log. |
| **Timeout per experiment** | zkarimi22/autoresearch-anything | Autonomous Stage 5 needs a per-iteration timeout. Default 5 min. Kill and treat as crash if exceeded. |
| **Binary criteria + meta-evaluation** | greyhaven-ai/autocontext (credit_assignment.py) | Replace holistic 1–5 evaluator scoring with binary pass/fail per confirmed lever. Add meta-eval: did this criterion actually discriminate? Flag non-discriminating criteria. |
| **Component sensitivity + credit assignment** | greyhaven-ai/autocontext | After each Stage 5 iteration, record which levers changed and by how much. Attribute score delta proportionally. Feed this back to Stage 3 lever prioritization on the next session. |
| **Pareto frontier** (non-dominated candidates across multiple objectives) | greyhaven-ai/autocontext | Stage 5 should track the Pareto frontier across confirmed levers — not just the global best score. Surfaces tradeoff candidates for human review. |
| **Actionable Side Info (ASI)** (per-example failure/near-miss diagnosis) | zou-group/textgrad | Evaluator should emit per-example failure notes, not just a composite score. Each scored example should carry: "what specifically failed on this lever?" This guides the mutation engine. |
| **Text gradients** (LLM feedback propagated backward through the computation graph) | zou-group/textgrad | Mutation engine can use evaluator failure notes as directed gradients — propose mutations that specifically address the ASI rather than proposing blind variations. |
| **Role description shapes gradient quality** | zou-group/textgrad | `role_description` on each variable matters enormously. Autotune already captures this via Stage 1 (asset type + intent). Inject the asset's role context into every evaluator prompt. |
| **Reward hacking** (agent finds metric shortcuts that don't reflect real quality) | WecoAI/awesome-autoresearch | Stage 4 calibration should include at least one **adversarial negative** — an output that looks superficially good but fails on a key criterion. If the evaluator doesn't catch it, the calibration isn't tight enough. |
| **Knowledge flywheel** (calibration data compounds across sessions) | greyhaven-ai/autocontext | `.autotune-session.md` should persist confirmed levers, calibration examples, and score trajectory. Next session: offer resume vs. start fresh. |
| **Plateau breaker** (escalate to stronger model or rewrite after N failed mutations) | karpathy/autoresearch (implicit: "think harder, try more radical changes") | After 3 consecutive mutations with <0.2 score delta, present three options: full rewrite (Opus), deferred lever, or declare done. |
| **Reward hacking via test-time overfitting** | WecoAI/awesome-autoresearch (tennis XGBoost) | After N mutations, run a holdout check: score the mutated asset on 2 examples the evaluator has *not* seen. If holdout score < in-sample score by >0.5 points, flag possible reward hacking. |

---

## Five Concrete Design Changes for Autotune

### Design Change 1: Autonomous Ratchet Loop for Stage 5

**Current**: Stage 5 requires human approval before every mutation is applied.

**Change**: After calibration succeeds, offer two modes:
- **Interactive** (current behavior): human reviews and approves each proposed mutation
- **Autonomous**: agent runs up to N iterations unattended — propose → commit → evaluate → keep or `git reset` → log → repeat

Autonomous mode produces `results.tsv` (`commit | score | status | description`, untracked by git) and pauses for human batch review after N iterations or a plateau.

**Rationale**: Every successful autoresearch deployment relies on autonomy post-calibration. The calibration stages (1–4) are already the hard part. Stage 5 should harvest that investment by running while the human sleeps.

**Safeguards**: iteration cap (default 10), per-eval timeout, hard stop on 3 consecutive crashes, human must have approved calibration.

---

### Design Change 2: Binary Criteria Evaluator with Meta-Evaluation

**Current**: `evaluator.prompt.md` computes a weighted composite score from lever scores (binary per lever, but overall framing is 1–5 holistic).

**Change**: Make the binary-per-lever structure the **primary output**. Replace the holistic 1–5 aggregate with `sum(binary_weights) / total_weight` computed mechanically from confirmed lever pass/fail results.

Add a **meta-evaluation pass** at the end of each scored example: "Did this criterion fire differently on the mutation vs. the baseline?" If a criterion fired the same way on both, mark it as **non-discriminating** and flag for lever model revision.

Add **Actionable Side Info (ASI)** per failing criterion: a one-sentence description of exactly what failed and where in the output. This feeds directly into the mutation engine's next proposal.

**Rationale**: Binary criteria are more reliable than holistic scores (from skill-creator-learnings). Non-discriminating criteria are the root cause of reward hacking — if the evaluator can't tell good from bad, the loop will find shortcuts.

---

### Design Change 3: Deterministic Eval Script Hook

**Current**: Evaluation is 100% LLM-as-judge.

**Change**: If a file named `autotune-eval.sh` (or `.js`, `.py`) exists in the asset's directory, autotune runs it after each mutation and uses its stdout score for **objective dimensions** (correctness, format compliance, test pass rate). The LLM judge continues to handle **subjective dimensions** (tone, style, clarity).

Protocol: script prints `score: <float>` to stdout (same contract as autoresearch-anything). Scores are blended: `final = 0.6 * script_score + 0.4 * llm_score` (weights configurable).

**Rationale**: Deterministic evals are immune to reward hacking on objective criteria. Karpathy's `prepare.py:evaluate_bpb` is never touched — it's the ground truth. Autotune should offer the same anchor for domains where one exists.

---

### Design Change 4: Session Flywheel (Compounding Calibration)

**Current**: Each autotune session starts cold — no memory of previous calibration.

**Change**: At the end of every session, autotune writes `.autotune-session.md` next to the asset file:
```yaml
asset: path/to/asset.md
last_run: 2026-03-31
best_score: 4.3
score_trajectory: [2.1, 3.4, 4.0, 4.3]
confirmed_levers:
  - name: specificity
    weight: 2
    direction: higher is better
  - name: example_count
    weight: 1
    direction: 2-3 examples is optimal
calibration_examples:  # scored pairs the human validated
  - {input: "...", output: "...", score: 4, notes: "..."}
results_tsv: results.tsv
deferred_levers: [conciseness, tone_register]
```

On next run, autotune detects this file and offers: *"Resume from previous session (best score 4.3, 3 levers confirmed) or start fresh?"*

**Rationale**: autocontext's `knowledge/` system shows that compounding calibration data across sessions is where the system becomes genuinely valuable. Each session, the evaluator gets sharper. This is the flywheel that makes autotune more than a one-shot tool.

---

### Design Change 5: Adversarial Negative in Calibration

**Current**: Stage 4 calibration generates synthetic examples across the lever spectrum but has no adversarial cases.

**Change**: Calibration always includes one **adversarial negative** — an output that scores well on surface signals (length, formatting, confidence) but fails on a key criterion. If the evaluator scores it ≥3/5, the calibration is not tight enough and must be revised before Stage 5 begins.

After N Stage 5 mutations, run a **holdout check**: score the mutated asset on 2 examples not used in calibration. If holdout score < in-sample score by >0.5, flag for reward hacking review.

**Rationale**: Reward hacking is documented in the wild (tennis XGBoost). The adversarial negative is the cheapest defense: it forces the evaluator to discriminate on the dimensions that matter, not surface signals. The holdout check is the post-hoc safety net.

---

## Open Questions (Deferred)

- **Pareto frontier in Stage 5**: Track non-dominated candidates across levers? Useful for showing quality-vs-conciseness tradeoffs. Adds complexity — defer to Phase 2.
- **Component sensitivity credit assignment across sessions**: Which levers historically drove score deltas? Needs multi-session data to be meaningful. Builds naturally once flywheel is in place.
- **Collection mode** (`@prompts/` folder): Run autotune across a set of related assets. Calibration amortizes across the set. Deferred — needs collection-level session state design.
- **Text gradient mutation direction**: Use evaluator ASI directly as a "gradient" to guide the mutation engine toward specific fixes. High value but requires restructuring `mutation-engine.prompt.md` — Phase 2.
