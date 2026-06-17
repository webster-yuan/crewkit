# 角色技能分配（ECC 回退方案）

> **v0.6.0+**: 角色执行已委托给 ECC agents。此文件仅在 **ECC 不可用时** 作为回退参考。
> 正常情况下，PM 不需要手动为 Worker 分配 skills —— ECC agent 自带完整的角色能力。
>
> ECC 可用时，角色→ECC Agent 内部映射见 `references/ecc-integration.md`。

## BA（需求分析师）

ECC 回退: crewkit 内置 prompt。核心能力是结构化 Q&A 追问。

启动 prompt 要点:
- 逐条追问，不猜测
- Supervisor 确认后才写入需求文档

## Architect（架构师）

ECC 回退时手动加载:

```
architect              ← 系统架构设计
planner                ← 实施计划
api-design             ← API 设计规范
database-reviewer      ← 数据模型审查
security-review        ← 安全审查
documentation-lookup   ← 查技术文档
code-explorer          ← 读现有代码确认影响范围
```

> **ECC 正常模式**: 以上全部由 ECC `code-architect` + `architect` + `code-explorer` agent 链自动覆盖。

### 调研时额外加载（回退用）

```
research-ops           ← 调研方法论
market-research        ← 技术选型市场调研
```

### 审查 Coder 方案/代码时额外加载（回退用）

```
code-reviewer          ← 通用代码审查
silent-failure-hunter  ← 错误处理遗漏检查
```

## UX Designer（交互设计师）

ECC 回退: crewkit 内置 prompt。回退时手动加载:

```
frontend-patterns      ← 前端交互模式
design-system          ← 设计系统
accessibility          ← 无障碍（WCAG 2.2）
ui-demo                ← 交互 Demo
```

## Coder（编码者）

ECC 回退时手动加载:

```
planner                ← Plan 模式
tdd-guide              ← TDD 工作流
code-reviewer          ← 自测后自我审查
```

根据项目语言追加对应的 reviewer skill。

> **ECC 正常模式**: 方案阶段由 ECC `planner`，编码阶段由 `tdd-guide`，自检阶段由 `code-reviewer` + 语言 reviewer 自动覆盖。

### 调试时额外加载（回退用）

```
build-error-resolver   ← 构建错误排查
silent-failure-hunter  ← 错误处理遗漏
```

## Tester（测试者）

ECC 回退时手动加载:

```
e2e-testing            ← E2E 测试框架
browser-qa             ← 浏览器自动化测试
benchmark              ← 性能基准测试
security-review        ← 安全审查
security-scan          ← 安全扫描
```

> **ECC 正常模式**: 以上由 ECC `e2e-runner` + `security-reviewer`（安全路径）自动覆盖。

## Debug/Troubleshooting

ECC 回退: 加载 `forensic-bisect`，在系统边界处二分排查后再读代码。

```
PM: S-level bug → 加载 forensic-bisect → Coder 使用二分排查法
PM: M/L bug → 加载 forensic-bisect → Architect 分析
```
