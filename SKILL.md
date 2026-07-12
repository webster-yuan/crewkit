---
name: crewkit
version: 0.7.0
description: >-
  Multi-role Agent collaboration framework. crewkit orchestrates the pipeline
  (document persistence + role-isolated memory + human gates), while ECC agents
  provide the battle-tested execution quality for each role.
  v0.7.0 upgrades from skill to plugin — each Worker role is now a dedicated
  agent with proper tool restrictions, plus real slash commands. Use when the
  user describes a feature request, bug fix, or any development task.
---

> **中文用户**: 见 [SKILL.zh.md](SKILL.zh.md) 获取中文版本。

# crewkit — Multi-Role Agent Collaboration Framework

## Overview

crewkit replaces the "one agent does everything" anti-pattern with a structured pipeline of specialized workers. You (Claude) act as **PM** — the central orchestrator. The human is **Supervisor** — the single entry point who only talks to you.

```
Supervisor (Human) → PM (You) → Workers: BA | Architect | UX | Coder | Tester
```

**Core principle**: Each worker only sees context relevant to their role.

**v0.7.0**: 从 Skill 升级为 **Plugin** — 每个 Worker 角色成为独立 Agent（BA/Architect/UX/Coder/Tester），拥有专属工具权限约束。新增 6 个真实 slash commands。详见 [Why a Plugin?](#why-a-plugin)。

**v0.6.0 引入**: ECC Integration — 角色的"如何思考"委托给 ECC agents，crewkit 聚焦于文档持久化、角色记忆隔离、Human Gate 流程控制。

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

## Why a Plugin?

crewkit v0.6.0 是 Skill — 一个 SKILL.md 文件 + references/。v0.7.0 升级为 Plugin。

### Skill 的局限

作为纯 Skill，crewkit 有三个无法解决的问题：

| 问题 | 影响 |
|------|------|
| **Worker 角色无工具隔离** | PM 用文字 prompt 约束"不要写代码"——但文字约束不可强制执行。BA 可以改源码，UX 可以删数据库。 |
| **命令是文本匹配，不是真实 slash command** | `/crewkit:init` 依赖 LLM 看到用户输入后匹配 SKILL.md 中的文字模式。不匹配时静默失败，用户不知道命令存在。 |
| **无自动化能力** | PM 每次新会话都要手动读 INDEX.md + current-state.md 恢复上下文。Skill 不能 hook 会话启动事件。 |

### Plugin 的解决方案

| 新增能力 | 解决的问题 |
|----------|-----------|
| **`agents/` — 5 个独立 Agent 定义** | BA 只有 `[Read, Grep, Glob, Write]` 工具——真写不了代码。Architect 不能写业务代码。Coder 全权限但受 TDD 流程约束。工具权限隔离从"文字建议"变成"系统强制"。 |
| **`commands/` — 6 个真实 slash commands** | `/crewkit:init`、`/crewkit:status`、`/crewkit:resume`、`/crewkit:review`、`/crewkit:skills`、`/crewkit:help` — 可发现、可自动补全、不依赖 LLM 文本匹配。 |
| **`agent.yaml` + `package.json`** | npm 分发 (`npm install -g crewkit`)，Plugin manifest 声明 skills/commands/tags，与其他 Plugin 可组合。 |

### 不变的部分

- `SKILL.md` 保留 — PM 的调度手册
- `references/` 保留 — Worker 定义、ECC 桥接、文档模型、质量门禁
- `templates/` 保留 — 项目脚手架文件
- crewkit 的核心价值没变：文档持久化 + 角色隔离记忆 + Human Gates

**Skill 验证了流程可行。Plugin 让流程有真正的工具权限约束和命令可发现性。**

---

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
   - Is it documented? (has a corresponding doc in docs/ with @updated after this date?)
   - Is it a crewkit-initiated change? (commit message references a feature name matching INDEX)
   - Is it infrastructure/config noise? (lockfile bumps, formatting-only, CI config)

3. Classify each undocumented change:

   | Classification | Criteria | Action |
   |---------------|----------|--------|
   | **Rogue** | Code logic change with no doc trail | Flag for PM review — may need retroactive docs |
   | **Harmless noise** | Lockfile only, formatting-only, CI config | Skip |
   | **Emergency fix** | Hotfix or prod patch (commit message says so) | Accept but create post-hoc doc update |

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
3. **One doc per artifact, in-place updates.** No `-v2` copies, no internal changelogs. Git is history.
4. **≤2 required docs per worker.** Prevent context overload.
5. **Quality gates are non-negotiable.** Reject incomplete output.
6. **ECC agents define how.** crewkit defines what and where.
7. **Human at three checkpoints only.** Gate 0 (scope), Gate 1 (plan), Gate 2 (delivery).
8. **Every doc has a Header. INDEX is the map.** PM reads INDEX once, reads Header (5 lines), decides. See `references/doc-model.md`.

---

## Detailed References

Load on demand:
- `references/ecc-integration.md` — crewkit↔ECC 桥接：判级、Phase 定义、Agent 映射、blueprint、回退（PM 内部参考，Supervisor 不可见）
- `references/doc-model.md` — 📄 **文档模型规范**: Header 格式、INDEX 注册表、in-place 更新规则、消除 from-*/ 模式
- `references/workflow.md` — Scene→operation mapping, doc paths, memory rules, Gates, rejections
- `references/workers.md` — Worker definitions, Dispatch Protocol (3 段式)
- `references/gates.md` — Quality Gates checklists, Alignment, PM self-check
- `references/memory.md` — Memory System rules, cross-session recovery, ADRs
- `references/collaboration.md` — Parallel collaboration, conflict arbitration, anti-deadlock
