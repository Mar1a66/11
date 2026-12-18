# Prompt 模块（prompt）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 为 Prompt 的查看、创建、编辑、删除、发布和回滚分别授权，并保持版本快照与发布状态的一致性。

**Architecture:** 前后端分离。后端沿用 prompt 模块的 API → Service → Repository → SQLAlchemy 分层，版本与当前内容分离存储；发布、回滚作为独立操作权限控制。前端 PC 页面按权限快照显示创建、编辑、发布、回滚和版本操作。

**Tech Stack:** React 19 + TypeScript + Vite（PC Web）；Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；MySQL/SQLite、Alembic。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 4.1、5、6.1、6.4、7、9 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 前后端分离，不是单体；前端 React 生态，仅 PC Web；不做移动端。
- 权限码：`prompt:list/create/update/delete/publish/rollback`；`list` 含版本列表；发布/回滚独立于普通编辑。
- 写操作不能替代发布/回滚，发布/回滚不能替代编辑；无权限返回 403，拒绝不产生数据或版本变化。
- 响应、错误、日志不得泄露凭据；Prompt 正文/版本内容按查看权和来源模块在调用方（如 Agent）中的权限规则返回。
- 本阶段只交付 Markdown 计划书；后续实现遵循 `CLAUDE.md` 的 `rongchuang-review-commit-push` 流程。

## Review Focus

1. 只有 `prompt:update` 的用户不得通过编辑请求修改发布状态或 `is_current` 版本。
2. 只有 `prompt:publish`/`rollback` 的用户不能互相替代；发布/回滚失败时不得覆盖当前版本。
3. 版本列表/历史必须按 Prompt 归属校验，不接受其他 Prompt 的版本；跨 Prompt 回滚被拒绝。
4. 并发发布/回滚时必须保证当前版本唯一，失败回滚不留下半更新状态。
5. 未登录 401、无权限 403、版本/状态冲突 409；拒绝时无版本记录或业务字段变化。

## 模块范围

- **接口**：`/prompts` 共 8 条：列表、创建、详情、编辑、删除、发布、版本列表、回滚。
- **默认权限矩阵**：开发人员查看、创建、编辑、发布、回滚；运营人员查看；普通用户无权限；admin 全部。
- **UI**：Prompt 列表、创建/编辑、版本历史页；按权限显示发布/回滚入口。
- **不在本模块**：Agent 对 Prompt 引用的字段级投影（`agent-plan.md`）。

## 架构设计

### 后端

- `src/modules/prompt/api.py`：8 条路由保持；发布/回滚使用独立权限码，不允许通过普通更新字段改变状态/版本。
- `src/modules/prompt/service.py`：版本归属校验、当前版本唯一、发布与回滚的状态转换、删除与引用保护；请求字段白名单。
- `src/modules/prompt/repository.py`：版本按 Prompt ID 查询、版本最大编号/当前版本查询；`src/modules/prompt/schema.py` 与现有前端字段对齐。
- 发布生成内容快照；回滚只接受本 Prompt 的版本并更新当前标记；失败不改变已有版本与状态；Prompt 不具备 Agent 的“运行中”状态，不套用该规则。
- 审计事件记录发布/回滚/删除差异，不记录敏感数据。

### 前端

- `app/src/pages/prompt/{List,Create,Versions}.tsx`：列表分页/搜索、创建/编辑、版本查看/发布/回滚；按 `prompt:*` 权限显示按钮和表单字段。
- `app/src/services/prompt.ts`、`services/api/prompt.ts`、`services/types/prompt.ts`：使用现有真实接口；409/403 分类提示并刷新。
- 静态原型：更新 `docs/ui/v4_prompts.html`，标注发布/回滚确认、版本列表、权限入口和冲突状态；HTML + CSS + JavaScript，PC 12 栅格。

## UI 设计（页面设计）

| 页面 | 路由 | 权限 | 关键内容 |
|---|---|---|---|
| Prompt 列表 | `/prompts` | `prompt:list` | 名称、分类/状态、版本、使用数；按权限显示创建/编辑/删除 |
| 创建/编辑 | `/prompts/create`、`/prompts/:id/edit` | `prompt:create` / `prompt:update` | 名称、分类、标签、变量、正文；发布按钮另需 `prompt:publish` |
| 版本历史 | `/prompts/:id/versions` | `prompt:list` | 版本列表、内容查看；发布/回滚需独立权限，二次确认覆盖 |

## 数据库设计

### 概念模型（类图）

```mermaid
classDiagram
  class BaseModel {
    +BigInt id
    +DateTime created_at
    +DateTime updated_at
  }
  class Prompt {
    +String name
    +String description
    +String category
    +JSON tags
    +Text content
    +JSON variables
    +String version
    +String status
    +String created_by
  }
  class PromptVersion {
    +BigInt prompt_id
    +String version
    +Text content
    +String changelog
    +Boolean is_current
    +String published_by
    +DateTime published_at
  }
  BaseModel <|-- Prompt
  BaseModel <|-- PromptVersion
  Prompt "1" --> "*" PromptVersion : versions
```

### 物理模型（ER 模型）

```mermaid
erDiagram
  PROMPTS ||--o{ PROMPT_VERSIONS : has
  PROMPTS {
    BIGINT id PK
    VARCHAR name
    VARCHAR description
    VARCHAR category
    JSON tags
    TEXT content
    JSON variables
    VARCHAR version
    VARCHAR status
    VARCHAR created_by
  }
  PROMPT_VERSIONS {
    BIGINT id PK
    BIGINT prompt_id FK
    VARCHAR version
    TEXT content
    VARCHAR changelog
    BOOLEAN is_current
    VARCHAR published_by
    DATETIME published_at
  }
```

- 沿用现有 `prompts` / `prompt_versions`；版本归属通过 `prompt_id` 外键约束；当前版本每个 Prompt 最多一个（服务层事务校验）。
- **版本删除决定：** 不提供单独版本删除 API；删除 Prompt 时其版本随既有外键级联清理；被 Agent 等资源引用时删除 Prompt 前必须校验引用并阻止或提示，不得静默清空引用方配置。不新增权限相关表；审计事件表由 `audit-plan.md` 定义。

## 接口与权限

| 请求 | 权限 | 说明 |
|---|---|---|
| `GET /prompts`、`GET /prompts/{id}`、`GET /prompts/{id}/versions` | `prompt:list` | 返回 Prompt 与版本元信息；正文按来源模块的权限规则裁剪 |
| `POST /prompts`、`PUT /prompts/{id}`、`DELETE /prompts/{id}` | `prompt:create/update/delete` | 字段白名单；编辑不能改发布状态/当前版本 |
| `POST /prompts/{id}/publish`、`POST /prompts/{id}/rollback` | 各自权限码 | 发布生成快照；回滚限定本 Prompt 版本；冲突 409 |
| 拒绝 | — | 401/403 无副作用；错误不返回凭据 |

## 后续实施任务

- [ ] **Task 1：Prompt 权限与版本状态规则** — 修改 `src/modules/prompt/{api,service,schema,repository}.py`；测试独立权限、版本归属、发布/回滚冲突、编辑越界字段，运行通过。
- [ ] **Task 2：版本唯一与引用保护** — 核对 `prompt_versions` 当前唯一约束和删除/引用处理；在临时库验证并发发布、失败回滚不破坏现有版本。
- [ ] **Task 3：前端与原型** — 修改 `app/src/pages/prompt/*`、`app/src/services/prompt.ts`、`docs/ui/v4_prompts.html`；验证按钮显隐、确认弹窗、403/409。
- [ ] **Task 4：回归与审计** — 接入发布/回滚/删除事件，完成 AT-08、AT-12 相关验收，确认只读用户看不到无权操作入口。

## 验收

核对 AT-12 中 Prompt 发布/回滚独立权限、只读/越界字段、无副作用规则；版本历史与当前版本在并发/失败场景保持一致。
