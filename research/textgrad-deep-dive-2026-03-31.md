# textgrad Deep Dive — zou-group/textgrad

*Researched 2026-03-31 from local clone at c:\code\textgrad*
*Published in Nature (2025): "Optimizing generative AI by backpropagating language model feedback"*

---

## Overview

TextGrad implements "automatic differentiation via text" — a PyTorch-style autograd engine where gradients are natural language feedback from LLMs rather than numeric derivatives. The core insight: LLM feedback on a text output acts as a "gradient" pointing toward improvement, and this feedback can be propagated backwards through a computation graph of LLM calls.

---

## What "Gradient" Means for Text

**Numeric gradient**: the derivative of a scalar loss with respect to a parameter — a direction to move the parameter to decrease loss.

**TextGrad gradient**: a `Variable` containing natural language feedback from a backward LLM, e.g.:
> "Your step-by-step reasoning is clear but contains a critical flaw: drying time is not proportional to the number of shirts."

This feedback is attached to a `Variable` via `variable.gradients: Set[Variable]`. A variable can accumulate multiple gradients from multiple downstream evaluation paths (e.g., multiple test examples).

**How gradients are computed** — in `LLMCall.backward()` (autograd/llm_ops.py), the backward engine receives:
- The original prompt/input
- The LLM's response
- The loss feedback (gradient from downstream)
- The role descriptions of all variables involved

It returns natural language suggesting how the input variable (e.g., the system prompt) should change. This is the "gradient" for that variable.

The backward pass follows the standard reverse-mode autograd pattern: `variable.backward()` builds the topological order of the computation graph and calls each node's `grad_fn` in reverse, propagating feedback from output to inputs.

---

## Loss Functions

`TextLoss` is a natural-language-specified loss. The user provides an evaluation instruction string; TextGrad calls the backward LLM with the variable's value and that instruction and returns the feedback as a gradient.

```python
loss_fn = tg.TextLoss(
    "Evaluate the answer. Be smart, logical, and critical. Provide concise feedback."
)
loss = loss_fn(answer)  # loss is a Variable containing the LLM's critique
loss.backward()
```

**Structured loss** (for tasks with ground truth): the `eval_fn` pattern, where a function takes `prediction` and `ground_truth_answer` variables and returns a score variable. The score becomes the loss:
```python
loss = eval_fn(inputs=dict(prediction=prediction, ground_truth_answer=answer))
loss.backward()
```

The "loss" is always a `Variable` — its `.value` is the LLM's textual feedback, and calling `.backward()` on it propagates that feedback up the graph.

---

## Variable / Computation Graph Structure

**Source:** `textgrad/variable.py`

```python
class Variable:
    value: str | bytes             # the text content (str for optimizable)
    requires_grad: bool            # if True, gradients accumulate here
    predecessors: Set[Variable]    # inputs that produced this variable
    gradients: Set[Variable]       # accumulated feedback from downstream
    gradients_context: Dict[Variable, str]  # context for each gradient
    grad_fn: callable | None       # backward function for this node
    role_description: str          # natural language description of this variable's role
    _reduce_meta: list             # metadata for gradient reduction (averaging across examples)
```

**Graph structure**: directed acyclic graph where edges go from inputs to outputs. Backward pass traverses in reverse topological order.

**Gradient accumulation**: when a variable is used in multiple downstream operations (e.g., same system prompt evaluated on N test examples), it accumulates N gradient Variables. `_check_and_reduce_gradients()` handles reduction — e.g., averaging feedback across examples using a reduction LLM call.

**LLMCall forward** (`autograd/llm_ops.py`):
```python
def forward(self, input_variable: Variable) -> Variable:
    response_text = self.engine(input_variable.value, system_prompt=...)
    response = Variable(
        value=response_text,
        predecessors=[self.system_prompt, input_variable],  # tracks graph edges
        role_description="response from the language model"
    )
    response.set_grad_fn(BackwardContext(backward_fn=self.backward, ...))
    return response
```

---

## Optimizer: TextualGradientDescent (TGD)

**Source:** `textgrad/optimizer/optimizer.py`

```python
class TextualGradientDescent(Optimizer):
    def __init__(
        self,
        parameters: List[Variable],       # variables to optimize (require_grad=True)
        engine: EngineLM,                 # LLM that performs the update step
        constraints: List[str] = None,    # natural language constraints on the update
        in_context_examples: List[str] = None,
        gradient_memory: int = 0,         # number of past gradients to keep
        new_variable_tags = ["<IMPROVED_VARIABLE>", "</IMPROVED_VARIABLE>"],
    )
```

**`step()` call**: for each parameter, constructs a prompt containing:
1. The current variable value
2. Its role description
3. The aggregated gradient text (feedback from the loss)
4. Any constraints
5. Any in-context examples of good improvements

The optimizer LLM generates a new variable value wrapped in `<IMPROVED_VARIABLE>...</IMPROVED_VARIABLE>` tags, which is extracted and set as the new `.value`. The `role_description` guides the optimizer on *what kind of thing* it is improving.

`TGD` is the alias (`tg.TGD = TextualGradientDescent`).

---

## Python API: Optimizing a Prompt

Full prompt optimization loop:
```python
import textgrad as tg
from textgrad.tasks import load_task

# Two LLMs: one runs the task, one provides gradients
llm_engine = tg.get_engine("gpt-3.5-turbo")
tg.set_backward_engine("gpt-4o")

_, val_set, _, eval_fn = load_task("BBH_object_counting", llm_engine)

# The parameter to optimize
system_prompt = tg.Variable(
    "You are a concise LLM. Think step by step.",
    requires_grad=True,
    role_description="system prompt to guide the LLM's reasoning"
)

model = tg.BlackboxLLM(llm_engine, system_prompt=system_prompt)
optimizer = tg.TGD(parameters=list(model.parameters()))

# Optimization loop over validation examples
for question_str, answer_str in val_set:
    question = tg.Variable(question_str, role_description="question", requires_grad=False)
    answer = tg.Variable(answer_str, role_description="ground truth", requires_grad=False)

    optimizer.zero_grad()
    prediction = model(question)
    loss = eval_fn(inputs=dict(prediction=prediction, ground_truth_answer=answer))
    loss.backward()      # LLM feedback propagates back to system_prompt
    optimizer.step()     # system_prompt.value is updated by the optimizer LLM

print(system_prompt.value)  # improved system prompt
```

---

## Artifact Types — What Works Best

Per the paper and examples:
- **System prompts / instructions** — the primary use case; highly responsive to textual gradient feedback
- **Few-shot examples / in-context examples** — `MultimodalLLMCall` and reduction operations handle this
- **Code** — `loss_fn` can be test-time loss (does the code pass tests?); feedback points to specific bugs
- **Mathematical reasoning traces** — intermediate solution steps are Variables; feedback targets specific errors
- **Molecules / scientific artifacts** — the paper covers molecule optimization with domain-specific evaluators

Least suited: numeric hyperparameters (nothing to "write" to), or tasks where the evaluator can't generate coherent textual feedback.

---

## Comparison to DSPy MIPRO/GEPA for Pipeline Optimization

| Dimension | TextGrad | DSPy MIPRO / GEPA |
|-----------|----------|-------------------|
| **Gradient computation** | LLM generates natural language feedback on *this* variable's contribution | Bootstrap demonstrations + meta-optimizer proposes instruction rewrites |
| **Optimization signal** | Backward pass through computation graph (like autograd) | Surrogate model over instruction/demonstration space |
| **Graph structure** | Explicit DAG of Variable nodes; edges are predecessors | Program trace; modules are composable but graph is implicit |
| **Multi-step pipelines** | Each LLM call is a node; backward pass propagates through the whole chain | Optimizes each module's prompt/demonstrations; modules are more decoupled |
| **Loss definition** | Any `Variable`-producing function (`TextLoss`, `eval_fn`) | Task metric function over a dataset |
| **Update mechanism** | Optimizer LLM rewrites the variable given gradient text | Instruction proposal LLM + Bayesian optimization of hyperparams |
| **Gradient memory** | `gradient_memory` param retains N past gradients | Bootstrap keeps successful traces |
| **Constraints** | Natural language constraints in optimizer | Signature types; explicit module interfaces |

TextGrad's key differentiator: **chain-rule through multi-step LLM pipelines**. If a prompt early in a pipeline affects a later step's output quality, TextGrad can propagate feedback all the way back. DSPy optimizes modules more independently. TextGrad is more principled for end-to-end pipeline optimization; DSPy is more practical for modular program construction.

---

## Key Design Details

- **Two engines, two roles**: the *forward* engine (cheaper, smaller) runs the task; the *backward* engine (stronger, e.g. GPT-4o) computes gradients. This is the TextGrad equivalent of using a different optimizer LLM.
- **`role_description` matters a lot**: the README explicitly notes it "has a huge impact on optimization performance." It guides both gradient computation and the update step.
- **Gradient reduction**: when N examples each produce a gradient on the same parameter, `_reduce_meta` + the reduction LLM call aggregates them into one coherent feedback signal (vs. applying N separate gradient updates).
- **litellm backend**: new experimental engine supports any litellm-compatible model (Bedrock, Together, Gemini, Anthropic, OpenAI-compatible).
- **Published in Nature (2025)**: legitimized academically; cited approach.
