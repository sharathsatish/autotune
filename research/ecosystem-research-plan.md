# Ecosystem Research Plan — Deep Dives

For each repo below, fetch actual source code (not just README) and write a
`research/<repo-name>-deep-dive-2026-03-31.md` answering the questions listed.
After all five notes are written, produce a cross-cutting synthesis.

---

## 1. karpathy/autoresearch

Files to fetch:
- `https://raw.githubusercontent.com/karpathy/autoresearch/main/README.md`
- `https://raw.githubusercontent.com/karpathy/autoresearch/main/program.md`
- `https://raw.githubusercontent.com/karpathy/autoresearch/main/prepare.py`
- `https://raw.githubusercontent.com/karpathy/autoresearch/main/train.py`
- Tree: `https://api.github.com/repos/karpathy/autoresearch/git/trees/main?recursive=1`

Questions to answer:
- Exact loop mechanism: how does propose → evaluate → commit/rollback work?
- What does `prepare.py` actually measure? What is the score type (float? dict?)?
- How is `program.md` structured — what instructions does it give the agent?
- Git workflow: how are mutations committed and how are discards reset?
- Any config or parameters the user controls

Output file: `research/autoresearch-deep-dive-2026-03-31.md`

---

## 2. zkarimi22/autoresearch-anything

Files to fetch:
- `https://raw.githubusercontent.com/zkarimi22/autoresearch-anything/main/README.md`
- Tree + key source files (index.js / src/ based on tree)

Questions to answer:
- How does it generalize beyond `train.py` to arbitrary artifacts?
- CLI interface: what arguments does `npx autoresearch-anything` accept?
- Evaluator contract: what does the user provide? What's the file/function shape?
- Mutation mechanism: how does it propose changes?
- Notable differences from Karpathy's original

Output file: `research/autoresearch-anything-deep-dive-2026-03-31.md`

---

## 3. WecoAI/awesome-autoresearch

Files to fetch:
- `https://raw.githubusercontent.com/WecoAI/awesome-autoresearch/main/README.md`

Questions to answer:
- Full list of repos/tools with one-line descriptions
- Categorization schema: what buckets does the ecosystem split into?
- Papers listed and their key claims
- Any tools not already in our existing research notes

Output file: `research/awesome-autoresearch-deep-dive-2026-03-31.md`

---

## 4. greyhaven-ai/autocontext

Files to fetch:
- `https://raw.githubusercontent.com/greyhaven-ai/autocontext/main/README.md`
- Tree + key Python source files

Questions to answer:
- What are the two axes of the Pareto front? (quality vs. what?)
- How is "component sensitivity profiling" implemented — what counts as a component?
- Data structure of the Pareto frontier (how are candidates stored and compared?)
- How does it decompose a prompt/skill into components for sensitivity analysis?
- Evaluator interface: what does the user provide?
- How it differs from simple hill-climbing

Output file: `research/autocontext-deep-dive-2026-03-31.md`

---

## 5. zou-group/textgrad

Files to fetch:
- `https://raw.githubusercontent.com/zou-group/textgrad/main/README.md`
- Tree + key source files in `textgrad/` module

Questions to answer:
- What does "gradient" mean for text — how is it computed?
- How do you define a loss function for text optimization?
- What is the variable/computation graph structure?
- How does it compare to DSPy GEPA for pipeline optimization?
- What artifact types does it work best with?
- Python API: what does a user write to optimize a prompt?

Output file: `research/textgrad-deep-dive-2026-03-31.md`

---

## 6. Cross-cutting synthesis

After all five notes are written, create `research/ecosystem-synthesis-2026-03-31.md`
mapping each repo's patterns to autotune's design:

| Pattern | Source | Autotune implication |
|---------|--------|----------------------|
| Ratchet loop (commit/reset) | autoresearch | Stage 5 mutation persistence |
| Evaluator contract | autoresearch-anything | `evaluator.prompt.md` interface |
| Pareto frontier | autocontext | multi-lever optimization |
| Component sensitivity | autocontext | lever prioritization in Stage 3 |
| Text gradients | textgrad | mutation direction for Stage 5 |

Surface 3–5 concrete design changes for autotune from the synthesis.
