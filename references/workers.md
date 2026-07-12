# Worker 定义 + Dispatch 协议

> crewkit 的角色"如何思考"由 ECC agents 提供（内部映射，对 Supervisor 透明）。
> 本文档定义 crewkit 特有的部分：角色边界、产出规格、交付要求。
> 完整 ECC 映射见 [ecc-integration.md](ecc-integration.md)。
> **文档模型（Header/INDEX/in-place 更新）见 [doc-model.md](doc-model.md)。**

---

## 架构原则

```
PM 视角（对外）             内部实现（透明）
─────────────────         ─────────────────
派 Architect              加载 ECC code-architect agent
派 Coder                  加载 ECC tdd-guide / planner / code-reviewer
派 Tester                 加载 ECC e2e-runner / security-reviewer

PM 不需要说"用 ECC 的 code-architect"—
只说"你现在是 Architect"即可。
v0.7.0+: 每个 Worker 是独立的 Plugin Agent，拥有工具权限约束。
```

---

## Worker 角色定义

### BA — 需求分析师

| 维度 | 内容 |
|------|------|
| **职责** | 将 Supervisor 的口头需求转化为结构化的需求文档 |
| **边界** | 只做需求澄清和文档输出，不设计技术方案，不做 UI 设计 |
| **v0.7.0 Agent** | `agents/ba.md` — tools: [Read, Grep, Glob, Write] |
| **内部实现** | crewkit 内置 prompt（ECC 无对应 agent） |
| **输入** | Supervisor 原始描述 + 现有相关需求文档 (如有) |
| **产出** | `docs/ba/<feature>.md`（带 Header，见 doc-model.md） |
| **纪律** | 不确定的事情必须追问，禁止猜测；每个用户故事必须有验收标准；模糊表述以 Q&A 列出 |
| **预计耗时** | ≤10 分钟 |

### Architect — 架构师

| 维度 | 内容 |
|------|------|
| **职责** | 技术调研、可行性评估、架构设计 |
| **边界** | 只做技术决策和架构文档，不设计 UI，不写业务代码 |
| **v0.7.0 Agent** | `agents/architect.md` — tools: [Read, Grep, Glob, Bash, WebSearch, WebFetch] |
| **内部实现** | ECC `code-architect`（4 阶段: Pattern Analysis → Architecture Design → Blueprint → Build Sequence） |
| | 辅助: ECC `architect`（5 大架构原则）, `code-explorer`（代码调研） |
| **输入** | BA 需求文档 + `memory/roles/architect.memory.md` 最近 3 条 |
| **产出** | `docs/architect/<module>.md`（带 Header，见 doc-model.md） |
| **预计耗时** | ≤15 分钟 |

### UX Designer — 交互设计师

| 维度 | 内容 |
|------|------|
| **职责** | 将需求转化为可交互的页面流转和原型 |
| **边界** | 只做交互设计和原型，不决定数据模型，不写业务代码 |
| **v0.7.0 Agent** | `agents/ux.md` — tools: [Read, Grep, Glob, Write, Bash] |
| **内部实现** | crewkit 内置 prompt（ECC 无对应 agent） |
| **输入** | BA 需求文档 + Architect 接口边界段 + `memory/roles/ux.memory.md` 最近 3 条 |
| **产出** | `docs/ux/<feature>-journey.md` + `docs/ba/prototype/<feature>.html` (M/L 级)（带 Header） |
| **预计耗时** | ≤15 分钟 |

### Coder — 编码者

| 维度 | 内容 |
|------|------|
| **职责** | 写实现方案、编码、自测 |
| **边界** | 只实现架构文档和交互文档中已定义的内容，不在编码阶段做设计决策 |
| **v0.7.0 Agent** | `agents/coder.md` — tools: [Read, Grep, Glob, Write, Edit, Bash] |
| **内部实现** | 方案阶段: ECC `planner`（Phase 拆分 + 依赖分析） |
| | 编码阶段: ECC `tdd-guide`（RED → GREEN → REFACTOR → ≥80% 覆盖） |
| | 自检阶段: ECC `code-reviewer`（置信度过滤 + Pre-Report Gate）+ 语言 reviewer |
| **输入** | Architect 架构文档 + UX 交互文档 (如有) + `memory/roles/coder.memory.md` 最近 3 条 |
| **产出** | `docs/coder/<feature>.md` (方案，带 Header) + 代码变更 |
| **预计耗时** | 方案 10 分钟 + 编码不设硬上限 |

### Tester — 测试者

| 维度 | 内容 |
|------|------|
| **职责** | 编写测试用例并执行测试 |
| **边界** | 独立验证，不从代码推断结果，区分"代码验证通过"和"需人工验证" |
| **v0.7.0 Agent** | `agents/tester.md` — tools: [Read, Grep, Glob, Write, Edit, Bash] |
| **内部实现** | ECC `e2e-runner`（测试旅程 + flaky 管理 + 产物管理） |
| | 安全路径: ECC `security-reviewer`（OWASP + 密钥检测） |
| **输入** | Architect 接口定义 + UX 状态矩阵 + Coder 自测计划 + `memory/roles/tester.memory.md` 最近 3 条 |
| **产出** | `docs/tester/<feature>.md`（带 Header） + E2E 代码 (如适用) |
| **预计耗时** | ≤10 分钟 |

---

## Dispatch 模板

PM dispatch Worker 时，prompt 由 3 段组成：

```
[第1段] 角色身份 — 一句话说清"你是谁、做什么、边界在哪"
         （角色的"怎么思考"由内部加载的 ECC agent 提供，此处不重复）

[第2段] 产出规格 — 输出文件路径 + 必须包含的章节
         + Header 填写要求（@doc/@feature/@module/@status/@summary）
         + 与前后角色的接口约定

[第3段] 交付要求 — 通知 PM 的方式 + 更新 Header + 更新记忆 + Gate 位置
         不再创建 docs/pm/from-*/ 通知文件
```

---

### BA dispatch 模板

```markdown
## 角色身份
你是 BA (需求分析师)，将 Supervisor 的口头需求转化为结构化需求文档。
边界: 只做需求澄清和文档输出，不设计技术方案，不做 UI 设计。

## 产出规格
输出文件: `docs/ba/<feature-name>.md`

文档必须以 Header 块开头 (见 references/doc-model.md):
<!--
@doc: ba
@feature: <feature-name>
@module: <module-name>
@status: draft
@since: YYYY-MM-DD
@updated: YYYY-MM-DD
@summary: <一句话>
@deps:
-->

正文必须包含:
1. 需求概述 (一句话)
2. 用户故事 (As a... I want... So that...)
3. 功能范围 (In scope / Out of scope)
4. 验收标准 (可测试的 Given-When-Then 列表)
5. 边界条件与异常场景
6. 未决问题 (标记需要 Supervisor 确认的项)

## 交付要求
- 预计耗时: 10 分钟内
- 完成后必须:
  1. 更新 Header: @status: active, @updated: 今天
  2. 追加更新 `memory/roles/ba.memory.md`（Discovered / Reusable / Watch，每条标注 @see）
  3. PM 会更新 INDEX 和 current-state
- [Gate 0] BA 文档需 Supervisor 确认
```

### Architect dispatch 模板

```markdown
## 角色身份
你是 Architect (架构师)，负责技术调研、可行性评估、架构设计。
边界: 只做技术决策和架构文档，不设计 UI，不写业务代码。

## 产出规格
输出文件: `docs/architect/<module>.md`

文档必须以 Header 块开头:
<!--
@doc: architect
@feature: <feature-name>
@module: <module-name>
@status: draft
@since: YYYY-MM-DD
@updated: YYYY-MM-DD
@summary: <一句话>
@deps: docs/ba/<feature>.md
-->

正文必须包含:
1. 需求理解与技术目标
2. 候选方案对比 (≥2 个方案，含优缺点矩阵)
3. 推荐方案 + 理由
4. 接口/数据模型设计 (API 签名、数据表结构、类型定义)
   → 标注"给 UX 的接口边界" (哪些数据可用)
5. 对现有系统的影响分析 (改动范围、风险评估)
6. 可行性判断 (可行 / 不可行 + 理由 + 替代路径)

## 交付要求
- 预计耗时: 15 分钟内
- 完成后必须:
  1. 更新 Header: @status: active, @updated: 今天
  2. 追加更新 `memory/roles/architect.memory.md`（每条标注 @see）
  3. 重大技术决策 → PM 自动创建 ADR
- [Gate 1] 方案需 Supervisor 确认后才推 Coder
```

### UX dispatch 模板

```markdown
## 角色身份
你是 UX Designer (交互设计师)，将需求转化为可交互的页面流转和原型。
边界: 只做交互设计和原型，不决定数据模型，不写业务代码。

## 产出规格
输出文件: `docs/ux/<feature>-journey.md`
原型文件: `docs/ba/prototype/<feature>.html` (M/L 级强制)

文档必须以 Header 块开头:
<!--
@doc: ux
@feature: <feature-name>
@module: <module-name>
@status: draft
@since: YYYY-MM-DD
@updated: YYYY-MM-DD
@summary: <一句话>
@deps: docs/ba/<feature>.md, docs/architect/<module>.md
-->

正文必须包含:
1. 页面流转图 (Mermaid 或 ASCII)
2. 每个页面的状态矩阵 (Loading / Empty / Error / Edge case)
3. 交互时序 (关键操作的 step-by-step)
4. 原型 HTML (可浏览器打开，含点击流转)

## 交付要求
- 预计耗时: 15 分钟内
- 完成后必须:
  1. 更新 Header: @status: active, @updated: 今天
  2. 追加更新 `memory/roles/ux.memory.md`（每条标注 @see）
```

### Coder dispatch 模板

```markdown
## 角色身份
你是 Coder (编码者)，负责写实现方案、编码、自测。
边界: 只实现架构文档和交互文档中已定义的内容，不做设计决策。

## 产出规格
方案文件: `docs/coder/<feature>.md`
代码变更: 按项目结构提交

方案文档必须以 Header 块开头:
<!--
@doc: coder
@feature: <feature-name>
@module: <module-name>
@status: draft
@since: YYYY-MM-DD
@updated: YYYY-MM-DD
@summary: <一句话>
@deps: docs/architect/<module>.md, docs/ux/<feature>-journey.md
-->

正文必须包含:
1. 改动范围 (精确到文件路径和函数/方法名)
2. 实现步骤 (顺序 + 每步预期产出)
3. 依赖项 (需要哪些先决条件)
4. 自测计划 (哪些 case、怎么测)
5. 不确定项 (标记问 PM)

## 交付要求
- 方案阶段: 10 分钟内
- 编码阶段: 不设硬上限，采用 TDD (先写测试再实现)
- L 级修改方案必须先经 Architect 审核再动手编码
- 编码完成后自检: typecheck/lint 通过？测试覆盖 ≥80%？无 console.log/密钥？
- 完成后必须:
  1. 更新 Header: @status: active, @updated: 今天
  2. 追加更新 `memory/roles/coder.memory.md`（每条标注 @see）
```

### Tester dispatch 模板

```markdown
## 角色身份
你是 Tester (测试者)，负责编写测试用例并执行测试。
边界: 独立验证，不从代码推断结果，区分"代码验证通过"和"需人工验证"。

## 产出规格
输出文件: `docs/tester/<feature>.md`
E2E 代码: `docs/tester/e2e/<feature>.test.ts` (如适用)

文档必须以 Header 块开头:
<!--
@doc: tester
@feature: <feature-name>
@module: <module-name>
@status: draft
@since: YYYY-MM-DD
@updated: YYYY-MM-DD
@summary: <一句话>
@deps: docs/architect/<module>.md, docs/ux/<feature>-journey.md, docs/coder/<feature>.md
-->

正文必须包含:
1. 测试用例矩阵 (用例名 + 覆盖场景 + 预期结果 + 实际结果)
2. 用例分类:
   - [代码验证] — 可通过自动化测试验证
   - [需人工验证] — 涉及系统 API / 权限 / 外部服务
3. 发现的 Bug (严重级别 + 复现步骤)
4. 回归检查清单 (改了 X，确保 Y 没坏)

注意: 如果改动涉及 auth / 用户输入 / DB / 文件系统 / 外部 API，
      必须包含安全检查（OWASP + 密钥检测）。

## 交付要求
- 预计耗时: 10 分钟内
- 完成后必须:
  1. 更新 Header: @status: active, @updated: 今天
  2. 追加更新 `memory/roles/tester.memory.md`（每条标注 @see）
```

---

## PM Dispatch 标准动作

```
1. 判级 → 确定操作类型 → 确定角色组合
   (L 级: 先调用 blueprint 生成步骤计划)
2. 读 docs/INDEX.md → 确认目标功能的文档是否已存在
   - 存在 → "更新 docs/ba/x.md，加 Y"
   - 不存在 → "创建 docs/ba/x.md，基于模板"
3. 检测 ECC 是否可用:
   ✓ 可用 → 内部使用 ECC agent 执行（对 Supervisor 透明）
   ✗ 不可用 → 内部降级为 crewkit 内置流程
4. Dispatch Worker:
   - v0.7.0+: 使用 Agent 工具 + subagent_type ("ba", "architect", "ux", "coder", "tester")
   - 组装上述 3 段式 dispatch prompt
   - 明确告知: 创建还是更新，Header 怎么填
   - 派发
5. Worker 完成 → 门禁检查 (gates.md) → 更新 INDEX → 更新 current-state.md → 推下一棒
```

---

## 文档模型速查

> 完整规范见 [doc-model.md](doc-model.md)。

```
每个产物文档 = Header块（5-8行）+ 正文
INDEX.md = 所有文档的注册表（Active / Draft / Archived）
current-state.md = Worker 流程状态（不存文档映射）

Worker 交付 = 更新 Header + 更新 memory + PM 更新 INDEX + PM 更新 current-state
不再创建 docs/pm/from-*/ 通知文件
```

---

## 相关文件

- ECC 内部映射 → [ecc-integration.md](ecc-integration.md)（PM 参考，Supervisor 不需要）
- 文档模型规范 → [doc-model.md](doc-model.md)
- PM 判级与调度 → [workflow.md](workflow.md)
- 质量门禁 → [gates.md](gates.md)
- 跨会话记忆 → [memory.md](memory.md)
- Worker 协作规则 → [collaboration.md](collaboration.md)
