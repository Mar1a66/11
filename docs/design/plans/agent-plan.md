# Agent 模块（agent）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 将 Agent 的查看、创建、编辑、启停、发布、回滚和删除纳入权限控制，并保证版本快照、运行状态与字段可见性规则一致。

**Architecture:** 前后端分离。后端沿用现有 agent 模块的 API → Service → Repository → SQLAlchemy 分层，在服务层校验状态、快照完整性和字段级可见性；前端 React PC 页面按权限快照控制入口，隐藏未接入的测试/监控功能。现有数据库表保留，新增快照完整性字段。

**Tech Stack:** React 19 + TypeScript + Vite（PC Web）；Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；MySQL/SQLite、Alembic。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 4.1、5、6.1、6.4、7、9 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 前后端分离，不是单体；前端 React 生态，仅 PC Web；不做移动端。
- 后端 Python + FastAPI + SQLAlchemy + Pydantic；接口前缀 `/api/v1`；鉴权失败 401、无权限 403，拒绝无副作用。
- 权限：`agent:list` 覆盖列表/搜索/详情/版本列表；`create`、`update`、`delete`、`start`、`stop`、`publish`、`rollback` 各自独立授权。operation 不得互相替代。
- 只读用户只返回摘要和版本元信息；系统提示词正文需同时有 `agent:update` 和 `prompt:list`；关联模型/知识库/工具/模板需来源模块查看权，否则只标注“已关联，内容受限”，不返回 ID/内容。替换、清空、发布或回滚涉及不可见配置时整项拒绝。
- 状态：运行中禁止编辑、发布、回滚、删除；编辑运行中须先停止；运行配置变动转草稿；发布/回滚后为已停止，不自动停机；启动需唯一、完整、与当前配置一致的已发布版本。
- 本阶段只交付 Markdown 计划书；后续实现遵循 `CLAUDE.md` 的 `rongchuang-review-commit-push` 流程。

## Review Focus

1. 运行中 Agent 被发布/回滚/编辑/删除时必须拒绝，不能自动停机或产生配置变更。
2. 只读用户或缺少来源模块查看权的编辑者不得获得系统提示词正文、关联模型/知识库/工具/模板 ID 或详情；涉及不可见引用的替换、清空、发布或回滚必须整项拒绝。
3. 草稿、未发布修改、缺失快照字段、发布版本不唯一或当前配置不一致时不得启动；旧版本缺字段不能解释为解除绑定。
4. 跨 Agent 回滚版本或回滚时覆盖未发布修改必须被阻止/明确提示；回滚仅允许本 Agent 的版本。
5. 并发启停/发布与权限撤销同时发生时，状态与权限必须原子校验；无停止权者不能借删除间接停机（AT-08、AT-12）。

## 模块范围

- **接口**：`/agents` 共 10 条：列表/创建/详情/编辑/删除/启动/停止/发布/版本列表/回滚。
- **权限码**：`agent:list/create/update/delete/start/stop/publish/rollback`；版本列表使用 `agent:list`。默认开发人员可查看、创建、编辑、启停、发布、回滚；运营人员可查看、启停；普通用户只查看。
- **字段与引用可见性**：模型、知识库、工具、模板引用缺少来源模块查看权时标注“已关联，内容受限”；系统提示词正文需 `agent:update + prompt:list`；替换、清空、发布或回滚涉及不可见配置时整项拒绝。
- **UI**：`/agents` 列表、创建、详情、版本、测试、监控页面；测试/监控在真实接口未接入时隐藏入口、直达提示未开放。
- **不在本模块**：模型/供应商/提示词/知识库/工具自身的权限与页面，由对应模块计划定义。

## 架构设计

### 后端

- `src/modules/agent/api.py`：既有 10 条路由；所有入口按权限策略校验，不新增 `agent` 之外的权限码。
- `src/modules/agent/service.py`：状态机、快照读取、字段合并、字段级可见性、版本归属、删除前状态检查；只对通过的请求执行写入。
- `src/modules/agent/repository.py`：Agent/AgentVersion 查询与版本最大值计算；`src/modules/agent/schema.py`：请求/响应投影，列表含版本元信息。
- 字段与状态校验：运行中先停再改；仅名称/描述可保留状态；运行配置（模型、提示词、工具、检索）变化转 `draft`；发布创建完整快照；回滚只接受本 Agent 的版本，失败时不覆盖当前配置。
- 快照：`agent_versions` 显式保存 `snapshot_schema` 与 `model_id`；旧行缺标记不得假定完整。读取时按来源模块权限裁剪关联信息，不向只读用户投影正文；模板引用同样按来源查看权投影，无法查看时保留原值并标注受限，不能用空值覆盖。
- 审计/安全：配置、快照和提示词不进入错误信息或日志；成功变更与审计的事件写入按 `audit-plan.md` 的边界处理。

### 前端

- `app/src/pages/agent/{List,Create,Detail,Versions,Test,Monitor}.tsx`：按 `Permissions` 控制创建、编辑、启停、发布、回滚、删除入口；加载中、空态、403、409 状态明确。
- `app/src/services/agent.ts`、`services/api/agent.ts`、`services/types/agent.ts`：使用 snake_case 字段；只提交变更字段；读取受限配置时不回填不可见原值，涉及不可见引用的替换/清空/发布/回滚不发自动重试请求。
- 版本页展示版本历史与回滚操作；测试/监控在真实接口未接入时隐藏入口，直达显示“功能暂未开放”，不展示模拟数据。
- 静态原型：更新 `docs/ui/v2_agents.html`，标注权限入口、运行状态、版本确认和未开放页面；使用 HTML + CSS + JavaScript，PC 12 栅格。

## UI 设计（页面设计）

| 页面 | 路由 | 权限 | 关键内容 |
|---|---|---|---|
| Agent 列表 | `/agents` | `agent:list` | 搜索/分页、状态、版本、模型/创建者摘要；按权限显示创建/启停/删除等入口 |
| 创建/编辑 | `/agents/create`、`/agents/:id/edit` | `agent:create` / `agent:update` | 基本信息、模型/提示词/工具/知识库引用、系统提示词正文（需权限）、校验错误 |
| 详情/版本 | `/agents/:id`、`/agents/:id/versions` | `agent:list`（正文另需权限） | 摘要、当前发布版本、版本历史、发布/回滚确认 |
| 测试/监控 | `/agents/:id/test`、`/agents/:id/monitor` | 权限通过时仍受功能开关 | 未接入时隐藏或显示未开放提示，不调用不存在的真实接口 |

## 数据库设计

### 概念模型（类图）

```mermaid
classDiagram
  class BaseModel {
    +BigInt id
    +DateTime created_at
    +DateTime updated_at
  }
  class Agent {
    +String name
    +String description
    +String type
    +String status
    +BigInt model_id
    +JSON config
    +Float success_rate
    +Integer call_count_7d
    +String version
    +String created_by
  }
  class AgentVersion {
    +BigInt agent_id
    +String version
    +JSON config
    +String changelog
    +Boolean is_current
    +String published_by
    +DateTime published_at
    +String snapshot_schema
    +BigInt model_id
  }
  class LLMModel {
    +BigInt id
    +String name
  }
  BaseModel <|-- Agent
  BaseModel <|-- AgentVersion
  Agent "1" --> "*" AgentVersion : versions
  Agent "*" --> "0..1" LLMModel : references
```

### 物理模型（ER 模型）

```mermaid
erDiagram
  AGENTS ||--o{ AGENT_VERSIONS : has
  MODELS ||--o{ AGENTS : referenced_by
  AGENTS {
    BIGINT id PK
    VARCHAR name
    TEXT description
    VARCHAR type
    VARCHAR status
    BIGINT model_id FK
    JSON config
    DECIMAL success_rate
    INTEGER call_count_7d
    VARCHAR version
    VARCHAR created_by
  }
  AGENT_VERSIONS {
    BIGINT id PK
    BIGINT agent_id FK
    VARCHAR version
    JSON config
    VARCHAR changelog
    BOOLEAN is_current
    VARCHAR published_by
    DATETIME published_at
    VARCHAR snapshot_schema
    BIGINT model_id FK
  }
  MODELS {
    BIGINT id PK
    VARCHAR name
    VARCHAR model_id
  }
```

- 沿用 `agents` 的现有字段、`config` JSON、版本字符串；`agent_versions` 沿用现有快照字段；新增 `snapshot_schema`（快照完整性标记）和 `model_id`（版本级模型引用）。
- 关联模型删除使用 SET NULL 的现有行为，但业务层仍需校验快照完整性；旧版本缺字段不得假定为空/解除绑定。
- 版本历史按 `Agent` 归属校验；删除 Agent 只级联版本，不删除其他模块业务数据；保留现有创建者字段用于审计追溯。

## 接口与权限

| 请求 | 权限 | 说明 |
|---|---|---|
| `GET /agents`、`GET /agents/{id}`、`GET /agents/{id}/versions` | `agent:list` | 只读用户获得摘要；正文/关联详情报文按权限裁剪 |
| `POST /agents`、`PUT /agents/{id}` | `agent:create` / `agent:update` | 仅提交变更字段；模板/模型/知识库/工具引用按来源查看权投影；替换、清空、发布或回滚涉及不可见配置时整项拒绝；独立操作字段不可替代 |
| `POST /agents/{id}/start`、`stop`、`publish`、`rollback` | 各自权限码 | 状态不合法返回 409；无权限返回 403；不自动停机 |
| `DELETE /agents/{id}` | `agent:delete` | 运行中拒绝；无停止权不得借删除停机 |

## 后续实施任务

- [ ] **Task 1：快照字段与状态机** — 修改 `src/modules/agent/{model,schema,service,repository}.py` 与迁移；测试运行中/草稿/发布/回滚/快照不完整及字段所有权限制。
- [ ] **Task 2：接口权限与字段投影** — 修改 `src/modules/agent/api.py` 与读取投影；测试只读/缺少来源权限（含模板）/越界字段/替换或清空不可见配置整项拒绝/发布或回滚不可见配置整项拒绝/并发撤权，验证拒绝无副作用。
- [ ] **Task 3：前端权限与原型** — 修改 `app/src/pages/agent/*`、`app/src/services/agent.ts` 与 `docs/ui/v2_agents.html`；验证按钮显隐、未开放页面、真实后端验收。
- [ ] **Task 4：审计与回归** — 接入 Agent 生命周期审计，覆盖 AT-07、AT-08、AT-09、AT-12，核对列表/版本/发布状态无回归。

## 验收

围绕 PRD AT-12 的 Agent 生命周期、只读投影、关联权限与并发场景逐项验证；验证运行中拒绝、草稿不可启动、无权限无写入、只读无配置正文。
