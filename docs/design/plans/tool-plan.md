# 工具模块（tool）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 为工具注册、查看、创建、编辑、删除、启用、禁用和测试分别授权，并保护工具配置中的凭证不被回显。

**Architecture:** 前后端分离。后端沿用 tool 模块的分层结构；工具的状态变更（启用/禁用）是独立操作，测试权限独立于编辑。前端 PC 工具栏页面按权限显示操作；真实执行器未接入时测试返回 501，不返回模拟成功。

**Tech Stack:** React 19 + TypeScript + Vite（PC Web）；Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；MySQL/SQLite、Alembic。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 4.1、5、6.1、6.4、7、9 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 前后端分离，不是单体；前端 React 生态，仅 PC Web；不做移动端。
- 权限码：`tool:list/create/update/delete/enable/disable/test`；启用/禁用独立于普通编辑，测试独立授权。
- 工具凭证/密钥按只写处理；`config`、`function_definition` 的其他内容可按权限读取，但读取投影必须剥离凭证/密钥。读取、列表、错误、日志、审计不得返回密钥/凭证原值。
- 未接入真实执行器时测试返回 501 `FEATURE_NOT_READY`，不写入调用统计/状态、不返回模拟成功或虚构耗时。
- 本阶段只交付 Markdown 计划书；后续实现遵循 `CLAUDE.md` 的 `rongchuang-review-commit-push` 流程。

## Review Focus

1. 只给 `tool:update` 的用户不得通过编辑请求改变启用/禁用状态；应整单拒绝或改由独立权限入口。
2. 只有 `tool:test` 没有真实执行器时返回 501 且不改状态；无权限 403、未登录 401，三类结果不能混淆。
3. 工具凭证/密钥在详情、响应、日志和审计中不得回显，即使 admin 也不能通过读接口查看。
4. 只有 `tool:list` 的用户不能启用/禁用/测试/删除；拒绝不产生工具状态变化。
5. 删除或禁用被其他资源引用的工具时的处理应有明确提示；编辑中的并发状态/版本冲突返回 409。

## 模块范围

- **接口**：`/tools` 共 8 条：列表、创建、详情、编辑、删除、启用、禁用、测试。
- **默认权限矩阵**：开发人员查看、创建、编辑、测试、启用、禁用；运营人员查看；普通用户无权限；admin 全权；无删除默认权限。
- **UI**：工具列表、创建、详情/测试页面；按权限显示启用/禁用、测试和删除入口。
- **不在本模块**：Agent 引用工具的字段投影（`agent-plan.md`）。

## 架构设计

### 后端

- `src/modules/tool/api.py`：8 条路由保持；`enable`/`disable`/`test` 使用独立权限码，普通更新使用字段白名单。
- `src/modules/tool/service.py`：创建/编辑字段校验、状态转换、启用/禁用、测试权限与能力判断、删除/引用检查；只对通过请求写入。
- `src/modules/tool/repository.py`：工具列表/搜索、状态与引用查询；`src/modules/tool/schema.py`：请求字段白名单，读取响应投影不包含凭证。
- 测试接口：先验权限和工具存在，再判断执行能力；未接入返回 501，不修改调用次数/成功率/延迟等统计字段。
- 审计：工具创建、编辑、删除、启停和测试失败/拒绝事件按 `audit-plan.md` 写入，不记录配置密钥。

### 前端

- `app/src/pages/tool/{List,Create,Detail}.tsx`：列表/分页/搜索、类型、状态、调用统计；按权限显示创建/编辑/删除/启用/禁用/测试；测试未开放时隐藏或显示未开放。
- `app/src/services/tool.ts`、`services/api/tool.ts`：真实接口错误分类；JSON 参数测试不自动重试；凭证输入只写。
- 静态原型：更新 `docs/ui/v6_tools.html`，标注状态切换、测试未开放、密钥只写和权限入口；HTML + CSS + JavaScript，PC 12 栅格。

## UI 设计（页面设计）

| 页面 | 路由 | 权限 | 关键内容 |
|---|---|---|---|
| 工具列表 | `/tools` | `tool:list` | 名称、类型、状态、近 7 天调用数、成功率；按权限显示启停/删除 |
| 创建/编辑 | `/tools/create`、`/tools/:id` | `tool:create` / `tool:update` | 名称、描述、类型、配置/函数定义；启用/禁用另行操作 |
| 详情/测试 | `/tools/:id` | `tool:list`；测试需 `tool:test` | 配置（凭证不显示）、调用统计、JSON 参数测试；未接入返回 501 并显示未开放 |

## 数据库设计

### 概念模型（类图）

```mermaid
classDiagram
  class BaseModel {
    +BigInt id
    +DateTime created_at
    +DateTime updated_at
  }
  class Tool {
    +String name
    +String description
    +String type
    +String status
    +JSON config
    +JSON function_definition
    +Integer call_count_7d
    +Float success_rate
    +Integer avg_latency
    +String created_by
  }
  BaseModel <|-- Tool
```

### 物理模型（ER 模型）

```mermaid
erDiagram
  TOOLS {
    BIGINT id PK
    VARCHAR name UK
    VARCHAR description
    VARCHAR type
    VARCHAR status
    JSON config
    JSON function_definition
    INTEGER call_count_7d
    DECIMAL success_rate
    INTEGER avg_latency
    VARCHAR created_by
    DATETIME created_at
    DATETIME updated_at
  }
```

- 沿用现有 `tools` 表与 `name` 唯一约束；`config` 中可能包含密钥/凭证的 JSON 字段在读取投影时剥离，只允许写入；`function_definition` 只存函数定义，不含执行凭据。
- 无新增权限相关表；测试不接入时不写统计字段。删除工具前检查 Agent 等引用（与 `agent-plan.md` 一致），避免静默破坏引用方配置。

## 接口与权限

| 请求 | 权限 | 说明 |
|---|---|---|
| `GET /tools`、`GET /tools/{id}` | `tool:list` | 返回公开字段和统计；不返回凭证 |
| `POST /tools`、`PUT /tools/{id}`、`DELETE /tools/{id}` | `create` / `update` / `delete` | 字段白名单；编辑不替代启停 |
| `POST /tools/{id}/enable`、`disable` | `tool:enable` / `tool:disable` | 独立状态变更；冲突返回 409 |
| `POST /tools/{id}/test` | `tool:test` | 未接入 501 且无状态变化；无权限 403；不返回模拟结果 |

## 后续实施任务

- [ ] **Task 1：工具权限与状态接口** — 修改 `src/modules/tool/{api,service,schema,repository}.py`；先写独立启停权限、越界字段、测试 501、凭证不回显、未授权 403 测试，再实现并跑通。
- [ ] **Task 2：引用保护与统计不变性** — 测试删除被 Agent 引用工具的提示/拒绝、测试失败不写统计；核对数据库约束与审计事件。
- [ ] **Task 3：工具页面与原型** — 修改 `app/src/pages/tool/*`、`app/src/services/tool.ts`、`docs/ui/v6_tools.html`；验证权限入口、启用/禁用分隔、测试未开放。
- [ ] **Task 4：回归验收** — 覆盖 AT-12 工具测试 401/403/501、只读/越界字段和 admin 也看不到凭证；使用真实后端模式。

## 验收

核对 AT-12 中工具测试、启停独立权限、凭证不回显和 401/403/501 语义；确认所有拒绝无状态/统计副作用。
