# 模型模块（model）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 在模型管理接入权限控制、默认模型唯一性与状态变更约束，并让模型页面只展示操作者有权查看和操作的内容。

**Architecture:** 前后端分离。后端沿用 model 模块的分层结构，模型属于供应商；创建/编辑时同时校验模型权限、供应商查看权、模型状态/默认设置权限；前端 PC 页面按权限快照决定创建、编辑、状态、默认项和测试入口。

**Tech Stack:** React 19 + TypeScript + Vite（PC Web）；Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；MySQL/SQLite、Alembic。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 4.1、5、6.1、6.3、6.4、7、9 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 前后端分离，不是单体；前端 React 生态，仅 PC Web；不做移动端。
- 后端 Python + FastAPI + SQLAlchemy + Pydantic；接口前缀 `/api/v1`；401/403 语义；拒绝不产生副作用。
- 模型操作权限：`model:list/create/update/delete/status/set_default`；状态变更需 `model:update + model:status`，默认设置需对应创建/编辑权 + `model:set_default`；默认仅 admin 拥有这两项额外权限。
- 模型创建要求 `model:create + provider:list`；关联供应商详情需来源查看权；供应商密钥/模型密钥不得回显。
- 当前默认模型不可被删除；应通过更换或取消默认项处理；切换默认必须在锁内保证唯一。
- 本阶段只交付 Markdown 计划书；后续实现遵循 `CLAUDE.md` 的 `rongchuang-review-commit-push` 流程。

## Review Focus

1. 只授予 `model:update` 而未授予 `model:status` / `model:set_default` 时，修改状态或默认项必须整单拒绝。
2. 创建模型缺少 `provider:list` 或没有供应商查看权时，不得加载供应商列表或携带无效供应商。
3. 同时切换默认模型/并发编辑时，全局默认模型必须唯一；删除默认模型必须先更换或取消默认。
4. 供应商密钥、模型配置敏感字段不得出现在响应、错误、日志或详情中；无供应商查看权时不泄露关联详情。
5. 模型测试没有真实接口：正式模式隐藏入口、直达提示暂未开放；不得新增/调用模型测试接口或展示模拟数据。

## 模块范围

- **接口**：`/models` 共 5 条：列表、创建、详情、编辑、删除；`PUT /models/{id}` 内部的状态/默认变更分别校验 `status`、`set_default`。
- **权限矩阵（默认）**：开发人员查看/创建/编辑；运营人员查看；普通用户无权限；模型状态/默认项默认仅 admin。
- **UI**：模型列表、模型创建、模型测试页；供应商页面由 `provider-plan.md` 定义。模型测试无真实接口时隐藏入口或直达“功能暂未开放”，不定义后端模型测试接口。
- **不在本模块**：供应商 CRUD/连接测试（`provider-plan.md`）、其他业务模块关联权限。

## 架构设计

### 后端

- `src/modules/model/api.py`：`GET /models`、`POST /models`、`GET /models/{id}`、`PUT /models/{id}`、`DELETE /models/{id}`；路由策略校验读取/写入权限，服务层核对额外权限字段。
- `src/modules/model/service.py`：创建、更新、删除、状态/默认变更；处理 `provider:list` 关联校验、默认项唯一、删除默认模型保护、并发切换锁；只对通过请求写入。
- `src/modules/model/repository.py`：模型列表分页/搜索、按供应商查询、当前默认项查询；`src/modules/model/schema.py`：模型字段与状态/默认字段白名单，拒绝越界字段。
- 数据约束：`models.model_id` 唯一；`provider_id` 关联 `model_providers`。**决定：** 不新增 `is_default` 唯一索引（多行 false 不适合），在事务内使用串行化锁（MySQL 行/表锁，SQLite `BEGIN IMMEDIATE`）查询后更新，保证全局只有一个默认；删除默认模型前先拒绝，不自动改全局设置。
- 响应投影：模型列表/详情只返回有权限字段；供应商信息需要来源查看权；API 密钥等敏感字段不读取/不返回。模型测试不定义后端接口，只隐藏入口/显示未开放，不展示模拟数据。

### 前端

- `app/src/pages/model/List.tsx`、`Create.tsx`、`Test.tsx`：按 `model:list/create/update/delete/status/set_default` 控制按钮和字段；`Test.tsx` 未开放时隐藏入口或直达提示。
- `app/src/services/model.ts`、`services/api/model.ts`、`services/types/model.ts`：使用真实 API 字段；默认项切换后刷新列表；409/403 分类提示。
- 供应商选择器只在有 `provider:list` 时加载；无查看权时仅保留原值并显示“已关联，内容受限”。
- 静态原型：更新 `docs/ui/v3_models.html`，标注权限按钮、默认项/状态变更确认及测试未开放状态；HTML + CSS + JavaScript，PC 12 栅格。

## UI 设计（页面设计）

| 页面 | 路由 | 权限 | 关键内容 |
|---|---|---|---|
| 模型列表 | `/models` | `model:list` | 模型名、模型标识、供应商、状态、上下文、价格、默认标记；按权限显示创建/编辑/删除/状态操作 |
| 模型创建 | `/models/create` | `model:create` + `provider:list` | 名称、模型标识、供应商、能力、上下文、价格；供应商选择受查看权限制 |
| 模型编辑 | `/models/:id/edit` | `model:update` | 状态字段另需 `model:status`；默认项另需 `model:set_default`；越界请求整体拒绝 |
| 模型测试 | `/models/:id/test` | 对应查看权 | 无真实接口；正式模式隐藏入口/直达未开放，不调用不存在接口 |

## 数据库设计

### 概念模型（类图）

```mermaid
classDiagram
  class BaseModel {
    +BigInt id
    +DateTime created_at
    +DateTime updated_at
  }
  class LLMModel {
    +String name
    +String model_id
    +BigInt provider_id
    +String capabilities
    +Integer context_length
    +String status
    +Float input_price
    +Float output_price
    +String currency
    +Boolean is_default
    +String description
  }
  class ModelProvider {
    +String name
    +String type
    +String status
    +String endpoint
    +String api_key
  }
  BaseModel <|-- LLMModel
  BaseModel <|-- ModelProvider
  ModelProvider "1" --> "*" LLMModel : provides
```

### 物理模型（ER 模型）

```mermaid
erDiagram
  MODEL_PROVIDERS ||--o{ MODELS : provides
  MODELS {
    BIGINT id PK
    VARCHAR name
    VARCHAR model_id UK
    BIGINT provider_id FK
    VARCHAR capabilities
    INTEGER context_length
    VARCHAR status
    DECIMAL input_price
    DECIMAL output_price
    VARCHAR currency
    BOOLEAN is_default
    TEXT description
  }
  MODEL_PROVIDERS {
    BIGINT id PK
    VARCHAR name
    VARCHAR type
    VARCHAR status
    VARCHAR endpoint
    TEXT api_key
    VARCHAR description
  }
```

- 沿用 `models` / `model_providers` 现有表结构，无新增持久化表；`model_id` 唯一；供应商删除/修改行为需保证已关联模型不会静默丢失且无权限字段不泄露（与 `provider-plan.md` 一致）。
- 默认模型按上文决定使用事务内串行化锁保证唯一，不新增单列唯一索引；状态值遵循现有 `available/unavailable/rate_limited`；状态与默认项不是普通编辑可替代的字段。
- 不新增模型权限相关表；权限码由权限目录初始化数据提供。

## 接口与权限

| 请求 | 权限 | 说明 |
|---|---|---|
| `GET /models`、`GET /models/{id}` | `model:list` | 返回模型及受限供应商信息；不泄露密钥 |
| `POST /models` | `model:create + provider:list` | 供应商必须存在且有查看权；有默认设置时另需 `model:set_default` |
| `PUT /models/{id}` | `model:update`；状态/默认另验 `status`/`set_default` | 字段白名单；越界字段整单拒绝 |
| `DELETE /models/{id}` | `model:delete` | 当前默认模型拒绝删除，不改变全局默认 |

## 后续实施任务

- [ ] **Task 1：模型权限与状态/默认约束** — 修改 `src/modules/model/{api,service,repository,schema}.py`；先写状态/默认权限、默认唯一、删除默认拒绝、供应商查看权的失败测试，再实现并跑通。
- [ ] **Task 2：DB 约束与迁移核对** — 核对 `models` 唯一约束、`provider_id` 外键及默认项事务；在临时库验证并发切换默认项只有一个默认。
- [ ] **Task 3：模型页面与原型** — 修改 `app/src/pages/model/*`、`app/src/services/model.ts`、`docs/ui/v3_models.html`；验证按钮显隐、测试入口隐藏/未开放、409/403。
- [ ] **Task 4：回归与审计** — 接入模型相关拒绝/变更事件，验收 AT-12 的只读投影、越界字段、关联查看权场景。

## 验收

逐项核对 AT-12 中模型状态/默认项/只读投影/模型测试隐藏规则；确认无权限调用 401/403、测试不调用不存在的接口且模型与供应商状态不变。
