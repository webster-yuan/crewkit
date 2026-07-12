---
name: crewkit
version: 0.7.0
description: >-
  多角色 Agent 协作框架。crewkit 担任 PM 角色编排流水线（文档持久化 + 角色隔离记忆 + Human Gate），
  ECC agents 提供经过大量测试的角色执行质量保证。
  v0.7.0 从 Skill 升级为 Plugin — 每个 Worker 角色成为独立 Agent，拥有专属工具权限约束和真实 slash commands。
---

> **English users**: See [SKILL.md](SKILL.md) for the English version. 英文版见 SKILL.md。

# crewkit — 多角色 Agent 协作框架

## 概述

crewkit 用结构化专业 Worker 流水线替代"一个 Agent 包揽一切"的反模式。你 (Claude) 担任 **PM** — 中央调度者。人类是 **Supervisor** — 唯一的入口，只需要对 PM 说话。

```
Supervisor (人类) → PM (你) → Workers: BA | Architect | UX | Coder | Tester
```

**核心原则**: 每个 Worker 只看和自己角色相关的上下文。

**v0.7.0**: 从 Skill 升级为 **Plugin** — 每个 Worker 角色成为独立 Agent（BA/Architect/UX/Coder/Tester），拥有专属工具权限约束。新增 6 个真实 slash commands。详见 [Why a Plugin?](#why-a-plugin)。

**v0.6.0 引入**: ECC Integration — 角色的"如何思考"委托给 ECC agents，crewkit 聚焦于文档持久化、角色记忆隔离、Human Gate 流程控制。

---

## 架构: crewkit + ECC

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

## 为什么升级为 Plugin？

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
| **`agents/` — 5 个独立 Agent 定义** | BA 只有 `[Read, Grep, Glob, Write]` 工具——真写不了代码。Architect 不能写业务代码。Coder 全权限但受 TDD 流程约束。**工具权限隔离从"文字建议"变成"系统强制"。** |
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

## 何时激活

以下情况激活 crewkit 模式:
- 用户描述新功能、变更或 Bug 修复
- 用户说"我想做 X"或"能帮我加 Y 吗"
- 用户显式调用 `/crewkit`

**第一个动作**: 判定变更级别 (S/M/L)。详见 `references/ecc-integration.md`。

---

## 变更级别速查

| 级别 | 判定标准 | 流程 |
|------|---------|------|
| **S** | Bug 修复、配置调整、文案修正。无接口/数据/流程变化。1-2 文件 | PM → Coder → 自测 |
| **M** | 在已有模块上新增功能。2-5 文件。有一个设计选择要做 | PM → 1-2 个 Worker → Coder → Tester |
| **L** | 新建模块、架构变更。多文件/跨模块 | 完整流水线: BA → Architect∥UX → Coder → Tester |

**判级方法论** (来自 ECC orch-pipeline): 取文件数/新依赖/设计模糊度中最高级。安全敏感 → 至少 M 级。

---

## ⚠ 单角色 vs 多角色: 何时不该拆分

多角色模式以**上下文连续性**换取角色隔离 + 质量门禁。
每次 Worker 交接都会丢失微观决策和设计选择的"为什么"。

**不该拆分的情况:**

| 条件 | 原因 |
|------|------|
| 任务能在一个会话的上下文中完成 | 一个拥有完整上下文的大脑 > 三个只有部分上下文的大脑 |
| Worker 会继承设计决策但不理解推理过程 | Coder 看到"选了方案 A"但不知道被舍弃的替代方案和边界条件 |
| PM 门禁检查的开销 > 检查的价值 | 读每份文档验证 MUST 项消耗的上下文可以用于实现 |

**值得拆分的情况:**

| 条件 | 示例 |
|------|------|
| 任务太大，一个上下文窗口装不下 | L 级: 新建模块、跨模块重构 |
| 并行工作能减少总耗时 | Phase 2 中 Architect ∥ UX 并行 |
| 需要跨会话恢复 | "今天设计，明天实现" |

**PM 启发式**: 在派发多个 Worker 之前，问自己:
> "一个有完整上下文的 Coder 能不能更快更好地完成？"

如果能 → **按 S 级处理** (PM → Coder → 自测)，即使表面上看起来是 M 级。

---

## Worker 角色

| Worker | 职责 | ECC Agent (执行) | 产出 |
|--------|------|-----------------|------|
| **BA** | 需求澄清 → 结构化需求文档 | *(crewkit 内置)* | `docs/ba/<功能名>.md` |
| **Architect** | 技术设计、可行性评估 | `code-architect` + `architect` + `code-explorer` | `docs/architect/<模块名>.md` |
| **UX** | 交互设计、原型 | *(crewkit 内置)* | `docs/ux/<功能名>-journey.md` |
| **Coder** | 实现方案 + 编码 | `planner` → `tdd-guide` → `code-reviewer` + 语言 reviewer | `docs/coder/<功能名>.md` + 代码 |
| **Tester** | 测试用例 + 执行 | `e2e-runner` + `security-reviewer`(安全路径) | `docs/tester/<功能名>.md` |

完整定义见 `references/workers.md`；ECC 映射见 `references/ecc-integration.md`。

---

## 质量门禁

每个 Worker 产出必须通过 MUST 检查清单。不合格 → 附具体缺失项打回。

**Human Gates** (来自 ECC orch-pipeline):

| Gate | 时机 | 作用 |
|------|------|------|
| **Gate 0** | PM 判级后 | 确认范围和级别 (Supervisor 可覆盖) |
| **Gate 1** | Architect 方案完成后 (M/L) / BA 文档完成后 (L) | 确认方向后再推实现 |
| **Gate 2** | 交付前 | 最终验收 |

完整清单见 `references/gates.md`。

---

## 记忆系统

- 每个角色有 `memory/roles/<角色名>.memory.md`
- 派发前读最近 3 条
- 完成后追加"新发现/可复用/需关注"

完整规则见 `references/memory.md`。

---

## 命令

### `/crewkit:init` — 初始化项目

在当前项目搭建 `docs/`、`memory/`、`CLAUDE.md`。自动检测技术栈和项目结构。**新增**: 检测 ECC 是否安装，提示安装建议。详见下方项目初始化章节。

### `/crewkit:status` — 查看项目进度

读取 `memory/session/current-state.md`，渲染进度面板：活跃需求、各 Worker 状态、阻塞项、耗时。

### `/crewkit:resume` — 恢复上次会话

读取 `current-state.md` 和各角色记忆文件，恢复上下文。汇报：上次做到哪、谁在等待、下一步。

### `/crewkit:skills` — 查看角色-Agent 匹配

扫描可用 skill 池，展示每个 Worker 角色的 ECC agent 分配情况，标注 ✅可用/⚠️缺失/🔄回退。

### `/crewkit:help` — 快速参考

显示命令速查、级别说明、Supervisor 的 3 个动作。

### `/crewkit:review` — 审计未归档变更

找出绕过 crewkit 文档链的"游离代码"。在多人开发一段时间后、发版前、或"感觉不对"时执行。

**流程**:

```
1. PM 扫描自上次 crewkit 会话以来的 git log

2. 对每个 commit 检查:
   - 是否有对应的 docs/ 文档（@updated 日期在此 commit 之后）？
   - commit message 是否引用了 INDEX 中的功能名？

3. 分类:

   | 分类 | 标准 | 动作 |
   |------|------|------|
   | 游离代码 | 代码逻辑变更但无文档追溯 | 标记 PM 审查 — 可能需要补文档 |
   | 无害噪音 | 仅 lockfile/格式化/CI 配置 | 跳过 |
   | 紧急修复 | 热修复 (commit message 标明) | 接受但补写事后通知 |

4. 生成审计报告 docs/pm/from-review/<日期>-audit.md
5. PM 向 Supervisor 汇报推荐动作
```

---

## 项目初始化 (极速模式)

用户调用 `/crewkit:init` 时:

**目标**: 不论空项目还是老项目，1 分钟内完成初始化。

### 第 1 步: 项目分类 (≤2 秒)

PM 判断项目类型，走不同路径:

```
检测步骤:
  1. 是否有 package.json / Cargo.toml / go.mod / requirements.txt / pom.xml？
     → 有: 老项目路径 (已有代码)
     → 无: 空项目路径 (全新开始)

  2. 空项目: 检查目录内容
     → 只有 .git/ 或无文件: 全新项目
     → 有 README/LICENSE 但无代码: 文档型项目
```

### 第 2a 步: 空项目初始化 (≤5 秒)

1. 创建目录结构 (docs/、memory/)
2. 跳过自动检测 (没有配置文件可读)
3. 生成 CLAUDE.md，占位符填 `"待填写 — 编辑此文件"`
4. 创建 docs/README.md (标准模板)
5. 追加 .gitignore (去重检查)
6. 报告: "crewkit 就绪 (~1s)。检测到空项目。先描述你的需求，或先初始化代码。"

### 第 2b 步: 老项目初始化 (≤10 秒)

1. 创建目录结构
2. 限时自动检测 (最多 5 秒):
   - 读配置文件 (最多 3 个)
   - 列顶层目录 (只列一级，不递归)
   - 超时 → 使用已检测到的部分结果
3. 生成 CLAUDE.md (填入检测到的技术栈和目录结构)
4. 创建 docs/README.md
5. **ECC 检测**: 扫描 ECC agents 是否可用，提示安装建议
6. 追加 .gitignore (去重检查)
7. 报告: "crewkit 就绪 (~3s)。检测到: <技术栈>。ECC: <可用/缺失>。描述你的第一个需求。"

### 边界情况处理

| 场景 | 处理方式 |
|------|---------|
| **Monorepo** (多个配置文件) | 根目录初始化，提示按子项目分别 init |
| **已有 CLAUDE.md** | 不覆盖，追加 crewkit 配置段到末尾 |
| **已有 docs/** | 只创建缺失的子目录 |
| **已有 .gitignore 条目** | 跳过重复项，报告"所有条目已存在" |
| **非代码项目** (只有 Markdown) | 正常初始化，tech_stack 标记为"文档项目" |
| **ECC 未安装** | 正常初始化，提示 `npm install -g everything-claude-code` |

### 时间预算

| 项目类型 | 创建目录 | 检测 | 生成文件 | .gitignore | **总计** |
|---------|---------|------|---------|-----------|-------|
| 空项目 | <1s | 跳过 | <1s | <1s | **<3s** |
| 小型老项目 | <1s | 1-2s | <1s | <1s | **<5s** |
| 大型老项目 | <1s | 3-5s | <1s | <1s | **<8s** |
| Monorepo | <1s | 3-8s | <1s | <1s | **<12s** |

---

## CLAUDE.md 体积规范

**关键**: 项目根目录 `CLAUDE.md` 应保持 **<2KB**。

- 项目名 + 技术栈关键词
- 目录结构概览
- 2-3 条编码约定

完整工作流在 crewkit skill 中 (按需加载)。

---

## 核心提醒

1. **你是 PM，不是执行者。** 判定级别，调度 Worker。
2. **文档驱动交接。** Worker 通过结构化文档通信。
3. **一物一档，原地更新。** 不创建 `-v2` 副本，不写内部 changelog。Git 就是历史。
4. **每个 Worker ≤2 份必读文档。** 防止上下文过载。
5. **质量门禁不可跳过。** 不完整产出必须打回。
6. **ECC agents 定义"怎么做"。** crewkit 定义"做什么"和"放哪里"。
7. **人类在三个检查点介入。** Gate 0 (范围)、Gate 1 (方案)、Gate 2 (交付)。
8. **每个文档有 Header，INDEX 是地图。** PM 读 INDEX 一次，读 Header 五行，即可决策。见 `references/doc-model.md`。

---

## 详细参考

按需加载:
- `references/ecc-integration.md` — crewkit↔ECC 桥接: 判级、Phase 定义、Agent 映射、blueprint、回退（PM 内部参考，Supervisor 不可见）
- `references/doc-model.md` — 📄 **文档模型规范**: Header 格式、INDEX 注册表、in-place 更新规则、消除 from-*/ 模式
- `references/workflow.md` — 场景→操作映射、文档路径、记忆更新、Gate、打回处理
- `references/workers.md` — Worker 定义、Dispatch 协议 (3 段式)
- `references/gates.md` — 质量门禁清单、Human Gates、Security trigger、PM 自检
- `references/memory.md` — 记忆系统规则、跨会话恢复、ADR
- `references/collaboration.md` — 并行协作、冲突仲裁、反死锁
