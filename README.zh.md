# crewkit — 多角色 Agent 协作开发框架

> 一个 Claude Code skill，将传统单人 Agent 的"一条龙"拆解为 **Supervisor + PM + 5 个专职 Worker** 的协作流水线。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-6C4DFF)](https://claude.ai/code)

---

## 🧭 什么时候用 crewkit

crewkit 适用于**功能开发和架构变更**——那些"把需求搞对"比"把代码写快"更重要的场景。一行修复、配置调整之类的小改动，跳过即可——不需要 PM 流水线。

crewkit 内部委托 ECC agents（code-architect、tdd-guide、code-reviewer、e2e-runner、security-reviewer）执行角色。你透明获得经过大量测试的执行质量。

完整架构见 [crewkit 在 Agent 生态系统中的定位](#crewkit-在-agent-生态系统中的定位)。
## 为什么是 SKILL 而不是 CLAUDE.md

### 按需加载，不常驻上下文

如果把 crewkit 完整流程（角色定义、Quality Gates、Dispatch Protocol、Anti-Deadlock 等）全塞进项目根目录 `CLAUDE.md`，每次会话自动注入 6,000+ tokens 的流程文档。

排查一个 API 报错时，这些用不上。但 LLM 每轮都得先读完。

SKILL 模式：
- `CLAUDE.md` 只放 2KB 的项目简介 + 一句话「开发走 crewkit 流程」
- 用户说「实现一个新功能」→ LLM 识别 → 加载 crewkit SKILL → 完整的 PM 流水线
- 用户说「排查 405 错误」→ 不加载 crewkit → 6,000 tokens 省了

### 跨项目复用

SKILL 装在 `~/.claude/skills/` 或 `~/.hermes/skills/`，所有项目共享。不需要每个项目复制粘贴一份 25KB 的流程文档。

### 可组合

SKILL 不是孤立的。crewkit 可以和 `forensic-bisect`（排查时用）、`skill-scout`（派 Worker 前自动匹配技能）、`desktop-app-secrets`（Electron 安全）组合加载。CLAUDE.md 做不到按场景动态组合。

---

## 为什么用 crewkit

### 1. 角色分化，产出具体落地
单人开发时容易"想一步做一步"。crewkit 把开发拆成 PM/BA/Architect/UX/Coder/Tester 六个角色，每个角色产出独立文档——需求澄清、架构方案、交互设计、测试用例——不再是"代码写了就行"。

### 2. 文档成长链路
`docs/` + `memory/` 双目录驱动项目演进：
- `docs/ba/` → 需求澄清记录
- `docs/architect/` → 技术方案 + 候选方案对比
- `docs/tester/` → 用例矩阵 + 回归清单
- `memory/roles/` → 每个角色跨会话积累经验
新成员接手时不再是"看代码猜业务"，而是"读文档理解设计"。

### 3. 快照式会话启动
每个新会话，PM 先检查 `docs/pm/from-*/`（Worker 完成通知）+ `memory/session/current-state.md`。三行状态表代替半小时代码扫描，进来就知道"上次做到哪了、这棒该谁接"。

### 4. 防猜修机制
Coder 必须有 Architect 方案才能动手，Tester 必须有 UX 交互文档才能写用例。Quality Gates 强制先想清楚再写代码——堵死了单人开发最大的坑：看到 bug 直接改、看到需求直接写。

### 5. 上下文预算管理
每个 Worker 只看自己那段——BA 看需求、Architect 看接口边界、Coder 看方案输出。不会出现"一个会话塞 50KB 上下文然后 LLM 注意力涣散"的问题。DeepSeek v4-pro 这种无 prompt caching 的模型尤其受益。

### 6. 强制结构化思维
crewkit 本质是一场思维体操。BA 阶段逼你问"用户到底要什么"，Architect 阶段逼你列"至少两个候选方案"，Tester 阶段逼你写"失败场景+边界条件"。没有这个框架，大多数人会跳过这些，直奔代码。

### 7. 决策审计链
两周后回来看 `docs/architect/`，能知道"为什么选方案 B 而不是 A"——方案对比矩阵、候选优缺点、推荐理由都在。不只是知道"选了 B"，而是记得"当时的权衡是什么"。

### 8. 委派安全网
Dispatch Protocol 的五段式 prompt（身份 + 输入 + 产出 + 纪律 + 交付）是防静默失败的保险。子 Agent 不能提问、不能读记忆——prompt 稍有遗漏就产出报废。这个模板确保每个 Worker 得到完整的任务上下文。

### 9. 结构化文档 > 自动压缩摘要

Claude Code 在上下文接近 200K token 时会自动压缩——把早期对话总结成一段话。摘要保留了「做了什么」，但丢了「为什么这么做」：微决策、被排除的方案、边界推理全没了。

crewkit 的文档链在压缩触发之前就**主动产出结构化记录**：

| | Claude Code 自动压缩 | crewkit 文档链 |
|---|---|---|
| 触发时机 | 被动触发（逼近上限） | 主动产出（每阶段结束时） |
| 保留什么 | 简短结论摘要 | 方案对比矩阵、优缺点、推荐理由、MUST 门禁结果 |
| 丢失什么 | 被排除的方案、微决策 | 强制要求保留（Architect 必须列 ≥2 个候选方案） |
| 可恢复性 | 丢失的推理无法回放 | 完整文档链——读 `docs/architect/` 就能看到每个决策 |

对于会触发自动压缩的 L 级任务，crewkit 的文档是「我们选了方案 B，因为排除了 A（>10K 用户时太慢）和 C（团队不熟悉）」和「我们选了方案 B」之间的差距。后一句话三天后可能导致错误决策。

---

## 已知局限

### 角色权重冲突：crewkit vs Claude Code 内置代理

crewkit 的角色定义在 **Skill 层（提示词层）**，Claude Code 的内置代理（如 `code-explorer`、`plan-agent`）在**基础设施层**。两层之间没有权重声明机制。

```
crewkit:  PM 派 Architect 做技术调研
             ↓ 冲突
Claude Code: 自动触发 code-explorer 搜索代码
```

**表现**：Architect 阶段可能被 code-explorer 绕过 PM 直接介入，两个角色做同一件事，甚至产出不一致。

**为什么修不了**：
- **软约束**（prompt 声明、CLAUDE.md 规则）→ 只是建议，无技术约束力
- **硬约束**（关闭自动子代理）→ 弱化了 Claude Code 的核心能力

这是一个 Skill 层的根本局限：crewkit 只能**建议** Claude 怎么做，不能**阻止** Claude Code 的运行时行为。

**当前建议**：PM 在 Worker 完成后做 gate-check 时，额外检查「是否有内置代理干扰」。若有，在 Worker 的 memory 中记录。

---

## crewkit 在 Agent 生态系统中的定位

### crewkit + ECC 如何协作（v0.6.0+）

crewkit v0.6.0 在架构层面集成了 ECC：

```
crewkit (编排 + 文档持久化)
  ├── PM 判级、Gate 控制、记忆管理
  ├── 文档路径 + 章节模板（docs/ba/, docs/architect/...）
  └── 内部委托角色执行
         ↓
ECC agents (角色执行引擎)
  ├── code-architect → Architect 角色的"怎么思考"
  ├── tdd-guide     → Coder 的 RED-GREEN-REFACTOR
  ├── code-reviewer → 置信度过滤的代码审查
  ├── e2e-runner    → Tester 的测试执行
  └── security-reviewer → 安全路径自动触发
```

**crewkit 不手写角色 prompt** — 角色的"怎么思考"完全由 ECC agents 提供。
crewkit 专注差异化价值：文档持久化、角色隔离记忆、Human Gate 流程控制。

### 架构决策：为什么这样设计

| 设计决策 | 说明 |
|---|---|
| **角色执行引擎** | ECC agents（code-architect、tdd-guide、code-reviewer、e2e-runner、security-reviewer）— 经过大量社区测试 |
| **编排逻辑** | ECC orch-pipeline Phase 0-6 + 5 种 operation type（add/change/fix/refactor/mvp）|
| **日程规划** | L 级需求自动调用 ECC blueprint 生成 step 计划 + 依赖图 |
| **crewkit 增值** | 文档持久化（路径 + 章节模板）+ 角色隔离记忆 + Human Gates + 质量门禁 |
| **用户体验** | 只需用 crewkit，ECC 内部透明运行 — 无感知 |

### ECC vs crewkit：两个不同层级

| | ECC | crewkit |
|---|---|---|
| **是什么** | Agent 工具集（agents + skills + hooks） | 编排协议（PM dispatch + 文档链 + 记忆） |
| **解决的问题** | Agent 执行质量（怎么写好代码） | 流程正确性（怎么不做错需求） |
| **机制** | 安全护栏 + 专业 agents | 流程纪律 + 文档驱动交接 |
| **比喻** | 引擎 — 提供动力 | 导航 — 决定路线 |
| **v0.6.0 关系** | 被 crewkit 内部调用 | 调用 ECC agents 作为执行引擎 |

**ECC 和 crewkit 不再是二选一。crewkit 是上层，ECC 是下层。用 crewkit 就自动用了 ECC。**

### 使用场景速查

| 场景 | 推荐方案 | 原因 |
|------|---------|------|
| S 级（Bug fix、配置调整） | **只用 ECC** | 不需要流程纪律 |
| 日常小改动 | **只用 ECC** | 轻量，不引入调度开销 |
| M 级（新功能、需求明确） | **crewkit** 或 **单会话** | 视上下文能否装下，优先单会话 |
| L 级（新模块、架构重构） | **crewkit** | 需要文档链、跨会话、审计 |
| 任何用 crewkit 的场景 | **ECC agents 内部运行** | 透明 — 你不需要配置任何东西 |

### 一句话总结

> **ECC 是引擎 — crewkit 是导航。你不用二选一，你同时用两个开车。**

## 安装

```bash
git clone https://github.com/YOUR_USERNAME/crewkit.git
cd crewkit
bash install.sh        # macOS / Linux / WSL
# 或
.\install.ps1          # Windows PowerShell
```

安装到 `~/.claude/skills/crewkit/` 后即可在任何项目中使用。

## 快速开始

**1. 在项目中初始化 crewkit：**

在 Claude Code 会话中输入：

```
/crewkit:init
```

这会在项目根目录创建 `docs/`、`memory/` 和 `CLAUDE.md` 模板。

**2. 描述你的需求：**

```
我想给后台加一个操作日志功能
```

Claude 会自动以 **PM** 角色判断变更级别（S/M/L），按需调动 BA、Architect、UX、Coder、Tester。

**3. 你只需在两个节点确认：** 需求文档确认 + 最终验收。中间全部由 PM 自动调度。

---

## 为什么传统单人 Agent 效率低

把需求到交付全压在一个 Agent 身上，会触发 6 个系统性问题：

| 问题 | 根因 | 表现 |
|------|------|------|
| **上下文过载** | 一个会话塞进需求→架构→编码→测试的全部上下文 | 越往后 LLM 推理质量越差，丢失早期细节 |
| **角色混淆** | 同一 Agent 一会儿想架构、一会儿写代码、一会儿测功能 | 角色切换时丢失思维深度，架构决策和编码实现互相污染 |
| **无机构记忆** | 每次新会话从零开始 | 上次调研过的技术约束、踩过的坑全部丢失，重复踩 |
| **长链衰减** | 从需求到测试几千 token 的推理链 | 链条末端的决策质量远低于开端，测试往往形式化 |
| **自查盲区** | 同一个人（Agent）审自己的方案 | 架构问题、边界遗漏很难自检，需要外部视角 |
| **人类瓶颈** | 要么人类盯全程（累），要么完全不盯（失控） | 两个极端之间缺少结构化的人类介入点 |

### 根本原因

**LLM 在长上下文、多角色混合场景下的注意力衰减。** 单个 Agent 在从需求到交付的链条上，每往前推进一步，上下文就膨胀一轮。到了链条后端（编码、测试），Agent 脑子里的"需求原意"已经被前面的推理层层包裹，很容易走偏。

---

## crewkit 怎么解决

### 核心思路：分而治之

```
传统模式:                         crewkit 模式:

单个 Agent                        Supervisor (Human)
  │                                  │
  ├── 理解需求 (模糊)                PM (编排中枢)
  ├── 想架构 (拍脑袋)                │
  ├── 写代码 (边写边改)              ├── BA        → 需求文档    [聚焦: 澄清+边界]
  └── 测一下 (走形式)                ├── Architect → 架构文档    [聚焦: 技术+可行]
                                     ├── UX        → 交互文档    [聚焦: 流转+状态]
                                     ├── Coder     → 代码        [聚焦: 方案→实现]
                                     └── Tester    → 测试报告    [聚焦: 独立验证]
```

**每个 Worker 只处理自己角色范围内的上下文。** BA 不需要知道技术方案，Coder 不需要重新理解需求——他读 BA 的结构化文档。

### 四个核心机制

#### 1. 文档即接口 — 用结构化产出替代原始上下文传递

Worker 之间不传递会话历史，只传递**结构化文档**。一个 500 行的架构文档，是对 Architect 几千行思考链的压缩蒸馏。

```
需求原文 (自然语言, 模糊)
    → BA 文档 (结构化的需求规格, ~200行)
    → Architect 文档 (候选方案+接口定义, ~300行)
    → UX 文档 (状态矩阵+流转图, ~200行)
    → Coder 方案 (改动范围+步骤, ~150行)
    → 代码
    → Tester 报告 (用例矩阵, ~150行)
```

每一步都在**提炼和结构化**，而不是简单地把原始上下文往后堆。

#### 2. 角色隔离 — 每个 Worker 有独立的记忆和上下文边界

| 隔离维度 | 机制 |
|---------|------|
| **Prompt 隔离** | 每个 Worker 启动时注入角色专属 prompt，定义职责边界和行为约束 |
| **记忆隔离** | 每个 Worker 有独立的 `memory/roles/<role>.memory.md`，只积累自己领域的知识 |
| **上下文隔离** | Worker 只读自己的必读文档（≤2 份），不被其他角色的噪音干扰 |
| **纪律隔离** | "不越界" — Architect 不设计 UI，UX 不决定数据模型，Coder 不做设计决策 |

#### 3. 质量门禁 — 每个交接点有 MUST checklist

每个角色交接处设质量门禁，由一个**不是产出者**的角色执行。Architect 审核 Coder 方案，Tester 独立验证 Coder 代码——交叉审查天然覆盖自查盲区。

#### 4. 跨会话记忆 — 角色知识持续积累

每个 Worker 完成任务后追加更新自己的记忆文件，下次 PM 派发同一角色时自动注入。知识不随会话结束而丢失。

---

## 流程设计：三级分流

```
Supervisor 提需求
    │
    ▼
PM 判级 (不改接口/数据模型/流转 → S 级)
    │
    ├── S 级 (Bug fix、文案微调)
    │     PM → Coder 直接改 → PM 自测 (同会话内)
    │
    ├── M 级 (现有模块加功能)
    │     PM 按需拉 1-2 个角色 → Coder → Tester (2-3 会话)
    │
    └── L 级 (全新模块、架构变更)
          完整 7 阶段流水线: BA → Architect∥UX → Coder+Tester
```

**小改动不惊动全员**，只有大变更才拉满火力。

---

## 项目结构

```
crewkit/                              # ← 这个 repo (skill 源码)
├── SKILL.md                          # Skill 定义 (Claude Code 入口)
├── README.md                         # 本文件
├── install.sh / install.ps1          # 安装脚本
├── templates/                        # 项目脚手架 (复制到用户项目)
│   ├── CLAUDE.md                     #   PM 协议参考
│   ├── docs/                         #   各角色产出模板
│   │   ├── ba/                       #     BA: 需求文档 + 原型
│   │   ├── architect/                #     Architect: 架构设计 + 调研 + 审核
│   │   ├── ux/                       #     UX: 用户交互文档
│   │   ├── coder/                    #     Coder: 实现方案 + 调试记录
│   │   ├── tester/                   #     Tester: 测试报告 + E2E
│   │   ├── pm/                       #     PM: 调度协议 + 质量门禁 + 收件箱
│   │   └── roles/                    #     技术角色定义 (前端/后端/数据/...)
│   └── memory/                       #   跨会话角色记忆系统
│       ├── roles/                    #     每个 Worker 的知识积累
│       ├── session/current-state.md  #     会话状态恢复
│       └── decisions/                #     架构决策记录 (ADR)
├── LICENSE                           # MIT
└── .gitignore
```

---

## 适配任意技术栈

crewkit 是**方法论层**的 skill，不绑定语言和框架：

- 前端项目？给 UX + Coder 注入 `frontend-patterns` skill
- 后端项目？给 Architect 注入 `api-design` + `database-reviewer`
- 全栈项目？按模块拆，UI 走 M 级 (UX→Coder)，API 走 M 级 (Architect→Coder)
- 非软件项目（研究报告、内容生产）？保留 BA + PM + Tester，角色换成对应领域

核心不变的是：**分角色、文档接口、质量门禁、跨会话记忆**。

---

## crewkit 与 CrewAI / 多 Agent SDK 的区别

经常有人把 crewkit 跟 **CrewAI**（最主流的 Python 多 Agent 框架）做对比。它们解决的是不同问题：

| | **CrewAI** | **crewkit** |
|---|-----------|------------|
| **本质** | Python SDK — 写代码定义 Agent | Claude Code skill — 用自然语言驱动 |
| **上手** | `pip install` + 写 Python/YAML | `/crewkit:init` 然后描述需求 |
| **Agent 通信** | Python 内存对象传递 | 结构化 markdown 文档（可追溯、可审计） |
| **上下文控制** | 无内置限制 | ≤2 必读文档（防止注意力衰减） |
| **质量控制** | 无内置门禁 | 每阶段 MUST checklist，交叉审核 |
| **人的角色** | 可选钩子 | **结构支点** — Supervisor 是整个流程的轴心 |
| **跨会话记忆** | 任务级 | 文件持久化角色记忆，跨会话累积 |
| **任务分流** | 所有任务走相同流程 | S/M/L 三级分流 — 小改不动全员 |
| **适合** | 构建基于 Agent 的应用 | 用 Agent 团队管理开发流程 |

**CrewAI 是构建 Agent 应用的库，crewkit 是管理 Agent 开发团队的协议。** 二者互补 — 可以用 crewkit 来管理一个基于 CrewAI 的应用开发流程。

---

## 为什么是 "Supervisor" 而不是 "甲方" 或 "组长"

有人会疑惑：*"我是不是变成甲方了？我以前是开发者啊。"*

你既不是甲方也不是组长。**Supervisor 是一个独立角色**：

- 不是 **甲方** — 这是你自己的项目，不是在委外
- 不是 **组长** — 你不管理人也不写代码
- 你是 **决策者 + 质检员** — 你定方向（确认 BA 文档）、验成果（最终验收），中间信任 PM

深度没有消失，只是转移了：从*执行深度*（我知道怎么实现）变成了*体系深度*（我设计了一套让 Agent 不跑偏的协议）。

---

## 贡献

欢迎提 Issue 和 PR。

```bash
git clone https://github.com/YOUR_USERNAME/crewkit.git
cd crewkit
# SKILL.md 是主文件，templates/ 是脚手架
```

## 版本历史

| 版本 | 初始化 | 用时 | 说明 |
|------|--------|------|------|
| **v0.6.0** | Fast+ | <1s | ECC Integration — 角色执行委托给 ECC agents（code-architect、tdd-guide、code-reviewer、e2e-runner、security-reviewer） |
| **v0.5.0** | Fast+ | <1s | 生态定位 + `/crewkit:review` 审计命令 + 使用指南 |
| **v0.4.0** | Fast+ | <1s | 命令（status/resume/help）、自动检测、skill 检查、版本追踪 |
| **v0.3.0** | Fast | <1s | 仅目录结构 + 2 个核心文件 |
| **v0.2.0** | Standard | ~6s | 完整模板 + 参考文档（35 个文件） |
| **v0.1.0** | Full | ~15s | 完整复制含记忆模板 |

## License

MIT — 详见 [LICENSE](LICENSE)
