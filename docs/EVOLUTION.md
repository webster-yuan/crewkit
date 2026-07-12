# crewkit 演进史：从 Skill 到 Plugin

> 一个多角色 Agent 协作框架，如何从"一个 Markdown 文件"演进为"一个有工具权限约束的 Plugin"。

---

## 梗概图

```
v0.5.0 (2026-07)                v0.6.0 (2026-07)                v0.7.0 (2026-07)
Skill                           Skill + ECC Bridge              Plugin
──────────────────────────────────────────────────────────────────────────────────

┌──────────┐                   ┌──────────┐                   ┌──────────┐
│ SKILL.md │                   │ SKILL.md │                   │ SKILL.md │ (PM 调度)
│ 手写5角色 │                   │ + ECC桥接 │                   │ + agents/│ (5 Agent)
│ prompt   │                   │ references│                   │ commands/│ (6 命令)
└────┬─────┘                   └────┬─────┘                   └────┬─────┘
     │                              │                              │
     │ 问题1: 技能发现靠            │ 问题2: 文档每次             │ 问题3: 工具约束
     │ 关键词扫描，不稳定           │ 创建新文件，历史残留        │ 靠prompt文字，不可执行
     │                              │                              │
     ▼                              ▼                              ▼
┌──────────┐                   ┌──────────┐                   ┌──────────┐
│Superpowers│                  │ ECC Agent│                   │Plugin Agent│
│(被动技能库)│                  │(执行引擎) │                   │(工具权限隔离)│
└──────────┘                   └──────────┘                   └──────────┘

核心问题                         核心问题                         核心问题
"技能怎么分配给角色"             "文档怎么管不乱"                "角色边界怎么强制执行"
```

---

## v0.5.0 — 多角色框架的诞生

### 背景与动机

单人用 Claude Code 开发时，一个 Agent 包揽需求分析→架构设计→编码→测试。这带来了上下文污染、角色混淆、无制度记忆等问题。

v0.5.0 的核心洞察：**把"一个 Agent 做所有事"拆成 Supervisor + PM + 5 个专业 Worker**。

### 架构

```
Supervisor (Human) → PM (Claude) → BA | Architect | UX | Coder | Tester
```

- **SKILL.md**：PM 的调度手册，含 S/M/L 判级、Worker 角色定义、Quality Gates
- **references/**：workflow.md, workers.md, gates.md, memory.md, collaboration.md
- **templates/**：项目脚手架文件，`/crewkit:init` 时复制到用户项目

### 技能分发：Dynamic Skill Discovery

v0.5.0 的技能分发逻辑是**四层动态发现**：

```
1. Base Skills (静态映射) → 每个角色预定义几个 skills
2. Dynamic Discovery (关键词扫描) → 扫描用户环境所有 skills，按关键词归类
3. Skill Scouting (任务匹配) → 根据当前任务+项目指纹，返回 top 3-8 个
4. Availability Check (降级) → 缺失的 skill 用通用 prompt 替代
```

**技能来源**：Superpowers（被动技能库）。ECC 被判定为"冲突方"（两个调度者，无互操作协议）。

### 遇到的问题

| 问题 | 影响 |
|------|------|
| **技能发现不可靠** | 关键词匹配粗糙——`security-*` 同时匹配给 Architect 和 Tester，但不知道具体该用哪个 |
| **Superpowers 依赖** | 用户的 skill 环境千差万别，不能假设都有 Superpowers |
| **ECC 定位尴尬** | README 里写"ECC 和 crewkit 冲突"，但 ECC 的 agents 质量明显更好 |
| **角色 prompt 手写** | 每个 Worker 的"怎么思考"靠 PM 在 dispatch 时写 5 段式 prompt——冗长且不稳定 |

### 文档模型

```
docs/
├── ba/<feature>.md
├── architect/<module>.md
├── pm/
│   ├── from-ba/2026-07-10-done.md     ← 每次完成创建新文件
│   ├── from-architect/2026-07-10-done.md
│   └── ...
```

**问题**：`docs/pm/from-*/` 每次 Worker 完成就创建一个带日期前缀的文件，时间一长就成了垃圾场。没有"当前版本"概念。

---

## v0.6.0 — ECC 从"敌人"变成"底座"

### 背景与动机

v0.5.0 把 ECC 定位为冲突方，但实践发现：
- ECC 的 agents（code-architect, tdd-guide, code-reviewer, e2e-runner）是社区大量实战打磨的
- crewkit 手写的角色 prompt 质量远不如 ECC agents
- "crewkit 做调度 + ECC 做执行"才是正确分工

v0.6.0 的核心洞察：**ECC 不是 crewkit 的替代品，是 crewkit 的执行引擎。**

### 架构变化

```
v0.5.0:  crewkit (调度+执行) + Superpowers (技能库)
v0.6.0:  crewkit (调度+文档) → ECC orch-pipeline (编排) → ECC agents (执行)
```

新增 `references/ecc-integration.md`：
- 判级标准来自 ECC orch-pipeline（trivial/small/std/large → S/M/L）
- 5 种操作类型：orch-add-feature / orch-change-feature / orch-fix-defect / orch-refine-code / orch-build-mvp
- 7 个 Phase：Intake → Research → Plan → Scaffold → Implement → Review → Commit
- 角色→ECC Agent 内部映射表
- ECC 不可用时的回退策略

### 解决的问题

| v0.5.0 问题 | v0.6.0 解决方案 |
|------------|---------------|
| 技能发现不可靠 | 不再扫描——直接硬编码 ECC agent 映射 |
| 角色 prompt 手写 | 角色的"怎么思考"委托给 ECC agent |
| ECC 定位尴尬 | ECC 变成下层执行引擎，crewkit 是上层调度 |

### 仍然存在的问题

| 问题 | 表现 |
|------|------|
| **文档历史残留** | `docs/pm/from-ba/2026-07-10-done.md`、`2026-07-12-done.md`……同一需求多份文件，没有"当前版本" |
| **更新无力感** | 需求变更时，LLM 要遍历目录、读多份文件全文、自行判断哪个最新——判断成本比实际修改还高 |
| **工具约束靠文字** | PM 写"不要写业务代码"——但这只是一句话，Agent 完全可以忽略 |

---

## v0.7.0 — Plugin 化 + 文档模型重构

### 背景与动机

v0.6.0 解决了"怎么思考"的问题（委托给 ECC），但两个深层问题暴露出来：

**问题 1：文档管理失控**

每个 Worker 完成都创建 `docs/pm/from-<role>/<date>-done.md`。一个 L 级功能 5 个 Worker × 可能 3 轮迭代 = 15 个通知文件。没有 INDEX 能告诉 PM "这个功能有哪些文档、各自什么状态"。

**问题 2：角色边界无法强制执行**

"你是 Architect，不要写业务代码"——这是 prompt 里的文字建议。但 Agent 有全部工具权限，随时可以越界。Skill 机制无法约束工具权限。

v0.7.0 的核心洞察：**Skill 验证了流程可行。Plugin 让流程有真正的工具权限约束和命令可发现性。**

### 两个支柱

#### 支柱 1：文档模型重构

```
Before (v0.6.0):                         After (v0.7.0):
docs/                                    docs/
├── ba/audit-log.md                      ├── INDEX.md          ← 新增：文档注册表
├── architect/admin-panel.md             ├── ba/audit-log.md    ← 带 Header
├── pm/                                  ├── architect/admin-panel.md
│   ├── from-ba/2026-07-10-done.md       ├── ux/audit-log-journey.md
│   ├── from-ba/2026-07-12-done.md       ├── coder/audit-log.md
│   ├── from-architect/...               ├── tester/audit-log.md
│   └── ... (15+ 文件)                    └── pm/from-review/    ← 仅保留审计
```

每个产物文档顶部加入结构化 Header：

```markdown
<!--
@doc: ba
@feature: audit-log
@module: admin-panel
@status: active
@since: 2026-07-10
@updated: 2026-07-12
@summary: 管理员查看操作日志，按时间/用户/IP筛选，导出CSV
@deps: docs/architect/admin-panel.md
-->
```

**LLM 判断成本从"读 200 行全文"降到"读 5 行 Header"。INDEX 让 PM 一次查询了解全貌。**

#### 支柱 2：Plugin 升级

```
v0.6.0 (Skill):                          v0.7.0 (Plugin):
PM dispatch: "你是 Architect..."          PM dispatch: subagent_type: "architect"
Worker 工具: 全部可用（靠文字约束）        Worker 工具: [Read, Grep, Glob, Bash, Web]
命令: 文本匹配 "/crewkit:init"            命令: 真实 slash command，可发现、可补全
安装: git clone                          安装: npm install -g crewkit
```

5 个 Agent 的工具权限约束：

| Agent | 工具 | 设计意图 |
|-------|------|---------|
| BA | Read, Grep, Glob, Write | 能读代码和文档，能写需求文档，但不能执行代码 |
| Architect | Read, Grep, Glob, Bash, WebSearch, WebFetch | 能查资料和读代码，能跑调研命令，不能写业务代码 |
| UX | Read, Grep, Glob, Write, Bash | 能写原型 HTML，能跑浏览器，不能改后端 |
| Coder | Read, Grep, Glob, Write, Edit, Bash | 全权限——但要走 TDD 流程 |
| Tester | Read, Grep, Glob, Write, Edit, Bash | 能写和跑测试，不能修 bug（只能报） |

### 解决的三个版本累积问题

| 版本 | 核心问题 | 解决方案 |
|------|---------|---------|
| v0.5.0 | 技能怎么分配给角色 | v0.6.0 放弃动态发现，硬编码 ECC agent 映射 |
| v0.6.0 | 文档怎么管不乱 | v0.7.0 Header + INDEX + in-place 更新，Git 管理历史 |
| v0.6.0 | 角色边界怎么强制执行 | v0.7.0 Plugin Agent 工具权限隔离 |

---

## 当前架构（v0.7.0）

### 三层架构

```
┌──────────────────────────────────────────────────┐
│                  Supervisor (Human)               │
│         只在 Gate 0/1/2 三个检查点介入             │
└────────────────────┬─────────────────────────────┘
                     │ 描述需求
┌────────────────────▼─────────────────────────────┐
│              crewkit Plugin (调度层)               │
│                                                    │
│  SKILL.md              PM 调度手册                 │
│  agents/               5 个 Worker Agent 定义       │
│  commands/             6 个 slash commands         │
│  references/           规范文档 (7 份)              │
│  templates/            项目脚手架                   │
│                                                    │
│  职责: 判级 S/M/L、文档持久化、角色记忆隔离、       │
│        Human Gates、Worker 交接、质量门禁           │
└────────────────────┬─────────────────────────────┘
                     │ 内部 dispatch (subagent_type)
┌────────────────────▼─────────────────────────────┐
│              ECC Agents (执行层)                    │
│                                                    │
│  code-architect    → Architect 的"怎么思考"        │
│  planner           → Coder 的方案设计              │
│  tdd-guide         → Coder 的 RED-GREEN-REFACTOR  │
│  code-reviewer     → 置信度过滤的代码审查           │
│  e2e-runner        → Tester 的测试执行             │
│  security-reviewer → 安全路径自动触发              │
│                                                    │
│  职责: 角色执行方法论（对 Supervisor 透明）          │
└──────────────────────────────────────────────────┘
```

### 模块设计

#### 1. PM 调度核心（SKILL.md）

PM 的完整操作手册。定义判级标准（S/M/L）和 5 种操作类型、Worker 角色速查表、单角色 vs 多角色的取舍启发式、Quality Gates 和 Human Gates、6 个 slash commands、项目初始化流程。

#### 2. Agent 定义（agents/）

每个 Worker 是独立 Agent，拥有 YAML frontmatter（name, description, model, tools）、系统 prompt（角色身份、职责边界、工作流程、质量门禁、交付要求）、工具权限约束（由 Plugin 运行时强制执行）。

#### 3. 命令系统（commands/）

6 个真实 slash commands：`/crewkit:init`、`/crewkit:status`、`/crewkit:resume`、`/crewkit:review`、`/crewkit:skills`、`/crewkit:help`。每个含 YAML frontmatter + markdown 指令。

#### 4. 文档模型（references/doc-model.md）

- **Header 规范**：每个产物文档顶部的结构化元数据，LLM 读 5 行即可判断
- **INDEX.md**：跨文档注册表，Active / Draft / Archived / Module Index 四区
- **in-place 更新**：一个功能一份文档，Git 管理历史，不创建版本后缀文件
- **消除 from-*/**：Worker 完成通知由 Header @updated + current-state 状态变更替代

#### 5. 参考规范（references/）

7 份规范文档：ecc-integration.md（ECC 桥接）、doc-model.md（文档模型）、workflow.md（流程调度）、workers.md（Worker 定义 + Dispatch 协议）、gates.md（质量门禁）、memory.md（记忆系统）、collaboration.md（协作规则）。

#### 6. 项目脚手架（templates/）

`/crewkit:init` 复制到用户项目：CLAUDE.md（<2KB 项目简介）、INDEX.md（空文档注册表）、5 个角色 TEMPLATE（带 Header）、记忆模板（带 @see 示例）、ADR 模板。

---

## 三版本对比总表

| 维度 | v0.5.0 | v0.6.0 | v0.7.0 |
|------|--------|--------|--------|
| **形态** | Skill | Skill | **Plugin** |
| **角色执行** | PM 手写 5 段式 prompt | 委托给 ECC agents | ECC agents + crewkit Agent 工具权限约束 |
| **技能来源** | Superpowers（动态发现） | ECC agents（硬编码映射） | ECC agents（硬编码映射） |
| **命令** | 文本匹配 | 文本匹配 | **真实 slash commands** |
| **文档模型** | from-*/ 每次新建文件 | from-*/ 每次新建文件 | **Header + INDEX + in-place 更新** |
| **文档历史** | 文件系统日期前缀 | 文件系统日期前缀 | **Git** |
| **LLM 查文档成本** | 遍历目录 + 读全文 | 遍历目录 + 读全文 | **读 INDEX + 读 Header (5行)** |
| **工具约束** | 文字 prompt | 文字 prompt | **Agent tools 字段强制执行** |
| **ECC 关系** | 冲突方 | 执行引擎 | 执行引擎 |
| **安装** | git clone | git clone | **npm + git clone** |
| **Human Gates** | 2 个 | 3 个 | 3 个 |
| **操作类型** | 无（统一流程） | 5 种 ECC operation | 5 种 ECC operation |
| **L 级规划** | PM 手动 | ECC blueprint | ECC blueprint |

---

## 设计原则（贯穿三版本）

1. **PM 是调度者，不是执行者。** 判级、dispatch、gate-check——但不写代码。
2. **文档驱动交接。** Worker 之间不直接对话，通过结构化文档通信。
3. **角色隔离。** 每个 Worker 只看自己角色的上下文，有自己的记忆文件。
4. **Human at gates only。** Supervisor 只在 Gate 0/1/2 介入。
5. **插件化是手段，流程正确是目的。** Plugin 的 agents/commands 是为流程服务的。
