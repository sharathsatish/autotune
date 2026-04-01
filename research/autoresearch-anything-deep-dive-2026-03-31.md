# autoresearch-anything Deep Dive — zkarimi22/autoresearch-anything

*Researched 2026-03-31 from local clone at c:\code\autoresearch-anything*

---

## Overview

A Node.js CLI scaffolding tool that generalizes Karpathy's autoresearch pattern to any measurable artifact. Instead of hardcoding the GPT training loop, it interviews the user about their project and generates a `setup.md` — a customized agent instruction file that tells Claude Code (or any AI coding agent) how to run an autonomous improvement loop for that project.

**It is not an agent itself.** It is a setup wizard that produces the `program.md` equivalent for your domain.

---

## File Inventory

| File | Role |
|------|------|
| `init.js` | The entire tool — interactive CLI wizard |
| `package.json` | npm package definition |
| `README.md` | Documentation |

The tool is ~340 lines of JavaScript, no dependencies beyond Node.js built-ins.

---

## CLI Interface

```bash
npx autoresearch-anything
```

Or via direct invocation:
```bash
node /path/to/autoresearch-anything/init.js
```

**No flags or arguments.** It is entirely interactive (stdin/stdout Q&A). It also supports piped non-TTY input (for scripting/testing): detects `process.stdin.isTTY` and reads lines from stdin buffer if not a TTY.

### Questions asked (in order):

| Question | Default | Variable |
|----------|---------|----------|
| Project description | (required) | `projectDesc` |
| Files agent should edit (comma-separated) | (required) | `fileList` |
| Metric name | `score` | `metricName` |
| Metric direction (up/down) | `up` | `higherIsBetter` |
| Eval command | `node eval.js` | `evalCommand` |
| Score line pattern in stdout | `score: 85.3` | `scorePattern` |
| Track secondary constraint? (y/N) | `n` | `hasSecondary` |
| → Secondary metric name | `cost` | `secondaryName` |
| → Secondary metric stdout pattern | `cost: 1.23` | `secondaryGrep` |
| Max time per experiment (minutes) | `10` | `timeout` |
| Prerequisites before starting | `none` | `prereqs` |
| Context files for agent to read | `README.md` | `readFileList` |
| Files agent must NOT modify | `eval.js` | `noTouchList` |
| Additional rules | `none` | `extraRules` |
| Generate starter eval.js? (Y/n) | `y` | `generateEval` |

---

## Outputs

1. **`setup.md`** — the main output; a Markdown agent instruction file written to `process.cwd()` (your project directory)
2. **`eval.js`** (optional) — a starter evaluation script template with correct stdout contract

If `setup.md` already exists, it prompts to overwrite; if declined, writes to `setup.generated.md`.

---

## Evaluator Contract

The evaluator is whatever script the user specifies. The contract is minimal:

**The eval script must print a line matching:**
```
<metricName>: <number>
```
e.g. `pass_rate: 85.3`

The agent extracts it with:
```bash
grep "^<metricName>:" run.log
```

Optional secondary metric follows the same pattern:
```
<secondaryName>: <number>
```

The generated `eval.js` template enforces this contract:
```javascript
const score = 0; // replace with your actual measurement
console.log("---");
console.log(`score: ${score}`);
```

There is **no function/module interface** — the evaluator is a process that prints to stdout. Language-agnostic.

---

## Mutation Mechanism

The tool itself does **not** implement mutations. It generates instructions that tell the AI agent how to mutate. The mutation strategy is entirely delegated to the AI coding agent (Claude Code etc.).

The generated `setup.md` tells the agent:
- Which files are mutable (from `fileList`)
- Which files are off-limits (from `noTouchList`)
- The simplicity criterion: prefer simpler code, deletions over additions for equal gains

The agent decides what to change based on its own reasoning about the codebase and metric feedback.

---

## Generated `setup.md` Structure

The generated file mirrors `program.md` from Karpathy's original but is parameterized:

1. **Setup section**: create branch `autoloop/<tag>`, read context files, optionally verify prereqs, establish baseline
2. **Rules section**: CAN edit `{fileList}`, CANNOT edit `{noTouchList}`, no new packages; optional secondary constraint rule
3. **Eval Command section**: the exact command + stdout pattern + grep command
4. **Results Format section**: TSV schema (columns vary based on secondary metric presence)
5. **The Experiment Loop**: verbatim loop with timeout set to `{timeoutSeconds}` (= `timeout * 60`)

Key differences from Karpathy's `program.md`:
- Branch prefix is `autoloop/` not `autoresearch/`
- Eval run uses `timeout {timeoutSeconds} {evalCommand}` (wraps with system timeout)
- Rollback on failure uses `git reset --hard HEAD~1` (explicit `HEAD~1` vs Karpathy's "reset back to start")
- Secondary metric column is conditionally included in TSV
- Step numbering in setup adjusts dynamically based on whether prereqs exist

---

## Notable Differences from Karpathy's Original

| Dimension | karpathy/autoresearch | autoresearch-anything |
|-----------|----------------------|----------------------|
| Domain | GPT training (fixed) | Any measurable artifact |
| Agent instruction | Hand-authored `program.md` | Machine-generated `setup.md` |
| Eval script | `prepare.py:evaluate_bpb` (fixed Python) | User-supplied, any language |
| Metric | `val_bpb` (single float, lower=better) | User-named, direction configurable |
| Secondary metric | VRAM (soft constraint, hardcoded) | Optional, user-named |
| Timeout command | None (agent judgment) | `timeout {N}s` wrapping eval command |
| Reset command | `git reset` (no explicit `HEAD~1`) | `git reset --hard HEAD~1` |
| Branch naming | `autoresearch/<tag>` | `autoloop/<tag>` |
| Package manager | `uv` (Python) | User-specified |
| Tool itself | A research loop | A setup wizard |

The core loop pattern is identical: propose → commit → eval → keep/reset. The innovation is making the scaffolding (the `program.md`) auto-generated from user inputs rather than domain-specific.
