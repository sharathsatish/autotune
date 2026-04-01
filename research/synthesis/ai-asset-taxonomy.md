---
title: "Asset Taxonomy: Agent, Skill, Prompt, Script, Instruction, Workflow, Hook, Plugin"
description: "Decision framework for when to package AI-automation logic as an Agent, Skill, Prompt, Script, Instruction, Workflow, Hook, or Plugin — grounded in external research and internal repo patterns."
author: Sharath Satish
create date: 2026-03-27
---

# Asset Taxonomy: Agent · Skill · Prompt · Script · Instruction · Workflow · Hook · Plugin

> **Purpose** — A single decision framework your team can reference whenever someone asks: *"Should this be an agent, a skill, a prompt, a script, an instruction, a workflow, a hook, or a plugin?"*

---

## 1  External Research Summary

The taxonomy below is synthesized from six authoritative sources.

### 1.1  Anthropic — "Building Effective Agents" (Dec 2024)

Anthropic draws a crisp line between **workflows** (LLMs + tools orchestrated through *predefined code paths*) and **agents** (LLMs that *dynamically direct their own processes*). They identify five workflow patterns — Prompt Chaining, Routing, Parallelization, Orchestrator-Workers, and Evaluator-Optimizer — all of which are deterministic, code-controlled compositions. True agents sit above these: they plan autonomously, use tools in a loop, and recover from errors without hard-coded branching. Anthropic also originated the **Agent Skills** open standard (agentskills.io) — portable folders of instructions, scripts, and resources that agents load on demand.

**Key principle:** *Start simple. Add agentic complexity only when it demonstrably improves outcomes.*

### 1.2  OpenAI — Agents SDK (2025)

OpenAI's SDK has three primitives:

| Primitive | Definition |
|---|---|
| **Agent** | An LLM equipped with *instructions* and *tools* |
| **Tool** | Anything the agent can call — hosted tools, function tools, MCP servers, or *other agents used as tools* |
| **Handoff** | Delegation from one agent to another — the specialist becomes the active agent |

Two orchestration styles: **Agents as tools** (manager keeps control, calls specialists for bounded subtasks) and **Handoffs** (triage routes to specialist who owns the rest of the turn). Both can be combined.

**Key principle:** *Agents are composable tools. A specialist that should not own the conversation is a tool, not a peer agent.*

### 1.3  VS Code / GitHub Copilot — Customization Hierarchy (2025-2026)

VS Code defines six customization layers with clearly stated *when-to-use* guidance:

| Layer | File | Purpose | When to use |
|---|---|---|---|
| **Instruction** | `*.instructions.md`, `copilot-instructions.md`, `AGENTS.md` | Passive rules injected into every (or pattern-matched) request | Coding standards, conventions, framework rules |
| **Prompt** | `*.prompt.md` | Lightweight, single-task slash command invoked manually | Repeatable tasks — scaffold a component, prepare a PR |
| **Skill** | `SKILL.md` + folder | Portable, multi-file capability with scripts & resources, loaded on demand | Complex multi-step workflows, domain expertise, cross-agent reuse |
| **Agent** | `*.agent.md` | Persistent persona with its own tool restrictions, model prefs, handoffs | Specialized roles — security reviewer, planner, architect |
| **Hook** | `hooks/*.json` | Shell command that fires at lifecycle points | Side-effect enforcement — run formatter after edit |
| **MCP Server** | `mcp.json` | External tool/data source exposed via Model Context Protocol | Databases, APIs, third-party services |

VS Code's own tip text is the clearest decision rule available:

> *Use **prompt files** for lightweight, single-task prompts. Use **custom agents** when you need a persistent persona with its own tool restrictions and handoffs. Use **agent skills** when you need a portable, multi-file capability with scripts and resources.*

### 1.4  Agent Skills Standard (agentskills.io, 2025)

Originated by Anthropic, now adopted by VS Code, Cursor, JetBrains, Gemini CLI, OpenAI Codex, and others. Core design principles:

- **Progressive disclosure**: metadata (~100 tokens) → instructions (< 5 000 tokens) → resources (as needed)
- **Portable**: same skill works across any skills-compatible agent
- **Versioned**: a folder in source control with `SKILL.md`, optional `scripts/`, `references/`, `assets/`
- Skills are *capabilities*, not *personas*

### 1.5  Claude Code — Extended Agent Architecture (2025-2026)

Claude Code extends the VS Code customization hierarchy with three additional primitives and significantly enriches the skill and agent models.

**Seven-layer features hierarchy:** CLAUDE.md (always-on project context) → Skills (on-demand knowledge/workflows) → MCP Servers (external services) → Subagents (isolated workers) → Agent Teams (multi-session coordination) → Hooks (deterministic automation) → Plugins (packaging/distribution layer).

| Concept | Description |
|---|---|
| **Subagent** | An isolated agent instance spawned within a parent agent's context. Gets its own context window, tool permissions, model selection, and memory scope. Only the *summary* of the subagent's work returns to the parent. Custom subagents defined via YAML frontmatter in `.claude/agents/` with fields: `tools`, `disallowedTools`, `model`, `permissionMode`, `maxTurns`, `skills`, `mcpServers`, `hooks`, `memory`, `background`, `isolation`, `effort`. |
| **Agent Team** | Experimental multi-session coordination — a team lead distributes work to independent sessions (teammates) via a shared task list and mailbox. Unlike subagents (which report only to the parent), teammates can communicate with each other. Best for: parallel research, concurrent feature development, debugging with competing hypotheses. |
| **Hook** | Deterministic shell commands wired to lifecycle events: `PreToolUse`, `PostToolUse`, `Stop`, `SubagentStart`, `SubagentStop` (and for teams: `TeammateIdle`, `TaskCreated`, `TaskCompleted`). Hooks guarantee side-effects without LLM judgment — format code after edits, validate before commit, log telemetry. |
| **Plugin** | Bundle of skills, hooks, subagents, and MCP servers packaged as a single installable unit. Plugins are the *distribution layer* — everything else is a building block; plugins are how you ship them. |

**Expanded skill frontmatter** (beyond agentskills.io baseline): `context: fork` (run skill in an isolated subagent), `agent:` (specify which subagent runs it), `disable-model-invocation` (pure context injection), `paths` (file-path triggers), `shell` (platform commands), and dynamic context injection via `` !`command` `` syntax.

**Key decision rules from Claude Code docs:**
- *Use skills when content is reusable across contexts. Use subagents when you need context isolation.*
- *Use subagents when one agent orchestrates. Use agent teams when peers coordinate independently.*
- *CLAUDE.md is always-on context. Skills are on-demand context. Both are content, but different trigger models.*

### 1.6  Agency Playground — Cross-Platform Plugin Marketplace (2025-2026)

Microsoft's internal `agency-microsoft/playground` repository implements a cross-platform plugin marketplace targeting both Claude Code and GitHub Copilot.

**Plugin structure:** Each plugin lives in `plugins/<name>/` with:
- `.claude-plugin/plugin.json` — Manifest: name, description, version, skills, agents, MCPs
- `agency.json` — Marketplace metadata: `engines` (`"claude"`, `"copilot"`), `category`, `platforms`, `source`

**Two-tier distribution:**
1. **Playground** (open contributions) — community-maintained plugins in the public repo
2. **Curated marketplace** (`.github-private`) — promoted after quality review, auto-synced into consolidated `marketplace.json` via GitHub Actions

**Governance:** Pre-commit hooks validate manifests, ensuring every plugin has required metadata before merge.

**Key insight:** Agency treats the **plugin** as the standard packaging boundary for cross-platform distribution — the same unit ships to Claude Code and GitHub Copilot, wrapping skills, agents, hooks, and MCP servers into one installable artifact.

---

## 2  Unified Taxonomy

Eight asset types, each answering one question.

> **Governance:** Not every taxonomy type needs its own governance track. The [Asset Types and Requirements](asset-types.md) doc maps these 8 types into 3 governed categories (Prompt+Script, Skill, Agent) with Tier 2 requirements and validation checklists. Instructions, hooks, and workflows are building blocks *within* those governed assets.

### ① Instruction — "What rules must always be followed?"

| Attribute | Value |
|---|---|
| **Form** | `*.instructions.md`, `copilot-instructions.md`, `AGENTS.md` |
| **Activation** | Automatic (always-on or pattern-matched via `applyTo`) |
| **Content** | Rules, conventions, constraints — no procedural steps |
| **Statefulness** | None |
| **Portability** | Repo-scoped (org-level possible via GitHub) |
| **Analogy** | Coding standards posted on the team wiki |

**Use when:** The rule applies to many tasks and should never be forgotten — naming conventions, error-handling policies, security constraints, template requirements.

**Do NOT use when:** The content describes *how to do a procedure* (→ Skill or Prompt).

### ② Prompt — "What single-task recipe should a human invoke?"

| Attribute | Value |
|---|---|
| **Form** | `*.prompt.md` in `.github/prompts/` |
| **Activation** | Manual — user types `/prompt-name` |
| **Content** | Task description, context references, optional tool list |
| **Statefulness** | Single turn (may chain to an agent via `agent:` field) |
| **Portability** | Repo-scoped |
| **Analogy** | A shell alias — short, dumb, does one thing |

**Use when:** The task is a single repeatable command: "create a PR", "scaffold a component", "run tests and show failures". Prompts are *triggers*, not *libraries*.

**Do NOT use when:**
- The task requires embedded multi-step logic, scripts, or reference files (→ Skill)
- The prompt needs its own tool set or persona (→ Agent wrapping a skill)
- You're writing passive rules rather than a procedure (→ Instruction)

### ③ Skill — "What reusable capability does the AI need to learn?"

| Attribute | Value |
|---|---|
| **Form** | `SKILL.md` + optional `scripts/`, `references/`, `assets/` in `.github/skills/<name>/` |
| **Activation** | Auto-loaded when relevant, or manual via `/skill-name` |
| **Content** | Domain knowledge, step-by-step procedures, scripts, examples, reference data |
| **Statefulness** | None (stateless capability, not a persona) |
| **Portability** | Cross-agent, cross-tool (open standard: agentskills.io) |
| **Analogy** | A textbook chapter the AI reads before performing surgery |

**Use when:**
- The workflow has multi-step procedures plus supporting files
- Multiple agents or prompts need the same capability
- The logic should work across VS Code, Copilot CLI, coding agent, and other tools
- You want progressive disclosure (metadata → instructions → resources)

**Do NOT use when:**
- It's a simple one-liner task with no supporting files (→ Prompt)
- It defines a persona/role rather than a capability (→ Agent)
- It's a rule/constraint rather than a procedure (→ Instruction)

### ④ Agent — "What specialized persona should the AI become?"

| Attribute | Value |
|---|---|
| **Form** | `*.agent.md` in `.github/agents/` |
| **Activation** | User selects from agent picker, or invoked as subagent |
| **Content** | Persona description, tool restrictions, model preferences, handoff definitions |
| **Statefulness** | Persistent across the chat session |
| **Portability** | Repo-scoped (or org-level via GitHub) |
| **Analogy** | A job description — defines who, not how |

**Use when:**
- Different tasks require different tool allowlists (security agent = read-only tools)
- You want a persistent persona with its own voice/approach
- You need handoff workflows between roles (plan → implement → review)
- You want to restrict or select specific models per role

**Do NOT use when:**
- You're encoding a procedure rather than a persona (→ Skill)
- You're encoding a one-shot task (→ Prompt)
- You're encoding a passive rule (→ Instruction)

**Critical rule:** Agents should be thin — persona + tool list + references to skills/instructions. Move all procedural logic into skills. Move all rules into instructions. The agent file itself should be < 100 lines.

### ⑤ Script — "What deterministic code must always run the same way?"

| Attribute | Value |
|---|---|
| **Form** | `.ps1`, `.py`, `.sh`, `.js` etc. |
| **Activation** | Called by agents, skills, prompts, hooks, humans, or CI pipelines |
| **Content** | Executable code — deterministic, testable, reviewable |
| **Statefulness** | Optional (file I/O, API calls) |
| **Portability** | Runtime-dependent |
| **Analogy** | A tool in the toolbox — the wrench, not the mechanic |

**Use when:**
- The logic must produce identical results every time
- A human could audit/test the code with conventional engineering practices
- The task involves file I/O, API calls, builds, installers, data transforms

**Do NOT use when:**
- The task requires LLM judgment or flexibility (→ Skill wrapping a script)
- The "script" is just a prompt with backticks (→ Prompt or Skill)

**Rule of thumb:** If you find an LLM prompt file containing > 30 lines of PowerShell/Python, extract the script into a `.ps1`/`.py` file and have the skill/prompt **reference** it.

### ⑥ Workflow — "What CI/CD automation must run on an event trigger?"

| Attribute | Value |
|---|---|
| **Form** | `.github/workflows/*.yml` (GitHub Actions), `azure-pipelines.yml`, VS Code tasks |
| **Activation** | Event-driven: push, PR, schedule, manual dispatch |
| **Content** | Pipeline steps — build, test, deploy, publish |
| **Statefulness** | Pipeline state |
| **Portability** | Platform-specific (GH Actions, Azure Pipelines, etc.) |
| **Analogy** | The assembly line — run when the bell rings, same steps every time |

**Use when:**
- The automation responds to a Git or CI event
- The steps must run in a reproducible, auditable environment
- The task is wholly deterministic (no LLM judgment needed)

**Do NOT use when:**
- A human triggers the task from within the editor (→ Prompt or Skill)
- The task needs LLM reasoning mid-flow (→ Agent + Skill)

### ⑦ Hook — "What deterministic side-effect must fire at a lifecycle event?"

| Attribute | Value |
|---|---|
| **Form** | Shell commands or scripts registered to lifecycle events (`hooks/*.json`, `hooks:` in agent frontmatter) |
| **Activation** | Automatic — fires on specific events (pre-tool-use, post-tool-use, stop, subagent-start, etc.) |
| **Content** | Deterministic code — formatters, validators, loggers, notifications |
| **Statefulness** | None (fire-and-forget, or blocking with exit code) |
| **Portability** | Runtime-dependent (shell commands) |
| **Analogy** | A Git hook — runs every time, same way, no judgment calls |

**Use when:**
- You need a *guaranteed* side-effect: format code after every edit, validate before commit, log telemetry
- The logic is 100% deterministic — no LLM judgment needed
- You want to enforce a rule through *action*, not just *instruction*

**Do NOT use when:**
- The logic requires LLM reasoning (→ Instruction or Skill)
- The task is a full CI pipeline (→ Workflow)
- You're writing an on-demand script (→ Script)

**Distinction from Scripts:** Hooks **are** scripts, but with a specific *event binding*. A script is a tool anyone can call; a hook is a script wired to a lifecycle trigger that fires automatically.

**Distinction from Instructions:** Instructions tell the LLM what rules to follow. Hooks bypass the LLM entirely — they run deterministic code on events.

### ⑧ Plugin — "How do I package and distribute a bundle of assets?"

| Attribute | Value |
|---|---|
| **Form** | Directory with manifest (`plugin.json` or equivalent) + bundled assets |
| **Activation** | Installed by user or organization — assets inside activate per their own rules |
| **Content** | Bundle of skills, agents, hooks, MCP servers, scripts |
| **Statefulness** | Container — individual assets have their own statefulness |
| **Portability** | Cross-platform (Claude Code, GitHub Copilot, and others via standard manifests) |
| **Analogy** | A VS Code extension or npm package — the shipping container, not the cargo |

**Use when:**
- You have a cohesive set of assets (skills + agents + hooks) that should be installed together
- You want to distribute capabilities across teams or platforms (Claude + Copilot)
- You need versioning, marketplace discovery, and installation management

**Do NOT use when:**
- You have a single skill or prompt with no distribution need (→ just use it directly)
- The assets are repo-specific with no cross-team audience (→ keep in `.github/`)
- You're building CI automation (→ Workflow)

---

## 3  Decision Flowchart

```
START: "I have automation logic to package"
  │
  ├─ Is it a passive rule/constraint?
  │     YES → ① Instruction
  │
  ├─ Is it triggered by a CI/Git event?
  │     YES → ⑥ Workflow
  │
  ├─ Must it fire automatically at a lifecycle event (edit, commit, stop)?
  │     YES → ⑦ Hook (wraps a script with event binding)
  │
  ├─ Is it 100% deterministic code (no LLM)?
  │     YES → ⑤ Script (referenced by skills/workflows/hooks)
  │
  ├─ Is it a single-task recipe with no supporting files?
  │     YES → ② Prompt
  │
  ├─ Does it define a persona / role / tool-restriction set?
  │     YES → ④ Agent (thin — delegates to skills)
  │
  ├─ Is it a bundle of assets for cross-team/cross-platform distribution?
  │     YES → ⑧ Plugin (packages skills + agents + hooks + MCPs)
  │
  └─ Otherwise → ③ Skill (multi-step procedure + resources)
```

---

## 4  Composition Patterns

Assets compose; they don't replace each other.

| Pattern | Example |
|---|---|
| **Agent → Skill** | `developer.agent.md` references `create-pr` skill |
| **Agent → Instruction** | `security.agent.md` loads `*.instructions.md` for OWASP rules |
| **Agent → Subagent** | Parent agent spawns isolated `Explore` subagent for read-only research |
| **Prompt → Agent** | `run-test-pass.prompt.md` sets `agent: tester` |
| **Prompt → Skill** | `address-pr-comments.prompt.md` is thin wrapper around the skill |
| **Skill → Script** | `create-pr/SKILL.md` calls `scripts/validate-branch.ps1` |
| **Skill → Subagent fork** | `SKILL.md` sets `context: fork` to run in isolated context window |
| **Hook → Script** | `post-edit` hook calls `Format-Code.ps1` for auto-formatting |
| **Workflow → Script** | `ci.yml` calls `build-installer.ps1` |
| **Plugin → Skill + Agent + Hook** | Plugin bundles `create-pr` skill, `developer` agent, and `post-commit` hook |

**Anti-patterns to avoid:**

| Anti-pattern | Why it's bad | Fix |
|---|---|---|
| 500-line agent file with embedded procedures | Untestable, not reusable | Extract procedures → skills |
| Prompt file with 100 lines of PowerShell | Can't test the script independently | Extract → `.ps1`, reference from skill |
| Skill that defines a persona | Confuses capability with identity | Move persona → agent, keep procedures in skill |
| Duplicate logic in prompt AND agent | Drift, inconsistency | Single source in skill, thin wrappers in prompt/agent |
| Instruction file describing a procedure | Won't be invoked at the right time | Move procedure → skill or prompt |
| Hook containing LLM logic | Hooks must be deterministic and fast | Move LLM reasoning → skill; keep hook as deterministic trigger |
| Monolithic plugin with unrelated assets | Hard to understand, install, update | Split into one plugin per capability area |
| Subagent for simple reusable content | Unnecessary context isolation overhead | Use a skill instead — subagents are for isolation, skills are for reuse |

---

## 5  Worked Example — Anatomy of `Create_a_PR`

Abstract taxonomy is easier to internalize when you map it onto something you already use every day. `Create_a_PR` is one of the most-used assets in this repo — and it currently blends several taxonomy types into a single prompt file. Walking through it shows both *why* decomposition matters and *what* each type is for.

### 5.1  Current state (monolithic prompt)

Today `Create_a_PR.prompt.md` is a ~200-line file that:

1. **Contains rules** — commit message format, branch naming, PR description template → these are *Instructions*
2. **Defines a procedure** — "check for uncommitted changes, stage files, create branch, commit, push" → this is a *Skill*
3. **Wraps a template** — standardized PR title/body with sections for Summary, Changes, Testing → this is closer to an *Agent* concern (enforcing a persona/standard)
4. **Calls a `.ps1` script** — `create_a_PR.ps1` does the actual deterministic git work → this is a *Script* (correctly separated)
5. **Is invoked manually** — user types `/Create_a_PR` → this is the *Prompt* trigger
6. **Uses the script as a hook** — the `.ps1` runs because the LLM doesn't need to decide anything, it just needs to execute → this is *Hook*-like behavior

### 5.2  Decomposed into the taxonomy

| Constituent | Type | What it contains | Reusable by |
|---|---|---|---|
| `commit-and-pr.instructions.md` | **① Instruction** | Commit message format, branch naming rules, PR description requirements | Every agent, every prompt — enforced automatically |
| `create-pr/SKILL.md` | **③ Skill** | Step-by-step procedure: validate branch → stage → commit → push → open PR | `developer` agent, `release-spec-buddy`, any future agent that ships code |
| `Create-PR.ps1` | **⑤ Script** | Deterministic git operations: branch creation, staging, pushing | CI workflows, hooks, manual terminal use, any skill |
| `Create_a_PR.prompt.md` | **② Prompt** | Thin trigger: "Create a PR for my current changes" (< 20 lines) | Human invocation only |
| `developer.agent.md` | **④ Agent** | Persona that references the skill + instruction | Users who want the full "developer" experience |

### 5.3  Why bother?

The benefit is **reuse and composability**:

- **Another agent** (`release-spec-buddy`) can reference the same `create-pr` skill without copy-pasting the procedure
- **CI pipelines** can call `Create-PR.ps1` directly — no LLM in the loop
- **Instructions** about commit format apply everywhere, not just when someone remembers to invoke the prompt
- **The prompt** becomes a trivial entry point — easy to read, easy to maintain
- **Testing** — the script is testable with Pester, the skill is auditable, the instruction is reviewable; a 200-line prompt is none of these

> **Takeaway:** When you look at any asset and can identify 3+ taxonomy types fused into one file, that's a signal to decompose. The constituent parts become building blocks others can pick up without understanding the original monolith.

---

## 6  Multi-Phase Orchestrators

The 8-type taxonomy covers individual assets, but there's a real-world pattern it doesn't directly name: **a multi-phase project that chains prompts, skills, scripts, and human gates into a single coordinated pipeline.** This is more than a prompt (one task), but it's not a workflow in the CI sense (no Git event trigger, and it has LLM reasoning). It's also not just an agent (it's not a persona — it's a *process*).

### 6.1  The gap

Consider [spec-kit-fleet](https://github.com/sharathsatish/spec-kit-fleet) — a 10-phase orchestrator that takes a feature from idea to CI-passing code:

```
specify → clarify → plan → checklist → tasks → analyze → review → implement → verify → CI
```

Each phase:
- Has its own skill/command (`speckit.specify`, `speckit.plan`, etc.)
- Produces artifacts (spec.md, plan.md, tasks.md)
- Has a **human gate** (approve / revise / skip / abort / rollback)
- Some phases run **parallel subagents** (up to 3 concurrent)
- Phase 7 deliberately uses a **different model** for cross-model review
- The orchestrator **detects existing artifacts** and resumes mid-workflow

This doesn't fit cleanly into "prompt" or "workflow" or "agent." It's a *composed project* — a fleet of cooperating assets packaged as one installable unit.

### 6.2  How it maps to the taxonomy

Even though the *orchestrator* is a new pattern, its building blocks all map to existing types:

| Component | Taxonomy type | Role |
|---|---|---|
| `fleet-config.yml` | Configuration | Settings for parallelism, models, verify integration |
| `commands/fleet-run.md` | **② Prompt** | Entry-point: `/speckit.fleet` invokes the orchestrator |
| `commands/fleet-review.md` | **② Prompt** | Standalone cross-model review |
| Each phase command (`specify`, `clarify`, ...) | **③ Skill** | Self-contained capability with its own procedures and artifacts |
| `check-prerequisites.ps1` | **⑤ Script** | Deterministic artifact detection and branch validation |
| Human gates (approve/revise/skip/abort) | **④ Agent** behavior | The orchestrator persona that manages flow control |
| Parallel subagent dispatch | **④ Agent** → **subagent** | Isolated workers for concurrent implementation |
| Artifact integrity checks | **⑦ Hook**-like | Fire after each phase to validate outputs |
| The installable extension package | **⑧ Plugin** | Distribution unit: `specify extension add fleet` |

### 6.3  What to call this

The taxonomy's answer: a multi-phase orchestrator is a **Plugin** whose internal structure follows the **Prompt Chaining** pattern (Anthropic's term) or **Orchestrator-Workers** (when it dispatches parallel subagents). It's not a new type — it's a *composition pattern* that uses types ②③④⑤⑦⑧ together.

But the *pattern* deserves a name because people build these and don't know what to call them. We propose:

> **Orchestrator Project** — A plugin-packaged, multi-phase pipeline that chains skills with human gates and optional parallel subagents. Each phase is a self-contained skill. The orchestrator itself is an agent (or agent-like prompt) that manages phase sequencing, artifact detection, and human approval loops.

### 6.4  Composition rules for orchestrator projects

| Rule | Rationale |
|---|---|
| Each phase is a standalone **skill** | Phases must be independently invocable (e.g., `/speckit.review` alone) |
| Deterministic checks are **scripts** | Artifact probing, prerequisite validation — no LLM needed |
| The sequencer is an **agent** or **prompt** | It manages flow but delegates work to skills |
| Human gates are parameters, not code | Approve/revise/skip are configuration, not branching logic |
| Mid-workflow resume uses artifact detection (scripts), not conversation history | Conversations end; artifacts on disk persist |
| Package as a **plugin** when distributing to other teams | One `extension add` installs the full pipeline |

---

## 7  Naming Conventions

| Asset | Location | Naming | Example |
|---|---|---|---|
| Instruction | `.github/instructions/` | `<scope>.instructions.md` | `python-standards.instructions.md` |
| Prompt | `.github/prompts/` | `<verb-noun>.prompt.md` | `create-pr.prompt.md` |
| Skill | `.github/skills/<name>/` | Folder = kebab-case, file = `SKILL.md` | `.github/skills/create-pr/SKILL.md` |
| Agent | `.github/agents/` | `<role>.agent.md` | `developer.agent.md` |
| Script | Near the skill/workflow that calls it | `<Verb-Noun>.ps1` | `Build-Installer.ps1` |
| Workflow | `.github/workflows/` | `<trigger-purpose>.yml` | `ci.yml` |
| Hook | Near the agent/skill config, or `hooks/` | `<event>-<action>` | `post-edit-format.sh` |
| Plugin | `plugins/<name>/` (Agency) or `.claude-plugin/` | kebab-case folder + `plugin.json` | `plugins/create-pr/plugin.json` |

---

## 8  Applying to commerce-docs × pm-workflows

> **How taxonomy maps to governance:** The 8 taxonomy types map to 3 governance tracks in [Asset Types and Requirements](asset-types.md). **Prompts + Scripts** are governed together (the script is the prompt's execution engine). **Skills** are governed as self-contained capability units (which may contain scripts internally). **Agents** are governed as thin persona wrappers. Instructions, hooks, and workflows don't have separate governance — they're validated as part of the prompt, skill, or agent that uses them.

| Current asset | Current form | Recommended form | Reason |
|---|---|---|---|
| `architect.md` / `architect.agent.md` | Duplicate agent, different repos | Shared thin agent + repo-specific instructions | Persona is identical; repo context differs |
| `create_a_pr.prompt.md` (commerce-docs) | 200+ line prompt with embedded logic | Thin prompt → shared `create-pr` skill | pm-workflows already has this as a skill |
| `resolve-pr-comments.prompt.md` | Full workflow embedded in prompt | Thin prompt → `address-pr-comments` skill | pm-workflows already has this as a skill |
| `run-test-pass.prompt.md` (both repos) | Same name, totally different behavior | Rename: `validate-prompts.prompt.md` / `run-test-pass.prompt.md` | Name collision causes confusion |
| `build-installer.ps1` (both repos) | Same filename, different products | Keep separate — they're different scripts for different products | Not actually duplicates, just naming overlap |
| `review-script-quality.prompt.md` | 5-phase PowerShell review in prompt | Convert to skill with script reference | Multi-step procedure with reuse potential |
| 500+ line agent files (commerce-docs) | Agents with embedded repo layout tables | Thin agent → instructions + skills | Apply taxonomy rule: agents should be < 100 lines |

---

## 9  Sources

1. **Anthropic** — ["Building Effective Agents"](https://www.anthropic.com/engineering/building-effective-agents), Dec 2024
2. **Agent Skills Standard** — [agentskills.io/specification](https://agentskills.io/specification), 2025
3. **OpenAI** — [Agents SDK: Agent Orchestration](https://openai.github.io/openai-agents-python/multi_agent/), 2025
4. **VS Code** — [Copilot Customization Overview](https://code.visualstudio.com/docs/copilot/customization/overview), 2025-2026  
   - [Custom Instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)
   - [Prompt Files](https://code.visualstudio.com/docs/copilot/customization/prompt-files)
   - [Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills)
   - [Custom Agents](https://code.visualstudio.com/docs/copilot/customization/custom-agents)
5. **Claude Code** — Official documentation, 2025-2026
   - [Subagents](https://code.claude.com/docs/en/sub-agents)
   - [Skills](https://code.claude.com/docs/en/skills)
   - [Agent Teams](https://code.claude.com/docs/en/agent-teams)
   - [Features Overview](https://code.claude.com/docs/en/features-overview)
   - [Best Practices](https://code.claude.com/docs/en/best-practices)
6. **Agency Playground** — Microsoft internal cross-platform plugin marketplace (`agency-microsoft/playground`), 2025-2026
7. **Internal** — Cross-repo audit of `commerce-docs` and `pm-workflows`, Jan 2026
