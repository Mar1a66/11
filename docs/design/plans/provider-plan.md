# 模型供应商模块（provider）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 管理模型供应商的连接配置，保护写入型密钥，并将查看、创建、编辑、删除和连接测试分别纳入授权。

**Architecture:** 前后端分离。后端沿用 provider 模块的分层结构，供应商与模型一对多；密钥只写不回显，连接测试独立权限并在真实能力未接入时返回 501。前端 PC 供应商页按权限展示配置和测试入口。

**Tech Stack:** React 19 + TypeScript + Vite（PC Web）；Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；MySQL/SQLite、Alembic。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 4.1、5、6.1、6.3、6.4、7、9 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 前后端分离，不是单体；前端 React 生态，仅 PC Web；不做移动端。
- 权限码：`provider:list/create/update/delete/test`；连接测试独立授权；访问接口先验 401，再验 403。
- API 密钥只写不回显，详情、列表、错误、日志、审计均不返回密钥原值；供应商连接测试在真实能力未接入时返回 501，不改 `status`，不返回模拟成功。
- 供应商查看权限独立于模型查看权；无 `provider:list` 不加载/不展示供应商数据。
- 本阶段只交付 Markdown 计划书；后续实现遵循 `CLAUDE.md` 的 `rongchuang-review-commit-push` 流程。

## Review Focus

1. `api_key` 在读取响应、详情、错误信息、日志或审计中被回显时必须视为失败。
2. 连接测试未接入时不得返回 200 成功、虚构耗时或写入 `connected` 状态。
3. 缺 `provider:test`/`provider:update`/`provider:delete` 的用户不得触发测试、修改或删除。
4. 删除被模型引用的供应商必须返回 409 并拒绝，要求先处理关联模型；绝不静默级联删除模型。
5. 只有 `provider:list` 的用户不能通过模型/供应商接口获得密钥或跨模块未授权详情。

## 模块范围

- **接口**：`/providers` 共 6 条：列表、创建、详情、编辑、删除、测试连接（`POST /providers/{id}/test`）。
- **权限矩阵（默认）**：开发人员查看、测试连接；其他内置角色无权限；均无删除权限，admin 全权。
- **UI**：模型管理下的供应商列表/配置/测试页；对应服务层和 `docs/ui/v3_models.html` 的供应商视图。
- **不在本模块**：模型 CRUD（`model-plan.md`）。

## 架构设计

### 后端

- `src/modules/provider/api.py`：6 条路由；`GET` 需 `provider:list`，写操作与测试分别校验各自权限码。
- `src/modules/provider/service.py`：配置读写、密钥字段仅接收不返回、连接测试权限判断；测试能力未接入时返回 501 `FEATURE_NOT_READY` 且不写状态。
- `src/modules/provider/repository.py`：供应商查询与模型关联检查；`src/modules/provider/schema.py`：创建/更新输入接受 `api_key`，读取响应 schema 不包含密钥字段。
- **删除决定：** 存在关联模型时拒绝删除（409，说明需先迁移/处理模型）；`models.provider_id` 的删除行为改为限制性外键（RESTRICT），不得沿用静默 CASCADE；迁移需验证存量模型不被删除或孤立。
- 供应商测试不调用真实外部服务（本期）；不得返回模拟成功或写入连接状态。

### 前端

- `app/src/pages/model/Providers.tsx`：供应商列表、创建/编辑、密钥掩码输入（只写）、删除与测试按钮；按钮按权限隐藏/禁用。
- `app/src/services/model.ts`、`services/api/model.ts`：供应商接口类型不包含读取 API 密钥字段；403/501/401 分类提示。
- 静态原型：更新 `docs/ui/v3_models.html` 供应商区，标注密钥只写、权限按钮、测试未开放和删除关联模型风险；HTML + CSS + JavaScript，PC 12 栅格。

## UI 设计（页面设计）

| 页面 | 路由 | 权限 | 关键内容 |
|---|---|---|---|
| 供应商列表 | `/models/providers` | `provider:list` | 名称、类型、连接状态、端点摘要、模型数/关联信息；不显示密钥 |
| 供应商编辑 | 同页弹窗 | `provider:update` | 名称、类型、端点、密钥（只写占位）、描述；不预填密钥 |
| 连接测试 | 同页操作 | `provider:test` | 无权限隐藏；已授权但未接入显示未开放（501），不显示模拟成功/耗时 |

## 数据库设计

### 概念模型（类图）

```mermaid
classDiagram
  class BaseModel {
    +BigInt id
    +DateTime created_at
    +DateTime updated_at
  }
  class ModelProvider {
    +String name
    +String type
    +String status
    +String endpoint
    +String api_key
    +String description
  }
  class LLMModel {
    +String name
    +String model_id
    +BigInt provider_id
  }
  BaseModel <|-- ModelProvider
  BaseModel <|-- LLMModel
  ModelProvider "1" --> "*" LLMModel : provides
```

### 物理模型（ER 模型）

```mermaid
erDiagram
  MODEL_PROVIDERS ||--o{ MODELS : provides
  MODEL_PROVIDERS {
    BIGINT id PK
    VARCHAR name
    VARCHAR type
    VARCHAR status
    VARCHAR endpoint
    TEXT api_key
    VARCHAR description
    DATETIME created_at
    DATETIME updated_at
  }
  MODELS {
    BIGINT id PK
    VARCHAR name
    VARCHAR model_id UK
    BIGINT provider_id FK
    VARCHAR status
    BOOLEAN is_default
  }
```

- `model_providers` 保留现有字段和主键；`api_key` 为敏感字段，只由写接口接收，读取接口/日志/响应投影禁止返回。
- `models.provider_id` 外键删除行为定为限制（RESTRICT）；删除前检查关联模型，有模型时拒绝并提示，不得使用静默 CASCADE。
- 默认只有四个角色：`developer` 默认 `provider:list`、`provider:test`；其他默认无权限；admin 全权。权限码由权限目录初始化数据提供。

## 接口与权限

| 请求 | 权限 | 说明 |
|---|---|---|
| `GET /providers`、`GET /providers/{id}` | `provider:list` | 返回供应商公开字段；不返回密钥 |
| `POST /providers`、`PUT /providers/{id}` | `provider:create`、`provider:update` | 写入密钥但不回显；字段校验；409 冲突 |
| `DELETE /providers/{id}` | `provider:delete` | 有模型关联时返回 409，要求先处理关联模型；不静默删模型 |
| `POST /providers/{id}/test` | `provider:test` | 未接入返回 501 且状态不变；401/403 按权限返回 |

## 后续实施任务

- [ ] **Task 1：供应商接口权限与密钥投影** — 修改 `src/modules/provider/{api,service,schema,repository}.py`；测试列表/详情无密钥、未授权 403、测试 501、越界删除；运行通过。
- [ ] **Task 2：供应商删除与关联模型保护** — 修改删除服务和 FK/迁移方案为限制性删除（RESTRICT）；测试有模型时返回 409 并说明处理路径；在迁移中验证不破坏存量模型。
- [ ] **Task 3：供应商页面与原型** — 修改 `app/src/pages/model/Providers.tsx`、`app/src/services/model.ts`、`docs/ui/v3_models.html`；验证密钥只写、权限按钮、测试未开放。
- [ ] **Task 4：回归与审计** — 接入供应商成功/拒绝事件，验收 AT-12 密钥不泄露与 401/403/501 语义。

## 验收

验证供应商读接口无密钥、测试未接入 501 无状态变化、无权限和未登录 401/403、删除关联模型保护；检查日志/错误/审计无密钥原值。
