# crewkit — Your AI Development Team

> **One Claude doing everything = attention decay, forgotten edge cases, perfunctory testing.**
> crewkit splits the work across 5 specialized Agents — each with independent context,
> enforced tool boundaries, and persistent memory. You're not operating an AI tool.
> You're supervising an AI team.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-6C4DFF)](https://claude.ai/code)
[![Version](https://img.shields.io/badge/version-0.7.0-blue)](https://github.com/webster-yuan/crewkit)

*[中文文档](README.zh.md)*

---

## The Two Problems crewkit Was Born to Solve

crewkit started with one frustration and discovered a second along the way.

### Problem 1: Cross-Session Amnesia (Why crewkit Was Created)

You're working on a feature. Claude designs the architecture, writes the code, runs the tests. Great session. Then you close your laptop.

**Next morning, new session. Claude remembers nothing.**

Not the architecture decision. Not why you picked REST over GraphQL. Not the edge case the BA found that would break everything if ignored. You re-explain the project. You re-explain the feature. You re-explain what was done and what's blocked. Every. Single. Time.

This was the spark. **We wanted the project itself to remember.** Not Claude's session memory — that evaporates. The project directory. Files on disk that any Claude session can read to restore context instantly.

### Problem 2: Single-Agent Decay (Discovered During Development)

As we built the document persistence system, we noticed a second problem. Even *within* a single session, the same Claude doing requirements → architecture → code → testing degrades as context grows:

```
Phase          Context Size    Quality
─────────────────────────────────────────────
Requirements    5K tokens     Sharp. Asks good clarifying questions.
Architecture   15K tokens     Still competent. But starting to forget edge cases.
Coding         25K tokens     "Why did we pick approach A?" — that reasoning is 20K tokens ago.
Testing        35K tokens     Perfunctory. Happy path only. The 3 edge cases? Buried.
```

**The same model that wrote excellent requirements at 5K tokens writes lazy tests at 35K.** Not less capable — its attention is diluted across 30K tokens of accumulated conversation. Each turn pushes earlier reasoning further into the ["lost-in-the-middle"](https://arxiv.org/abs/2307.03172) dead zone.

You feel this as: *"Why is Claude getting worse the longer we work on this?"*

### One Architecture Solves Both

**Persist state to the project directory. Split work across specialized agents with small, independent contexts.**

The document chain solves Problem 1 — `INDEX.md` + `current-state.md` + role memory files mean any session can restore full context in seconds. The role-split architecture solves Problem 2 — each Worker operates in ≤3K tokens, inheriting compressed decisions (documents) instead of raw conversation history.

---

## How crewkit Solves It: Six Hooks

crewkit replaces "one agent with amnesia and a growing context" with **five agents who write everything down, each with independent, small contexts**.

### Hook 1: Open a New Session → Restore Full Context in Seconds

```
Single Agent (new session):           crewkit (new session):
                                        PM reads:
"Hi Claude, I'm working on a            ├── docs/INDEX.md        → 3 active features, 0 blocked
 project called admin-panel.            ├── current-state.md     → audit-log: Tester running, ⏱️ 45m
 We were adding an audit log            ├── architect.memory.md  → "RBAC reusable, JWT middleware exists"
 feature. The architecture uses         └── 5 doc Headers        → @summary × 5, 50 tokens each
 REST with JWT auth. The BA doc
 is in docs/ba/audit-log.md.           Reports to Supervisor:
 We were at the testing phase.          "Welcome back. audit-log [M]: BA✅ Arch✅ UX✅ Coder✅ → Tester running.
 The Tester was about to run...         No blockers. Next: Gate 2 final acceptance. What should we tackle?"
 ... (5 minutes of re-explaining)
```

**What you feel**: You close your laptop at 6pm. Open it at 9am. Claude says "Welcome back — audit-log is at Tester phase, no blockers, here's where we are." You didn't say a word.

This was crewkit's original reason for existing. Everything else was discovered along the way.

### Hook 2: Each Worker Operates in ≤3K Tokens

```
Single Agent:                          crewkit:
┌─────────────────────────┐            BA:   需求文档 (2K) + BA记忆 (1K)         = 3K
│ 需求 (5K)                │            Architect: 需求文档 (2K) + 架构记忆 (1K)   = 3K
│ 架构讨论 (3K)             │            Coder: 架构文档 (1.5K) + 交互文档 (1K)    ≈ 3K
│ 交互设计 (2K)             │            Tester: 接口定义 (1K) + 状态矩阵 (1K)     = 2K
│ 编码记录 (8K)              │
│ 测试日志 (2K)              │            每个 Worker 的上下文 ≤3K tokens
│ ...                      │            不相关的 Phase 内容根本不在上下文里
│ 总计: 35K+ tokens         │
│ 每个 turn 都读全量          │
└─────────────────────────┘
```

BA doesn't need to see the tech stack. Coder doesn't need to re-derive requirements — they read BA's structured spec (2K tokens, not 5K of raw conversation). Tester doesn't need the architecture trade-off discussion — just the interface definitions and state matrix.

**What you feel**: Claude stops getting dumber as the project progresses.

### Hook 3: Documents Are Context Compression — Inherit Conclusions, Not Process

Architect researches 5 candidate solutions, compares trade-offs, picks one. That process generates ~8000 tokens of reasoning.

```
Single Agent:  Coder inherits all 8000 tokens (including the 4 rejected alternatives)

crewkit:       Architect → 架构文档 (1500 tokens) → Coder reads only this
               8000 tokens compressed into: "选方案C。API: GET /api/logs?filter=..."
```

Coder doesn't need to know *why* Architect rejected GraphQL. They need to know the API is REST, the endpoint is `GET /api/logs`, and the filter parameter schema.

**What you feel**: Each phase hands off a crisp decision, not a dump of brain history. Context stays lean. Attention stays sharp.

### Hook 4: Cross-Session Role Memory — Your Team Gets Smarter Over Time

```
Session 1:  Architect spends 15 min researching RBAC vs ABAC → writes to memory:
            "RBAC fits this project's scale. JWT middleware is reusable."

Session 2:  Architect dispatched for a new admin feature → memory auto-injected →
            sees "RBAC reusable" → skips research → delivers architecture in 5 min
```

Single-agent mode: every new session starts from zero. Previously researched constraints? Gone. Past pitfalls? You'll rediscover them the hard way.

crewkit: each role's memory file accumulates Discovered patterns, Reusable code, and Watch items. PM injects the last 3 entries into the Worker's prompt before dispatch.

**What you feel**: The second feature is faster than the first. The tenth feature is faster than the fifth. Your AI team has institutional memory.

### Hook 5: Self-Review Blind Spot Is Eliminated

A single agent designing, implementing, and testing the same feature is **the same brain reviewing its own work**. Architecture gaps and edge-case omissions are nearly impossible to self-detect — not a capability issue, a perspective issue.

```
crewkit:
  Architect designs → Coder implements → Tester independently verifies
  ↑ Three independent perspectives on the same feature
  Tester doesn't care if the code is elegant — they verify: "does it match the spec?"
```

This mirrors the reason human teams don't let developers test their own code. It's not that they're bad engineers. It's that the person who wrote it is the least likely to see what's wrong with it.

**What you feel**: Bugs get caught before you see them. The Tester finds things the Coder never would have checked.

### Hook 6: Parallel Execution — Architect Researches While UX Designs

Architect's technical research and UX's interaction design share one dependency: the BA requirements doc. They don't depend on each other.

```
Single Agent (serial):   BA (10m) → Architect (15m) → UX (15m) → Coder → Tester (10m)
                         Wall-clock: 50+ minutes

crewkit (parallel):      BA (10m) → Architect ∥ UX (15m, parallel) → Coder → Tester
                         Wall-clock: 35+ minutes. Two workers, independent contexts.
```

**What you feel**: The project moves faster — and the two parallel workers don't pollute each other's context.

---

### The Core Insight Behind All Six Hooks

> **Long-context single sessions cause LLM attention decay. crewkit solves this by splitting work across multiple agents, each with a small, role-specific context. Workers inherit compressed decisions (documents), not raw conversation history.**

---

## When to Use crewkit

| Scenario | Recommendation | Why |
|----------|---------------|-----|
| Bug fix, config tweak, ≤2 files | **Skip crewkit** | Overhead > value. Direct Claude is faster. |
| New feature, clear requirements | **crewkit M-level** or single session | If context fits in one session, one brain is faster. |
| New module, architecture refactor | **crewkit L-level** | Document chain + cross-session recovery + audit trail. |
| Vague requirements, need clarification | **crewkit** | BA phase forces you to figure out what you actually want. |

crewkit internally delegates execution methodology to ECC agents (code-architect, tdd-guide, code-reviewer, e2e-runner, security-reviewer). You get battle-tested execution quality transparently.

---

## Quick Start

**1. Initialize:**

```
/crewkit:init
```

Scaffolds `docs/`, `memory/`, `CLAUDE.md` in your project. Auto-detects tech stack. <8 seconds.

**2. Describe your feature:**

```
I want to add an audit log to the admin panel
```

Claude becomes **PM** — judges scope (S/M/L), dispatches Workers, orchestrates the pipeline.

**3. You step in at three checkpoints:** Gate 0 (scope confirm), Gate 1 (plan review), Gate 2 (final acceptance). Everything else is PM-automated.

---

## Architecture: crewkit + ECC

### crewkit Controls What You Touch. ECC Controls How You Think.

```
┌──────────────────────────────────────────────────┐
│              crewkit Plugin (调度层)               │
│                                                    │
│  agents/ — 5 Worker Agents with tool permissions   │
│  │  BA:        [Read, Grep, Glob, Write]          │
│  │  Architect: [Read, Grep, Glob, Bash, Web]      │
│  │  UX:        [Read, Grep, Glob, Write, Bash]    │
│  │  Coder:     [Read, Grep, Glob, Write, Edit, Bash] │
│  │  Tester:    [Read, Grep, Glob, Write, Edit, Bash] │
│  │                                                │
│  │  Tool restrictions are ENFORCED by runtime.     │
│  │  BA literally cannot call Bash. Architect       │
│  │  literally cannot call Edit.                    │
│                                                    │
│  commands/ — 6 real slash commands                 │
│  references/ — 7 spec documents                    │
│  templates/ — project scaffolding                  │
└────────────────────┬─────────────────────────────┘
                     │ internal dispatch (subagent_type)
┌────────────────────▼─────────────────────────────┐
│              ECC Agents (执行层)                    │
│                                                    │
│  code-architect    → Architect's methodology       │
│  planner           → Coder's plan design           │
│  tdd-guide         → Coder's RED-GREEN-REFACTOR   │
│  code-reviewer     → Confidence-filtered review    │
│  e2e-runner        → Tester's test execution       │
│  security-reviewer → Auto-triggered on auth/DB/API │
│                                                    │
│  Execution methodology. Transparent to Supervisor.  │
└──────────────────────────────────────────────────┘
```

**crewkit and ECC aren't competitors. crewkit is the navigation system; ECC is the engine. You drive with both.**

### Document Model: Built for LLM Context Windows

crewkit v0.7.0 redesigned its document model around one insight: **documents are read by LLMs more often than by humans** — so optimize for LLM scanning cost.

```
Each artifact doc (docs/ba/, docs/architect/, ...):

<!--
@doc: ba                              ← LLM reads 5 lines, knows:
@feature: audit-log                      "This is the BA doc for audit-log,
@module: admin-panel                      about filtering/exporting logs.
@status: active                           Last updated July 12. Active."
@since: 2026-07-10
@updated: 2026-07-12                  Cost: ~50 tokens to decide relevance.
@summary: 管理员查看操作日志，按时间/用户/IP筛选，导出CSV     Before: ~2000 tokens reading full doc.
@deps: docs/architect/admin-panel.md
-->

docs/INDEX.md                         ← PM reads once, sees all docs × all statuses
                                         Active / Draft / Archived / Module Index
```

- **One doc per artifact, in-place updates.** No `-v2`, `-new`, `-final` copies.
- **Git is the changelog.** `git log -- docs/ba/audit-log.md` shows every revision.
- **No more `docs/pm/from-*/` clutter.** Worker completion tracked in `current-state.md` status + Header `@updated`.

### [Deep Dive: Why Single-Agent Workflows Fail →](#why-single-agent-workflows-fail)
### [Deep Dive: How crewkit Solves It (4 Mechanisms) →](#how-crewkit-solves-it)
### [Full Evolution History (v0.5 → v0.6 → v0.7) →](docs/EVOLUTION.md)

---

## Known Limitations

### Skill Layer vs Infrastructure Layer

crewkit runs in the **Skill layer (prompt layer)**. Claude Code's runtime (auto-subagents, context compaction, hook system) runs in the **infrastructure layer**. There is no weight declaration mechanism between them.

**v0.6.0 improvement**: crewkit now delegates role execution to ECC agents, which are properly registered Claude Code agents. This reduces (but doesn't eliminate) conflicts.

**Remaining concern**: Claude Code may auto-trigger built-in agents during crewkit-managed phases. crewkit relies on prompt-level hints to suppress this — no hard enforcement mechanism yet.

**Current mitigation**: PM adds an extra gate-check after each Worker completes: "Did any built-in agent interfere?" If yes, record it in the Worker's memory.

## Why Single-Agent Workflows Fail

Cramming requirements → architecture → code → testing into one agent triggers six systemic problems:

| Problem | Root Cause | Symptom |
|---------|-----------|---------|
| **Context overload** | One session holds the entire chain's context | LLM reasoning quality degrades the further you go; early details get lost |
| **Role confusion** | Same agent switches between architect, coder, tester mindsets | Loss of depth on each switch; design decisions and implementation contaminate each other |
| **No institutional memory** | Every new session starts from scratch | Previously researched constraints and pitfalls are gone — you step on the same rakes |
| **Long-chain decay** | Thousands of tokens of reasoning chain from requirements to tests | Decision quality at the tail (testing) is far below the head; testing becomes perfunctory |
| **Self-review blind spot** | Same agent reviews its own plan | Architecture gaps and edge-case omissions are nearly impossible to self-detect |
| **Human bottleneck** | Either the human watches everything (exhausting) or nothing (loss of control) | No structured intervention points between the two extremes |

### Root Cause

**LLM attention decay in long-context, multi-role-mixed scenarios.** As a single agent pushes forward on the requirements-to-delivery chain, context inflates at every step. By the time it reaches the back end (coding, testing), the original intent is buried under layers of prior reasoning — drift is inevitable.

---

## How crewkit Solves It: Four Core Mechanisms

### Core Idea: Divide and Conquer

```
Traditional:                          crewkit:

Single Agent                          Supervisor (Human)
  │                                      │
  ├── Understand reqs (vague)            PM (orchestrator)
  ├── Design arch (off the cuff)         │
  ├── Write code (trial and error)       ├── BA        → requirements doc  [focus: clarify + bound]
  └── Test a bit (perfunctory)           ├── Architect → architecture doc  [focus: tech + feasibility]
                                         ├── UX        → interaction doc   [focus: flows + states]
                                         ├── Coder     → code              [focus: plan → implement]
                                         └── Tester    → test report       [focus: independent verify]
```

**Each Worker only processes context within its role.** BA doesn't need to know the tech stack. Coder doesn't need to re-derive requirements — they read BA's structured spec.

### Four Core Mechanisms

#### 1. Documents as Interfaces — structured artifacts replace raw context passing

Workers don't pass session histories. They pass **structured documents**. A 500-line architecture doc is a compressed distillation of thousands of lines of the Architect's reasoning. The next worker reads the doc, not replays the thought process.

```
Raw request (natural language, vague)
    → BA doc (structured spec, ~200 lines)
    → Architect doc (candidate solutions + interface definitions, ~300 lines)
    → UX doc (state matrix + flow diagrams, ~200 lines)
    → Coder plan (change scope + steps, ~150 lines)
    → Code
    → Tester report (test case matrix, ~150 lines)
```

Every step **refines and structures**, rather than blindly appending raw context.

#### 2. Role Isolation — each Worker has independent memory and context boundaries

| Isolation Dimension | Mechanism |
|--------------------|-----------|
| **Prompt isolation** | Each Worker injected with role-specific prompt defining scope and behavioral constraints |
| **Memory isolation** | Each Worker has its own `memory/roles/<role>.memory.md`, accumulating only its domain knowledge |
| **Context isolation** | Workers read only their required docs (≤2), shielded from other roles' noise |
| **Discipline isolation** | "Stay in your lane" — Architect doesn't design UI, UX doesn't decide data models, Coder doesn't make design decisions |

#### 3. Quality Gates — MUST checklists at every handoff

Every role handoff has a quality gate, executed by someone who is **not the producer**. Architect reviews Coder's plan. Tester independently verifies Coder's code. Cross-review naturally covers self-review blind spots.

#### 4. Cross-Session Memory — role knowledge compounds

After every task, each Worker appends to its memory file. Next time PM dispatches that role, the last 3 memory entries are injected into the prompt. Knowledge doesn't evaporate when the session ends.

---

## Flow Design: Three-Tier Triage

```
Supervisor states request
    │
    ▼
PM grades (no interface/data/flow changes → S-level)
    │
    ├── S-level (bug fix, copy tweak)
    │     PM → Coder directly → PM self-test (same session)
    │
    ├── M-level (new feature on existing module)
    │     PM pulls 1-2 workers → Coder → Tester (2-3 sessions)
    │
    └── L-level (new module, architecture change)
          Full 7-stage pipeline: BA → Architect∥UX → Coder + Tester
```

**Small changes don't mobilize the entire team.** Only major changes pull full firepower.

---

## Project Structure

```
crewkit/                              # ← this repo (skill source)
├── SKILL.md                          # Skill definition (Claude Code entry point)
├── README.md                         # This file
├── README.zh.md                      # Chinese documentation
├── install.sh / install.ps1          # Install scripts
├── templates/                        # Project scaffold (copied on /crewkit:init)
│   ├── CLAUDE.md                     #   PM protocol reference
│   ├── docs/                         #   Per-role output templates
│   │   ├── ba/                       #     BA: requirements + prototypes
│   │   ├── architect/                #     Architect: architecture + research + review
│   │   ├── ux/                       #     UX: interaction documents
│   │   ├── coder/                    #     Coder: implementation plans + debug
│   │   ├── tester/                   #     Tester: test reports + E2E
│   │   ├── pm/                       #     PM: dispatch protocols + quality gates + inbox
│   │   └── roles/                    #     Tech role definitions (frontend/backend/data/...)
│   └── memory/                       #   Cross-session role memory system
│       ├── roles/                    #     Per-worker knowledge accumulation
│       ├── session/current-state.md  #     Session state recovery
│       └── decisions/                #     Architecture Decision Records (ADR)
├── LICENSE                           # MIT
└── .gitignore
```

---

## Tech-Stack Agnostic

crewkit is a **methodology-level** skill. It doesn't bind to any language or framework:

- Frontend project? Inject `frontend-patterns` skill for UX + Coder
- Backend project? Inject `api-design` + `database-reviewer` for Architect
- Full-stack? Split by module — UI goes M-level (UX→Coder), API goes M-level (Architect→Coder)
- Non-software work (research reports, content production)? Keep BA + PM + Tester, swap the other roles for domain equivalents

What stays constant: **role separation, documents as interfaces, quality gates, cross-session memory**.

---

## How crewkit Differs from CrewAI / Multi-Agent SDKs

crewkit is often compared to **CrewAI** — the leading Python multi-agent framework. They solve different problems:

| | **CrewAI** | **crewkit** |
|---|-----------|------------|
| **What it is** | Python SDK — you write code to define agents | Claude Code skill — you talk to it |
| **Onboarding** | `pip install` + write Python/YAML | `/crewkit:init` then describe your feature |
| **Agent communication** | In-memory Python objects | Structured markdown documents (traceable, auditable) |
| **Context management** | No built-in limits | ≤2 required docs per worker (prevents attention decay) |
| **Quality control** | No built-in gates | MUST checklists at every handoff, reviewed by non-producer |
| **Human role** | Optional hook | **Structural — Supervisor is the pivot** of the entire workflow |
| **Cross-session memory** | Task-scoped | File-persisted per-role memory, compounds across sessions |
| **Task triage** | All tasks run same flow | S/M/L three-tier — small fixes don't mobilize the whole team |
| **Best for** | Building agent-based applications | Running a disciplined development process with AI agents |

**CrewAI is a library for building agent applications. crewkit is a protocol for running a development team of agents.** They're complementary — you could use crewkit to manage the development of a CrewAI-based app.

---

## Why "Supervisor" Not "Product Owner" or "Tech Lead"

People sometimes wonder: *"Am I the client now? I used to be the developer."*

You're neither. **Supervisor** is a distinct role:

- Not a **client** — this is your project, you're not outsourcing
- Not a **tech lead** — you don't manage people or write code
- You're a **decision-maker + quality inspector** — you define what to build (confirm BA doc), verify it's right (final acceptance), and trust the PM to handle everything in between

The depth didn't disappear — it shifted from *execution depth* (I know how to implement this) to *system depth* (I designed a protocol that keeps agents from drifting).

---

## Contributing

Issues and PRs welcome.

```bash
git clone https://github.com/webster-yuan/crewkit.git
cd crewkit
# SKILL.md is the main file, templates/ is the scaffold
```


## Versions

| Version | Init Mode | Init Time | Notes |
|---------|-----------|-----------|-------|
| **v0.7.0** | Plugin | <1s | Plugin upgrade — 5 dedicated Agents with tool permissions + 6 slash commands + Header/INDEX doc model |
| **v0.6.0** | Fast+ | <1s | ECC Integration — role execution delegated to ECC agents (code-architect, tdd-guide, code-reviewer, e2e-runner, security-reviewer) |
| **v0.5.0** | Fast+ | <1s | Ecosystem positioning + `/crewkit:review` command + usage guide |
| **v0.4.0** | Fast+ | <1s | Commands (status/resume/help), auto-detect, skill-check, version tracking |
| **v0.3.0** | Fast | <1s | Only directory structure + 2 core files |
| **v0.2.0** | Standard | ~6s | Full templates + references (35 files) |
| **v0.1.0** | Full | ~15s | Complete copy including memory templates |

## License

MIT — see [LICENSE](LICENSE)
