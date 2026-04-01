# autocontext Deep Dive — greyhaven-ai/autocontext

*Researched 2026-03-31 from local clone at c:\code\autocontext*

---

## Overview

autocontext is a Python + TypeScript system for running iterative agent improvement loops, persisting what worked, and distilling stable behavior into cheaper runtimes. It is explicitly "autoresearch-style" but generalized: instead of a single training script, it operates on scenarios, tasks, and missions with a multi-agent internal loop (competitor → analyst → coach → architect → curator).

The relevant sub-system for this research is the **GEPA-inspired ASI/Pareto optimizer** (AC-266) and the **component sensitivity profiling and credit assignment** (AC-199).

---

## The Pareto Frontier — Axes

**Source:** `autocontext/src/autocontext/harness/optimizer/pareto.py` and `autocontext/src/autocontext/execution/improvement_loop.py`

The Pareto frontier is **not** quality vs. a fixed second axis like cost. It is **dynamically multi-objective**:

- Initialized with one objective: `OptimizationObjective("task_score", "maximize")`
- As the judge returns `dimension_scores` (a `dict[str, float]` from `AgentTaskResult`), each new dimension name is added as an additional objective (also `"maximize"`)
- This means the axes are **task_score × whatever dimensions the judge evaluates**

From `improvement_loop.py:155-331`:
```python
_pareto_objectives = [OptimizationObjective("task_score", "maximize")]
_pareto_frontier = ParetoFrontier(_pareto_objectives)
...
# Per round, after evaluation:
for dim_name, dim_score in result.dimension_scores.items():
    if not any(o.name == dim_name for o in _pareto_objectives):
        _pareto_objectives.append(OptimizationObjective(dim_name, "maximize"))
        for existing in _pareto_frontier.candidates:
            # backfill missing dim with 0.0
_pareto_frontier.add(Candidate(...))
```

The judge controls what axes exist. Typical judge dimensions could be `correctness`, `conciseness`, `safety`, etc. — whatever the evaluator emits.

---

## Pareto Frontier Data Structure

**Source:** `autocontext/src/autocontext/harness/optimizer/pareto.py`

```python
@dataclass(slots=True)
class Candidate:
    candidate_id: str
    artifact: str              # the actual text/prompt/strategy being optimized
    scores: dict[str, float]   # objective_name → score
    asi: list[ActionableSideInfo]  # per-example failure/near-miss diagnoses
    metadata: dict[str, Any]

class ParetoFrontier:
    _objectives: list[OptimizationObjective]
    _candidates: list[Candidate]

    def add(self, candidate: Candidate) -> bool:
        # Drop if dominated by any existing candidate
        for existing in self._candidates:
            if existing.dominates(candidate, self._objectives):
                return False
        # Remove any existing dominated by the new one
        self._candidates = [c for c in self._candidates
                            if not candidate.dominates(c, self._objectives)]
        self._candidates.append(candidate)
        return True
```

**Dominance check** (`Candidate.dominates`): A dominates B iff A is at least as good on every objective AND strictly better on at least one. Standard Pareto dominance.

**Merging**: `merge_candidates(a, b)` concatenates artifacts and averages scores — produces a `merged-{hash}` candidate for combining complementary improvements.

The `ImprovementResult` datafield `pareto_frontier: list[dict[str, Any]]` is the serialized snapshot carried in the run output.

---

## Component Sensitivity Profiling

**Source:** `autocontext/src/autocontext/analytics/credit_assignment.py`

**What counts as a component:**
The system tracks 4 named components — the parts of the persistent agent state that change between generations:

| Component | Type | Change measurement |
|-----------|------|--------------------|
| `playbook` | text string | Character-level edit ratio: `1 - common_chars / max_len` |
| `hints` | text string | Same char-level edit ratio |
| `analysis` | text string | Same char-level edit ratio |
| `tools` | list of tool descriptors | Set symmetric difference: `len(added ∪ removed) / total` |

All magnitudes are normalized to `[0.0, 1.0]`.

**How it works (`compute_change_vector`):**
```python
def compute_change_vector(
    generation: int,
    score_delta: float,
    previous_state: dict[str, Any],
    current_state: dict[str, Any],
) -> GenerationChangeVector:
    # Compares previous vs current for each of: playbook, tools, hints, analysis
    # Returns GenerationChangeVector: {generation, score_delta, changes: [ComponentChange]}
```

**Credit attribution (`attribute_credit`):**
```python
def attribute_credit(vector: GenerationChangeVector) -> AttributionResult:
    # credit[component] = score_delta * (component_magnitude / total_magnitude)
    # Proportional attribution: components that changed more get more credit
    # Only applied when score_delta > 0
```

**Feeding back to agents** — `format_attribution_for_agent(result, role)` formats attribution as prompt context per role:
- `analyst`: prioritizes `analysis`, `playbook`, `hints`
- `coach`: prioritizes `playbook`, `hints`, `analysis`
- `architect`: prioritizes `tools`
- `competitor`: prioritizes `playbook`, `hints`

This closes the loop: the next generation's agents see which of their previous changes actually moved the score.

---

## Evaluator Interface

**Source:** `autocontext/src/autocontext/execution/improvement_loop.py` — `AgentTaskInterface` protocol

The user (or scenario) provides a task object implementing:
```python
def evaluate_output(
    self,
    output: str,
    state: dict,
    reference_context: str | None = None,
    required_concepts: list[str] | None = None,
    calibration_examples: list[dict] | None = None,
    pinned_dimensions: list[str] | None = None,
) -> AgentTaskResult:
    ...

def revise_output(
    self,
    output: str,
    feedback: str,
    state: dict,
) -> str:
    ...
```

`AgentTaskResult` shape:
```python
@dataclass
class AgentTaskResult:
    score: float                         # primary 0.0–1.0 score
    reasoning: str                       # judge explanation
    dimension_scores: dict[str, float]   # named sub-scores (become Pareto axes)
    internal_retries: int
```

The **judge** is an LLM call inside `evaluate_output`. The user controls what it evaluates and what dimensions it emits — the framework just consumes the numbers.

The system also has a `revision_feedback_callback` hook in `state` for injecting objective verification context alongside judge feedback.

---

## How It Differs from Hill-Climbing

Simple hill-climbing: keep if score improves, discard if not, repeat.

autocontext's loop adds several layers:

| Mechanism | What it does |
|-----------|-------------|
| **Pareto frontier** | Tracks all non-dominated candidates across multiple dimensions — doesn't collapse multi-objective tradeoffs into a single number |
| **Credit assignment** | Tells agents which of their specific changes caused score improvements — enables targeted mutations vs. blind proposals |
| **Actionable Side Info (ASI)** | Per-example failure/near-miss diagnoses attached to each candidate — the `competitor` can fix specific failures, not just optimize the aggregate score |
| **Backpressure gate** | `BackpressureGate` / `TrendAwareGate` controls when to advance based on delta thresholds and trend — prevents committing marginal or noisy improvements |
| **Novelty exploration** | Separate exploration pass to escape local optima |
| **Multi-basin playbook branching** | Multiple playbook branches maintained — the system can explore divergent strategies in parallel |
| **Elo/Glicko scoring** | Tournament-style ranking across candidates, not just pairwise comparison to best |
| **Plateau detection** | Consecutive low-delta generations trigger strategy shifts |

The `GenerationRunner` (the main outer loop) also persists structured knowledge artifacts across runs: playbooks, hints, tools, reports — so improvements accumulate across sessions, not just within one overnight run.

---

## System Architecture Summary

```
autoctx solve --description "..." --gens N
    └─ GenerationRunner.run()
        └─ Per generation:
            ├─ competitor: propose strategy
            ├─ analyst: explain what happened
            ├─ coach: update playbook/hints
            ├─ architect: propose tool changes
            └─ curator: gate what persists
        ├─ ImprovementLoop (per-round inner loop on task output)
        │   ├─ evaluate_output() → score + dimension_scores
        │   ├─ ParetoFrontier.add(Candidate)
        │   └─ revise_output() with ASI feedback
        ├─ compute_change_vector() → ComponentChange per component
        ├─ attribute_credit() → credit per component
        └─ format_attribution_for_agent() → injected into next gen's prompts
```

The Pareto frontier and credit assignment are **inner-loop analytics** wired into `ImprovementLoop`. The outer `GenerationRunner` has its own gate and trajectory tracking operating at the generation level.
