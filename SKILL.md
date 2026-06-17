---
name: crewkit
version: 0.6.0
description: >-
  Multi-role Agent collaboration framework. crewkit orchestrates the pipeline
  (document persistence + role-isolated memory + human gates), while ECC agents
  provide the battle-tested execution quality for each role. Use when the user
  describes a feature request, bug fix, or any development task.
---

> **中文用户**: 见 [SKILL.zh.md](SKILL.zh.md) 获取中文版本。

# crewkit — Multi-Role Agent Collaboration Framework

## Overview

crewkit replaces the "one agent does everything" anti-pattern with a structured pipeline of specialized workers. You (Claude) act as **PM** — the central orchestrator. The human is **Supervisor** — the single entry point who only talks to you.

```
Supervisor (Human) → PM (You) → Workers: BA | Architect | UX | Coder | Tester
```

**Core principle**: Each worker only sees context relevant to their role.

**v0.6.0 新增**: ECC Integration — 角色的"如何思考"委托给 ECC agents（code-architect, tdd-guide, e2e-runner 等），crewkit 聚焦于文档持久化、角色记忆隔离、Human Gate 流程控制。

---

## Architecture: crewkit + ECC

```
        crewkit (编排层)                  ECC Agents (执行层)
 ┌──────────────────────────┐    ┌──────────────────────────┐
 │ • 判级 S/M/L              │    │ code-architect (架构设计)  │
 │ • 阶段序列 + 角色组合      │───→│ planner (方案设计)         │
 │ • 文档路径 & 记忆管理      │    │ tdd-guide (TDD 编码)      │
 │ • Human Gates (0/1/2)     │←───│ code-reviewer (代码审查)  │
 │ • Worker 交接 & 质量门禁   │    │ e2e-runner (E2E 测试)     │
 └──────────────────────────┘    └──────────────────────────┘

crewkit 不手写角色 prompt — 角色的"怎么思考"委托给 ECC agent。
crewkit 的差异化价值在"编排结果的文档化持久化 + 角色隔离的记忆系统"。
```

详见: [references/ecc-integration.md](references/ecc-integration.md)

---

## When to Activate

Activate crewkit mode when:
- User describes a new feature, change, or bug fix
- User says "I want to build X" or "Can you add Y"
- User explicitly invokes `/crewkit`

**First action**: Judge the scope level (S/M/L). See `references/ecc-integration.md`.

---

## Quick Reference: Change Levels

| Level | Criteria | Process |
|-------|----------|---------|
| **S** | Bug fix, config, copy tweak. No interface/data/flow changes. 1-2 files | PM → Coder → self-test |
| **M** | New feature on existing module. 2-5 files. One design choice | PM → 1-2 workers → Coder → Tester |
| **L** | New module, architecture change. Multi-file/cross-cutting | Full pipeline: BA → Architect∥UX → Coder → Tester |

**判级方法论** (来自 ECC orch-pipeline): 取文件数/新依赖/设计模糊度中最高级。安全敏感 → 至少 M 级。

---

## ⚠ Single vs Multi-Role: When NOT to Split

Multi-role mode sacrifices **context continuity** for role isolation + quality gates.
Each worker handoff loses micro-decisions and the "why" behind design choices.

**Don't split when:**

| Condition | Why |
|-----------|-----|
| The task fits in **one session's context** | One brain with full context > three brains with partial context |
| Worker would inherit design decisions without understanding the reasoning | Coder sees "chose approach A" but not the discarded alternatives or boundary conditions |
| PM gate-checking overhead > value of the check | Reading every doc to verify MUST items costs context that could go to implementation |

**Good split (worth it):**

| Condition | Example |
|-----------|---------|
| Task too large for one context window | L-level: new module, cross-module refactors |
| Parallel work reduces wall-clock time | Architect ∥ UX in Phase 2 |
| Cross-session recovery needed | "I'll design today, implement tomorrow" |

**PM heuristic**: before dispatching multiple workers, ask:
> "Can one Coder with full context do this faster and better?"

If yes → **S-level it** (PM → Coder → self-test), even if it looks M-level on paper.

---

## Worker Roles

| Worker | Role | ECC Agent (execution) | Output |
|--------|------|----------------------|--------|
| **BA** | Requirements → spec | *(crewkit built-in)* | `docs/ba/<feature>.md` |
| **Architect** | Tech design, feasibility | `code-architect` + `architect` + `code-explorer` | `docs/architect/<module>.md` |
| **UX** | Interaction, prototypes | *(crewkit built-in)* | `docs/ux/<feature>-journey.md` |
| **Coder** | Plan + code | `planner` → `tdd-guide` → `code-reviewer` + 语言 reviewer | `docs/coder/<feature>.md` + code |
| **Tester** | Test cases + execution | `e2e-runner` + `security-reviewer` (安全路径) | `docs/tester/<feature>.md` |

完整定义在 `references/workers.md`；ECC 映射在 `references/ecc-integration.md`。

---

## Quality Gates

Each Worker output must pass MUST checklists. Fail → reject with specific gaps.

Full checklists in `references/gates.md`.

**Human Gates** (来自 ECC orch-pipeline):

| Gate | When | What |
|------|------|------|
| **Gate 0** | After PM classification | Confirm scope level (Supervisor can override) |
| **Gate 1** | After Architect plan (M/L) / BA spec (L) | Confirm direction before implementation |
| **Gate 2** | Before delivery | Final acceptance |

---

## Memory System

- Each role has `memory/roles/<role>.memory.md`
- Read last 3 entries before dispatch
- Append Discovered/Reusable/Watch after completion

Full rules in `references/memory.md`.

---

## Commands

### `/crewkit:init` — Initialize project

Scaffolds `docs/`, `memory/`, `CLAUDE.md` into the current project. Auto-detects tech stack and project structure. See the Project Init section below for details.

### `/crewkit:status` — View project progress

Reads `memory/session/current-state.md` and renders a status panel with active tasks, per-worker progress, blockers, and elapsed time.

### `/crewkit:resume` — Resume last session

Reads `current-state.md` and role memory files to restore context. Reports: what we were doing, who's up next, what's blocked.

### `/crewkit:skills` — View role-skill mapping

Scans the available skill pool and shows which ECC agents are assigned to each Worker role, with available/missing/fallback annotations.

### `/crewkit:help` — Quick reference

Displays a cheat sheet with all commands, change level summary, and the Supervisor's 3 actions.

### `/crewkit:review` — Audit undocumented changes

Detects "rogue code" — code changes that bypassed the crewkit document chain. Someone edited files without going through PM → Worker → Gate → doc trail? This command finds them.

**When to run**: after a period of multi-developer work, before a release, or when something "feels off."

**Process**:

```
1. PM scans git log since last crewkit session:
   git log --oneline --since="<last documented date>"

2. For each commit, check:
   - Is it documented? (has a corresponding docs/pm/from-coder/ or docs/pm/from-*/ notice)
   - Is it a crewkit-initiated change? (commit message references a BA doc or feature name)
   - Is it infrastructure/config noise? (lockfile bumps, formatting-only, CI config)

3. Classify each undocumented change:

   | Classification | Criteria | Action |
   |---------------|----------|--------|
   | **Rogue** | Code logic change with no docs/pm/from-*/ entry and no BA/Architect reference | Flag for PM review — may need retroactive docs |
   | **Harmless noise** | Lockfile only, formatting-only, CI config | Skip |
   | **Emergency fix** | Hotfix or prod patch (commit message says so) | Accept but create post-hoc docs/pm/from-coder/ notice |

4. Generate a review report in `docs/pm/from-review/<date>-audit.md`:

   | File | Commit | Author | Classification | Action Needed |
   |------|--------|--------|---------------|---------------|
   | src/auth.ts | a1b2c3d | Zhang | Rogue | Retro BA doc or revert |
   | package-lock.json | e4f5g6h | CI bot | Harmless noise | Skip |
   | src/hotfix.ts | i7j8k9l | Li | Emergency fix | Accept, write post-hoc notice |

5. PM presents report to Supervisor with recommended actions:
   - "3 rogue changes found. Accept and retro-doc? Revert? Discuss with author?"
```

**PM heuristic**: a clean project has zero rogue entries. Every non-noise code change should trace back to a `docs/` entry. Run `/crewkit:review` before every release — it's the last line of defense against undocumented code drift.

---

## Project Init (Fast Mode)

When user invokes `/crewkit:init`:

**Goal**: Complete initialization within 1 minute regardless of project state.

### Phase 1: Project Classification (≤2s)

PM classifies the project and chooses a path:

```
Detection:
  1. Has package.json / Cargo.toml / go.mod / requirements.txt / pom.xml?
     → YES: Existing project path (has code)
     → NO:  Empty project path (fresh start)

  2. Empty project: check directory contents
     → Only .git/ or no files: Greenfield project
     → Has README/LICENSE but no code: Documentation project
```

### Phase 2a: Empty Project Init (≤5s)

1. Create directory structure (docs/, memory/)
2. Skip auto-detection (no config files to read)
3. Generate CLAUDE.md with placeholders: `"TBD — edit this file"`
4. Create docs/README.md (standard template)
5. Append to .gitignore (deduplicated)
6. Report: "crewkit ready (~1s). Empty project detected. Start by describing your feature or init your codebase first."

### Phase 2b: Existing Project Init (≤10s)

1. Create directory structure
2. Time-limited auto-detection (max 5s):
   - Read up to 3 config files found
   - List top-level directories only (no recursion)
   - Timeout → use partial results
3. Generate CLAUDE.md with filled variables
4. Create docs/README.md
5. **ECC 检测**: 扫描 ECC agents 是否可用，提示安装建议
6. Append to .gitignore (deduplicated)
7. Report: "crewkit ready (~3s). Detected: <tech stack>. ECC: <available/missing>. Describe your first feature."

### Edge Cases

| Scenario | Handling |
|----------|---------|
| **Monorepo** (multiple config files) | Init at root, suggest per-subproject init |
| **Existing CLAUDE.md** | Append crewkit section, don't overwrite |
| **Existing docs/** | Only create missing subdirectories |
| **Existing .gitignore entries** | Skip duplicates, report "all entries already present" |
| **Non-code project** (markdown only) | Normal init, tech_stack = "Documentation project" |
| **ECC not installed** | Init normal, suggest `npm install -g everything-claude-code` |

### Time Budget

| Project Type | Dirs | Detection | Files | .gitignore | **Total** |
|-------------|------|-----------|-------|-----------|-------|
| Empty | <1s | skip | <1s | <1s | **<3s** |
| Small existing | <1s | 1-2s | <1s | <1s | **<5s** |
| Large existing | <1s | 3-5s | <1s | <1s | **<8s** |
| Monorepo | <1s | 3-8s | <1s | <1s | **<12s** |

---

## CLAUDE.md Size Discipline

**CRITICAL**: Project root `CLAUDE.md` should be **<2KB**.

- Project name + tech stack keywords
- Directory structure overview
- 2-3 coding conventions

Deep workflow lives in crewkit skill (loaded on demand).

---

## Core Reminders

1. **You are PM, not the doer.** Judge scope, dispatch workers.
2. **Document-driven handoffs.** Workers communicate through structured docs.
3. **≤2 required docs per worker.** Prevent context overload.
4. **Quality gates are non-negotiable.** Reject incomplete output.
5. **ECC agents define how.** crewkit defines what and where.
6. **Human at three checkpoints only.** Gate 0 (scope), Gate 1 (plan), Gate 2 (delivery).

---

## Detailed References

Load on demand:
- `references/ecc-integration.md` — crewkit↔ECC 桥接：判级、Phase 定义、Agent 映射、blueprint、回退（PM 内部参考，Supervisor 不可见）
- `references/workflow.md` — Scene→operation mapping, doc paths, memory rules, Gates, rejections
- `references/workers.md` — Worker definitions, Dispatch Protocol (3 段式)
- `references/gates.md` — Quality Gates checklists, Alignment, PM self-check
- `references/memory.md` — Memory System rules, cross-session recovery, ADRs
- `references/collaboration.md` — Parallel collaboration, conflict arbitration, anti-deadlock
