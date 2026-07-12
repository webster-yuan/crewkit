# Document Model — 文档模型规范

> crewkit 的文档持久化规范。定义 Header 格式、INDEX 注册表、in-place 更新规则。
> **PM 和所有 Worker 必须遵守本文档。**

---

## 设计原则

| 原则 | 说明 |
|------|------|
| **一物一档** | 每个功能/模块的每种产物（BA/Architect/UX/Coder/Tester）只有一份文档，原地更新 |
| **Git 即历史** | 文档变更历史由 `git log` 提供，文档内部**不写 changelog** |
| **Header 自描述** | 每个文档顶部有结构化元数据块，LLM 读 5 行即可判断"是否是我要找的文档" |
| **INDEX 聚合** | 跨文档映射集中在 `docs/INDEX.md`，PM 一次查询了解全貌 |
| **Header 是源，INDEX 是缓存** | 不一致时以 Header 为准，INDEX 可从所有 Header 重建 |

---

## Header 规范

### 格式

每个产物文档（`docs/ba/`、`docs/architect/`、`docs/ux/`、`docs/coder/`、`docs/tester/`）必须以 Header 块开头：

```markdown
<!--
@doc: <ba|architect|ux|coder|tester>
@feature: <kebab-case 功能名>
@module: <模块名，多个用逗号分隔>
@status: <draft|active|superseded|archived>
@since: YYYY-MM-DD
@updated: YYYY-MM-DD
@summary: <一句话，LLM 读此行即知文档内容>
@deps: <依赖文档路径，多个用逗号分隔>
-->

# <文档标题>
...
```

### 字段说明

| 字段 | 必填 | 说明 |
|------|------|------|
| `@doc` | ✅ | 文档类型：`ba` / `architect` / `ux` / `coder` / `tester` |
| `@feature` | ✅ | kebab-case 功能名，与 INDEX 对齐，如 `audit-log` |
| `@module` | ✅ | 所属模块名，跨模块时逗号分隔，如 `admin-panel, auth-service` |
| `@status` | ✅ | 文档生命周期状态，见下表 |
| `@since` | ✅ | 首次创建日期 |
| `@updated` | ✅ | 最后更新日期，**每次 in-place 更新必须修改** |
| `@summary` | ✅ | 一句话内容概述。LLM 读此行即判断是否相关，**不需通读正文** |
| `@deps` | 可选 | 本文档依赖的其他文档，逗号分隔。如 `docs/architect/admin-panel.md` |

### @status 取值（文档生命周期）

| 值 | 含义 | 何时设置 |
|----|------|---------|
| `draft` | Worker 正在撰写 | 创建文档时 |
| `active` | 完成且是最新版本 | Worker 完成并通过门禁 |
| `superseded` | 被新文档替代 | 功能重大重构。`@deps` 应指向替代文档 |
| `archived` | 功能已废弃 | 功能下线，文档保留供历史参考 |

> **注意**：`@status` 是**文档**生命周期，与 `current-state.md` 中的 **Worker 流程**状态（running/review/blocked/merged）是正交的。一个文档 `@status: active` 时，Worker 可能在 `running`（正在改它）。

### Header 更新时机

| 事件 | 更新字段 |
|------|---------|
| Worker 创建文档 | 全部字段，`@status: draft` |
| Worker 完成并通过门禁 | `@status: active`，`@updated` |
| 需求变更，原地更新 | `@updated`，`@summary`（如涉及范围变化） |
| 功能被替代 | `@status: superseded`，`@deps: <新文档>` |
| 功能废弃 | `@status: archived` |

---

## INDEX.md 规范

### 位置

`docs/INDEX.md` — 项目唯一的文档注册表。PM 在首次 `/crewkit:init` 时创建，之后每次 Worker 完成后更新。

### 格式

```markdown
# Document Index

> Last updated: YYYY-MM-DD
> PM updates this after each Worker completion.

## Active

| Feature | Module | BA | Architect | UX | Coder | Tester | Since | Updated |
|---------|--------|----|-----------|----|----|--------|-------|---------|
| feature-a | module-x | [ba/f-a.md](ba/f-a.md) | [architect/m-x.md](architect/m-x.md) | [ux/f-a.md](ux/f-a.md) | [coder/f-a.md](coder/f-a.md) | [tester/f-a.md](tester/f-a.md) | 07-10 | 07-12 |

## Draft / In Progress

| Feature | Module | Phase | Existing Docs | Since |
|---------|--------|-------|--------------|-------|
| feature-b | module-y | Architect designing | [ba/f-b.md](ba/f-b.md) | 07-11 |

## Archived

| Feature | Module | Docs | When | Reason |
|---------|--------|------|------|--------|
| old-feature | old-module | [ba/old.md](ba/old.md) | 06-01 | Replaced by feature-a |

## Module Index

| Module | Features | Architect Doc |
|--------|----------|--------------|
| module-x | feature-a, feature-c | [architect/m-x.md](architect/m-x.md) |
```

### 列说明

- `Feature` / `Module`：与 Header 的 `@feature` / `@module` 对齐
- `BA` ~ `Tester`：可点击文档链接，`—` = 该角色无产出（如 M 级跳过了 BA）
- `Since`：该功能首次创建日期（MM-DD 简写）
- `Updated`：该功能任意文档的最后更新日期（MM-DD 简写）

### 更新规则

| 事件 | PM 动作 |
|------|--------|
| Worker 创建新文档 | 添加行到 Draft 区；已存在的文档列填链接，未创建的填 `—` |
| Worker 完成文档 | 更新 `Updated` 列；如该行全部文档 `active`，移动行到 Active 区 |
| 文档 superseded / archived | 移动行到 Archived 区，填写 When / Reason |
| 新模块出现 | 添加到 Module Index |

### INDEX 与 Header 一致性

- **Header 是源，INDEX 是缓存**
- 不一致时以 Header 为准
- PM 可随时重建 INDEX：扫描所有 Header（`grep -r "@doc:" docs/`）→ 重新生成 INDEX 表
- 建议每次 Worker 完成后 PM 抽查一致性

---

## 文档操作流程

### 创建新文档

```
Worker:
  1. 写 Header（@status: draft，@since 和 @updated 均为今天）
  2. 写正文（按角色 TEMPLATE）
  3. 门禁自检通过 → @status: active，@updated: 今天
  4. 更新 current-state.md（Worker status → review）

PM 验收:
  1. 确认 Header @summary 准确
  2. 更新 INDEX（添加/更新行）
  3. 更新 current-state.md（Worker status → merged）
```

### 原地更新已有文档

```
Supervisor: "X 功能加 Y 需求"
  → PM 读 INDEX → 定位文档路径
  → PM 读 Header (5行) → @summary 确认是目标文档
  → PM dispatch Worker: "更新 docs/ba/x.md，加 Y"
  → Worker 读 Header → 读正文 → 原地修改 → 改 @updated + @summary
  → Git commit 记录变更
  → 不创建新文件、不加版本后缀、不写内部 changelog
```

### 废弃文档

```
功能下线/被替代:
  → PM 更新 Header: @status: superseded (或 archived)
  → PM 移动 INDEX 行到 Archived 区
  → 文档保留在目录中供历史参考
  → Git 保留完整历史
```

---

## 消除的模式

### ❌ 不再创建 `docs/pm/from-<role>/<YYYY-MM-DD>-done.md`

Worker 完成通知改为三个动作：

| 原来 from-*/ 的功能 | 替代方案 |
|--------------------|---------|
| "Worker 做完了"的通知 | `current-state.md` Worker status → `review` |
| "Worker 做了什么"的内容 | 产物文档的 `@updated` + `@summary` |
| 历史追溯 | `git log -- docs/<role>/<feature>.md` |

### ❌ 不在文档内部写 Changelog

- 变更是 git 的职责：`git log -- docs/ba/audit-log.md`
- 文档内的 "v1.0 → v1.1 → v2.0" 段落是冗余副本，必然漂移

### ❌ 不创建版本后缀文件

- 禁止：`audit-log-v2.md`、`audit-log-new.md`、`audit-log-final.md`
- 一个功能一份文档，原地更新
- 重大重构用新 feature 名 + 旧文档 `@status: superseded`

---

## 相关文件

- Header 和 INDEX 模板 → `templates/docs/`
- Worker 交付规范 → `references/workers.md`
- PM 调度流程 → `references/workflow.md`
- 记忆系统 → `references/memory.md`
