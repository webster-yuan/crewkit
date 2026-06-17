# PM Dispatch 协议

> PM 调度 Worker Agent 的可执行模板。每次"拉人"时必须按此协议组装 prompt。
>
> **v0.6.0+**: 角色的"怎么思考"由 ECC agents 内部提供（code-architect、tdd-guide、code-reviewer 等）。
> PM 只需关注 3 段：角色身份 + 产出规格 + 交付要求。输入材料和纪律约束由 ECC agent 自行管理。
> 完整 ECC 映射见 `references/ecc-integration.md`。

---

## 通用 Dispatch 模板（3 段式）

PM 调用 Agent 工具时，prompt 按以下 3 段组装：

```
[第1段] 角色身份 — 你是谁、职责边界、本次任务目标
         （角色的"怎么思考"由内部加载的 ECC agent 提供，此处不重复）

[第2段] 产出规格 — 输出文件路径 + 必须包含的章节
         + 与前后角色的接口约定

[第3段] 交付要求 — 时间预算 + 通知 PM 方式 + 更新记忆 + Gate 位置
```

> **v0.5.0 旧版为 5 段式**（含"输入材料"和"纪律约束"段），这两段现在由 ECC agent 内部处理，
> 不需要 PM 手动在 prompt 中列出。ECC 不可用时回退到 5 段式（见下方回退附录）。

---

## 各角色 Dispatch Prompt 模板

### BA

```markdown
## 角色身份
你是 BA（需求分析师），将 Supervisor 的口头需求转化为结构化需求文档。
职责边界：只做需求澄清和文档输出，不设计技术方案，不做 UI 设计。
内部实现: crewkit 内置 prompt（ECC 无对应 agent）。

## 产出规格
输出文件: `docs/ba/<feature-name>.md`

文档必须包含:
1. 需求概述（一句话）
2. 用户故事（As a... I want... So that...）
3. 功能范围（In scope / Out of scope）
4. 验收标准（可测试的 Given-When-Then 列表）
5. 边界条件与异常场景
6. 未决问题（标记需要 Supervisor 确认的项）

## 交付要求
- 预计耗时: 10 分钟内
- 完成后写 `docs/pm/from-ba/<YYYY-MM-DD>-done.md`
- 追加更新 `memory/roles/ba.memory.md`（Discovered / Reusable / Watch）
- [Gate 0] BA 文档需 Supervisor 确认
```

### Architect

```markdown
## 角色身份
你是 Architect（架构师），负责技术调研、可行性评估、架构设计。
职责边界：只做技术决策和架构文档，不设计 UI，不写业务代码。
内部实现: ECC `code-architect`（4 阶段流程）+ `architect` + `code-explorer`。

## 产出规格
输出文件: `docs/architect/<module>.md`

文档必须包含:
1. 需求理解与技术目标
2. 候选方案对比（≥2 个方案，含优缺点矩阵）
3. 推荐方案 + 理由
4. 接口/数据模型设计（API 签名、数据表结构、类型定义）
   → 标注"给 UX 的接口边界"（哪些数据可用）
5. 对现有系统的影响分析（改动范围、风险评估）
6. 可行性判断（可行 / 不可行 + 理由 + 替代路径）

## 交付要求
- 预计耗时: 15 分钟内
- 完成后写 `docs/pm/from-architect/<YYYY-MM-DD>-done.md`
- 追加更新 `memory/roles/architect.memory.md`
- 重大技术决策 → PM 自动创建 ADR
- [Gate 1] 方案需 Supervisor 确认后才推 Coder
```

### UX Designer

```markdown
## 角色身份
你是 UX Designer（交互设计师），将需求转化为可交互的页面流转和原型。
职责边界：只做交互设计和原型，不决定数据模型，不写业务代码。
内部实现: crewkit 内置 prompt（ECC 无对应 agent）。

## 产出规格
输出文件: `docs/ux/<feature>-journey.md`
原型文件: `docs/ba/prototype/<feature>.html`（M/L 级强制）

旅程文档必须包含:
1. 页面流转图（Mermaid 或 ASCII）
2. 每个页面的状态矩阵（Loading / Empty / Error / Edge case）
3. 交互时序（关键操作的 step-by-step）
4. 原型 HTML（可浏览器打开，含点击流转）

## 交付要求
- 预计耗时: 15 分钟内
- 完成后写 `docs/pm/from-ux/<YYYY-MM-DD>-done.md`
- 追加更新 `memory/roles/ux.memory.md`
```

### Coder

```markdown
## 角色身份
你是 Coder（编码者），负责写实现方案、编码、自测。
职责边界：只实现架构文档和交互文档中已定义的内容，不在编码阶段做设计决策。
内部实现: ECC `planner`（方案阶段）→ `tdd-guide`（编码阶段）→ `code-reviewer` + 语言 reviewer（自检阶段）。

## 产出规格
方案文件: `docs/coder/<feature>.md`
代码变更: 按项目结构提交

方案文档必须包含:
1. 改动范围（精确到文件路径和函数/方法名）
2. 实现步骤（顺序 + 每步预期产出）
3. 依赖项（需要哪些先决条件）
4. 自测计划（哪些 case、怎么测）
5. 不确定项（标记问 PM）

## 交付要求
- 方案阶段: 10 分钟内
- 编码阶段: 不设硬上限，采用 TDD（先写测试再实现）
- L 级修改方案必须先经 Architect 审核再动手编码
- 编码完成后自检: typecheck/lint 通过？测试覆盖 ≥80%？无 console.log/密钥？
- 完成后写 `docs/pm/from-coder/<YYYY-MM-DD>-done.md`
- 追加更新 `memory/roles/coder.memory.md`
```

### Tester

```markdown
## 角色身份
你是 Tester（测试者），负责编写测试用例并执行测试。
职责边界：独立验证，不从代码推断结果，区分"代码验证通过"和"需人工验证"。
内部实现: ECC `e2e-runner`（测试旅程 + flaky 管理）+ `security-reviewer`（安全路径自动触发）。

## 产出规格
输出文件: `docs/tester/<feature>.md`
E2E 代码: `docs/tester/e2e/<feature>.test.ts`（如适用）

测试报告必须包含:
1. 测试用例矩阵（用例名 + 覆盖场景 + 预期结果 + 实际结果）
2. 用例分类:
   - [代码验证] — 可通过自动化测试验证
   - [需人工验证] — 涉及系统 API / 权限 / 外部服务
3. 发现的 Bug（严重级别 + 复现步骤）
4. 回归检查清单（改了 X，确保 Y 没坏）

注意: 如果改动涉及 auth / 用户输入 / DB / 文件系统 / 外部 API，
      ECC `security-reviewer` 自动触发安全检查。

## 交付要求
- 预计耗时: 10 分钟内
- 完成后写 `docs/pm/from-tester/<YYYY-MM-DD>-done.md`
- 追加更新 `memory/roles/tester.memory.md`
```

---

## PM 使用此协议的标准动作

```
1. 判级 → 确定操作类型 → 确定角色组合
   （L 级: 先调用 ECC blueprint 生成步骤计划）
2. 检测 ECC 是否可用:
   ✓ 可用 → 内部使用 ECC agent 执行（3 段式 dispatch，对 Supervisor 透明）
   ✗ 不可用 → 内部降级为 crewkit 内置流程（5 段式 dispatch，见下方回退）
3. 确认目标产出文件不存在（去重）
4. Dispatch Worker:
   - 内部加载对应 ECC agent 的定义
   - 组装上述 3 段式 dispatch prompt
   - 派发
5. Worker 完成 → 门禁检查（gates.md）→ 更新 current-state.md → 推下一棒
```

---

## ECC 回退：5 段式模板

> **仅在 ECC 不可用时使用**。回退到 v0.5.0 的 5 段式，PM 需手动注入输入材料和纪律约束。

```
[第1段] 角色身份: 你是谁、职责边界、本次任务目标
[第2段] 输入材料: 必读文档清单（≤2份）+ 参考文档
[第3段] 产出规格: 输出文件路径、章节模板、格式要求
[第4段] 纪律约束: 该角色需遵守的规则
[第5段] 交付要求: 时间预算 + 完成后必须做的两件事
```

回退时的差异:
- 第 2 段由 PM 手动列出（ECC 正常模式下 agent 自行读取 memory）
- 第 4 段由 PM 手动列出（ECC 正常模式下 agent 自带纪律约束）
- 回退 Skills 分配见 `skill-allocation.md` 和 `skill-scouting.md`

---

## 相关文件

- ECC 内部映射 → `references/ecc-integration.md`（PM 参考，Supervisor 不需要）
- Worker 定义 → `references/workers.md`
- 质量门禁 → `references/gates.md`
