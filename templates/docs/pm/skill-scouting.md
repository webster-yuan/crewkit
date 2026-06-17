# Skill Scouting Protocol（ECC 回退用）

> **v0.6.0+**: 角色执行由 ECC agents（code-architect、tdd-guide、code-reviewer 等）内部处理，
> 不再需要 PM 手动进行 skill 匹配。本文档仅在 **ECC 不可用时** 作为回退方案使用。
>
> 正常流程下，PM dispatch Worker 时 ECC agent 自带完整的角色能力，无需额外 skill 注入。
> ECC 回退方案详见 `references/ecc-integration.md`。

## 回退场景

当 ECC 未安装时，PM 按以下方式为 Worker 补充能力：

```
1. 读取项目指纹: CLAUDE.md / AGENTS.md / package.json
2. 提取任务关键词
3. 手动匹配可用 skills
4. 在 Worker prompt 中注入匹配到的 skill 引用
```

## 各角色回退 Skills

| 角色 | 回退时加载的 Skills |
|------|-------------------|
| PM | crewkit |
| BA | crewkit（内置 prompt） |
| Architect | crewkit, architecture-decision-records, api-design |
| UX | crewkit, design-system, frontend-patterns |
| Coder | coding-standards, git-workflow, tdd-workflow |
| Tester | e2e-testing, systematic-debugging |
| Debug (any) | forensic-bisect |

> **注意**: 回退模式下的执行质量显著低于 ECC agent 模式。建议 Supervisor 安装 ECC
> （`npm install -g everything-claude-code`）以获得完整的角色执行能力。
