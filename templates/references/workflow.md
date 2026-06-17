# 流程与调度

> PM 调度 Worker 的操作手册。
> **Phase 的执行细节由 ECC orch-pipeline 定义，本文档不重复。**
> 本文档描述 crewkit 独有部分：场景→操作映射、文档路径、记忆更新、Gate、打回。

---

## 场景 → 操作类型映射

PM 根据 Supervisor 的需求类型，选择对应的 ECC 操作：

| Supervisor 说的 | crewkit 判级 | 对应的 ECC 操作 | 说明 |
|----------------|-------------|----------------|------|
| "加一个 X 功能" | S/M/L | orch-add-feature | 全新能力 |
| "把 X 改成 Y" | S/M | orch-change-feature | 行为正确但要不同 |
| "X 坏了/Y 报错" | S | orch-fix-defect | Bug 修复 |
| "优化/重构 X" | M | orch-refine-code | 行为不变改结构 |
| "按这个 spec 做 MVP" | L | orch-build-mvp | 从 spec 文档构建 |

判级标准见 [ecc-integration.md](ecc-integration.md)。

---

## 各场景流程

### S 级（微调）

```
PM 判级 → Gate 0 (确认) → dispatch Coder → PM 自测 → Gate 2 (交付)
```

不需要 BA/Architect/UX/Tester。Coder 内部使用 ECC tdd-guide 执行。

### M 级（特性）

```
PM 判级 → Gate 0 (确认)
  → 按需 dispatch Architect/UX
  → Gate 1 (确认方案)
  → dispatch Coder → dispatch Tester
  → Gate 2 (交付)
```

### L 级（大型变更）

```
PM 判级 → Gate 0 (确认范围)
  → 调用 ECC blueprint 自动生成 step 计划
  → 每个 step 按 M 级流程执行
  → Gate 1 (每 step 方案确认)
  → Gate 2 (最终交付)
```

**L 级自动规划**: PM 不需要手动决定"拉 BA→Architect→UX→Coder→Tester"。blueprint 自动输出依赖图和步骤序列，每个步骤有自包含的 context brief。

---

## 文档输出路径（crewkit 独有）

每个 Phase 的产出写入对应路径：

| Phase | 角色 | 文档路径 |
|-------|------|---------|
| 需求分析 | BA | `docs/ba/<feature>.md` |
| 架构设计 | Architect | `docs/architect/<module>.md` |
| 交互设计 | UX | `docs/ux/<feature>-journey.md` + `docs/ba/prototype/<feature>.html` |
| 实现方案 | Coder | `docs/coder/<feature>.md` |
| 测试 | Tester | `docs/tester/<feature>.md` + `docs/tester/e2e/<feature>.test.ts` |
| Worker 完成通知 | — | `docs/pm/from-<role>/<YYYY-MM-DD>-done.md` |
| 审计 | — | `docs/pm/from-review/<date>-audit.md` |

---

## 记忆更新规则（crewkit 独有）

每个 Worker 完成后的标准动作：

```
1. 写 docs/pm/from-<role>/<date>-done.md（通知 PM）
2. 追加更新 memory/roles/<role>.memory.md:
   - Discovered: 发现了什么约束/模式
   - Reusable: 本次可复用的调研结论/代码片段/测试用例
   - Watch: 潜在风险、未完事项、即将过期的假设
3. PM 更新 memory/session/current-state.md（Worker 状态 + 耗时）
```

---

## Human Gates（crewkit 独有）

| Gate | 时机 | PM 动作 | Supervisor 动作 |
|------|------|---------|----------------|
| **Gate 0** | PM 判级后 | 告知级别 + 角色组合 | 确认或覆盖 |
| **Gate 1** | Architect 方案 / BA 文档完成后 | 提交方案/需求文档 | 确认方向 |
| **Gate 2** | 全部完成 | 提交汇总报告 | 确认交付 |

Gate 之间自动推进。只在 Gate 点等待。

---

## 打回分级处理

> 完整规则（含 Architect 审核不通过、Tester 发现 CRITICAL Bug、PM 自保）见 [collaboration.md](collaboration.md)。

| 级别 | 定义 | 处理 | 时限 |
|------|------|------|------|
| **MINOR** | MUST 项小缺失 | PM 标注 → Worker 增量补充 | 同会话 |
| **MAJOR** | MUST 项大面积缺失 | PM 标注 → Worker 重做 | 单次重做 |
| **FATAL** | 方向错误 | PM 写清原因 → 重派 | 全新产出 |

---

## Worker 超时/卡死处理

| 情况 | PM 动作 |
|------|--------|
| 派发后 6 分钟无产出 | 重拉新 Agent，标注 5 分钟完成 |
| 重拉后仍无产出 | 检查 prompt → 缩减必读文档 → 再重拉 |
| 连续 3 次失败 | PM 自判断: 自己完成或换角色 |
| 两 Worker 产出同一任务 | 取后完成，弃先完成的 |

---

## 并行 Coder 分派

触发条件: ≥3 个文件改动，且文件间无共享类型/接口依赖。

PM 动作:
1. 列出各 Coder 改动清单，确认无交集
2. 预提取共享素材（常量、类型、配置）
3. 共享类型变更 → 先单人通道，其他等合并
4. 并行完成后 PM 亲自集成

---

## Architect ↔ UX Alignment

两者并行完成后 PM 交叉比对:

| 检查项 | 不通过处理 |
|--------|-----------|
| UX 接口字段都在 Architect 接口边界段中 | 缺失 → Architect 补 |
| UX 数据结构匹配 Architect 类型定义 | 不一致 → 成本小方改 |
| UX 覆盖所有接口状态 (Loading/Error/Empty) | 缺状态 → UX 补 |
| 无"无主字段" | 加或删 |

---

## Supervisor 决策请求格式

PM 向 Supervisor 请求决策时:

```
需要你决策: <一句话>

选项 A: <方案>
  - 优点/缺点/成本

选项 B: <方案>
  - 优点/缺点/成本

PM 建议: <选哪个 + 理由>
```

---

## 相关文件

- ECC 内部映射 → [ecc-integration.md](ecc-integration.md)
- Worker dispatch 模板 → [workers.md](workers.md)
- 质量门禁 → [gates.md](gates.md)
- 跨会话记忆 → [memory.md](memory.md)
- Worker 协作规则 → [collaboration.md](collaboration.md)
