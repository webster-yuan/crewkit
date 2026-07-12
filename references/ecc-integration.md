# ECC Integration — crewkit ↔ ECC Bridge

> **本文档是 PM 的内部参考。Supervisor（用户）不需要阅读或了解 ECC。**
> crewkit 是 ECC 编排引擎的文档持久化包装层：
> crewkit 定义"产出放哪里、记忆怎么存、Gate 在哪里"，
> ECC orch-pipeline 定义"什么阶段做什么、用什么 agent"。

---

## 架构分工

```
Supervisor 需求进入
        │
   ┌────▼──────────────────────────────┐
   │  crewkit (文档 + 记忆 + Gate 层)    │
   │  • 产出路径 (docs/ba/, docs/...)    │
   │  • 记忆持久化 (memory/roles/)       │
   │  • Human Gates (Gate 0/1/2)        │
   │  • Worker 间交接规则               │
   └────────┬───────────────────────────┘
            │ 透明 dispatch
   ┌────────▼───────────────────────────┐
   │  ECC orch-pipeline (编排引擎)       │
   │  • 判级 (trivial/small/std/large)   │
   │  • Phase 0-6 流水线                 │
   │  • Agent 调度 (code-architect, ...) │
   │  • Security trigger                │
   └────────┬───────────────────────────┘
            │
   ┌────────▼───────────────────────────┐
   │  ECC Agents (执行引擎)              │
   │  code-architect / tdd-guide / ...  │
   │  planner / code-reviewer / ...     │
   │  e2e-runner / security-reviewer    │
   └────────────────────────────────────┘

对 Supervisor 来说，只看到 crewkit 的 Gate 和文档。ECC 完全透明。
```

---

## 判级标准 (Size Classification)

> 来源：ECC orch-pipeline Step 0。由 ECC 引擎自动判定，crewkit 映射到 S/M/L。

| ECC 级 | crewkit 级 | 文件数 | 新依赖/契约 | 设计模糊度 |
|--------|-----------|--------|------------|-----------|
| trivial / small | **S** | 1-2 文件 | 无 | 无 |
| standard | **M** | 2-5 文件 | 可能有新内部模块 | 有 1 个选择 |
| large | **L** | 多文件/跨模块 | 新外部依赖/公共 API | 多个开放问题 |

**安全敏感强制升级**（来自 ECC security trigger）：
触及 auth / 用户输入 / DB / 文件系统 / 外部 API / Crypto / 密钥 → 至少 M 级。

---

## 操作类型 (Operation Types)

> 来源：ECC orch-pipeline 的 5 种操作。crewkit 根据 Supervisor 需求自动选择。

| crewkit 场景 | ECC Operation | 触发的 Phase | 特点 |
|-------------|---------------|-------------|------|
| 新增功能 | **orch-add-feature** | 0→1→2→4→5→6 | net-new capability |
| 修改行为 | **orch-change-feature** | 0→(1)→2→4→5→6 | 行为正确但想改成另一种 |
| 修复 Bug | **orch-fix-defect** | 0→(2)→4→5→6 | 先写失败测试再修 |
| 重构 | **orch-refine-code** | 0→2→4→5→6 | 行为不变、结构变 |
| 从 spec 构建 MVP | **orch-build-mvp** | 0→1→2→3→4→5→6 | 全流程含 scaffold |

---

## ECC orch-pipeline Phase 定义

> 来源：ECC orch-pipeline。这是 ECC 的编排引擎，crewkit 不重复定义。

| Phase | 名称 | 做什么 | 用的 ECC Agent |
|-------|------|--------|---------------|
| **0** | Intake | 理解需求，重新陈述 | `code-explorer` |
| **1** | Research | 技术调研（gh search → Context7 → 包注册表 → Exa） | `code-explorer` |
| **2** | Plan | 方案设计 + task_list | `planner`（回退: `architect`, `code-architect`） |
| **3** | Scaffold | MVP 首条端到端切片搭建（仅 orch-build-mvp） | `planner` + TDD |
| **4** | Implement | TDD 实现（RED→GREEN→REFACTOR） | `tdd-guide`（回退: `build-error-resolver`） |
| **5** | Review | 代码审查 + 安全审查（按需） | `code-reviewer` + `security-reviewer` |
| **6** | Commit | Conventional commits（feat:/fix:/refactor:） | PM |

**crewkit 在 Phase 之上的增值**：
- Phase 2 完成后 → [Gate 1] Supervisor 确认方案
- Phase 5 完成后 → crewkit MUST 门禁检查（来自 gates.md）
- Phase 6 完成后 → [Gate 2] Supervisor 最终验收
- 每个 Phase 产出自动写入对应的 `docs/` 路径（带 Header，见 doc-model.md）
- 每个 Phase 完成后自动更新 `memory/roles/<role>.memory.md`（每条标注 @see）
- PM 每次 Worker 完成后更新 `docs/INDEX.md`

---

## L 级自动规划: blueprint 集成

> 来源：ECC blueprint skill。当需求是 L 级时，不需要 PM 手动判断"拉谁、什么顺序"。

```
L 级触发:
  1. PM 向 Supervisor 确认范围 [Gate 0]
  2. 调用 ECC blueprint: 输入目标 → 自动输出 step-by-step 计划
     - Research → Design → Draft → Review → Register
     - 自动检测依赖图 + 并行步骤
     - 每个 step 有自包含的 context brief（新 agent 可冷启动）
     - 对抗性审查（Opus 审查计划）
  3. 计划中的每个 step 自动映射到 crewkit 角色 + ECC Phase
  4. PM 逐 step dispatch — 每个 step 按上述 Phase 流程执行
  5. crewkit 负责: 文档路径、记忆更新、Gate 检查
```

blueprint 自动生成完整的 step 列表和依赖图，PM 按顺序 dispatch 即可。

---

## 角色 → ECC Agent 内部映射（对 Supervisor 透明）

> PM dispatch 时只说"派 Architect"，内部自动映射到 ECC agent。

| crewkit 角色 | 内部映射的 ECC Agent | 备注 |
|-------------|---------------------|------|
| **BA** | *(crewkit 内置)* | ECC 无对应，保留内置 prompt |
| **Architect** | `code-architect` → `architect` → `code-explorer` | 按 Phase 自动选择 |
| **UX** | *(crewkit 内置)* | ECC 无对应，保留内置 prompt |
| **Coder** | Phase 2: `planner` / Phase 4: `tdd-guide` / Phase 5: `code-reviewer` + 语言 reviewer | 按 Phase 自动选择 |
| **Tester** | `e2e-runner` + `security-reviewer`(安全路径) | 安全路径自动触发 |

---

## Worker 状态追踪 (来自 ECC team-agent-orchestration)

> 来源：ECC team-agent-orchestration Agent Kanban。crewkit 的 `current-state.md` 增加状态列。

每个 Worker 在 `memory/session/current-state.md` 中追踪以下状态：

| 状态 | 含义 | 何时进入 |
|------|------|---------|
| backlog | 候选工作项，尚未成形 | 需求进入但未判级 |
| ready | 已成形，可分配 | PM 判级后 |
| running | Worker 正在执行 | dispatch 后 |
| review | 工作完成，待审核 | Worker 产出完成，PM 做门禁检查 |
| blocked | 需要外部输入或门禁失败 | 打回 / 等待 Supervisor |
| merged | 已合并到主线 | Gate 2 通过 |
| archived | 不再相关 | 需求取消或合并 |

---

## Human Gates（人力检查点）

> 来源：ECC orch-pipeline 的 2-gate 模型 + crewkit 判级确认点。

| Gate | 时机 | 作用 | 对 Supervisor 可见 |
|------|------|------|-------------------|
| **Gate 0** | PM 判级后 | 确认范围和级别 | ✅ Supervisor 可覆盖判级 |
| **Gate 1** | Plan 阶段完成后 (M/L) | 确认方案/需求方向 | ✅ Supervisor 确认后推实现 |
| **Gate 2** | 交付前 | 最终验收 | ✅ Supervisor 确认交付 |

Gate 之间流程自动推进，不中断。只在 Gate 点等待 Supervisor 决策。

---

## ECC Agent 不可用时的回退

当用户环境没有安装 ECC 时，crewkit 内部降级:

| 缺失的 ECC 组件 | 回退方案 |
|----------------|---------|
| orch-pipeline | PM 使用 crewkit 内置的 S/M/L 流程（workers.md 回退模板） |
| `code-architect` | crewkit 内置 Architect prompt |
| `planner` | Architect 角色兼任方案设计 |
| `tdd-guide` | Coder 按 RED-GREEN-REFACTOR 通用流程 |
| `code-reviewer` | Coder 自检清单 + PM 审查 |
| `e2e-runner` | Tester 按通用测试流程 |
| `security-reviewer` | PM 检查 security checklist |
| blueprint | PM 手动判断角色序列 |

**PM 首次 `/crewkit:init` 时**：静默检测 ECC 是否安装。缺失时提示 Supervisor "建议安装 ECC 以获得更好的执行质量"，但不阻塞使用。

---

## 不使用或保留观察的 ECC 概念

| ECC 概念 | 处理方式 |
|---------|---------|
| commands/ (92 个) | ❌ 不整合 — ECC legacy 接口 |
| hooks/ (运行时 hook) | ❌ 不整合 — 依赖 Claude Code hook 机制 |
| rules/ (语言规范) | ❌ 不整合 — 内容由 ECC agent 自带 |
| contexts/ (模式切换) | ❌ 不整合 — crewkit 角色隔离已实现 |
| agent.yaml | ❌ 不整合 — ECC plugin manifest |
| Prompt Defense Baseline | ❌ 不整合 — 安全护栏与角色逻辑无关 |
| continuous-learning-v2 | 📋 观察 — instinct 机制可能增强角色记忆 |
| strategic-compact | 📋 观察 — 长期会话上下文管理 |
