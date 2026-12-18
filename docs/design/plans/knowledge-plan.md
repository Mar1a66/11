# 知识库模块（knowledge）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 将知识库、文档和分段的创建、配置、上传、重试、编辑、删除与检索测试分别纳入授权，并保持父资源归属、文件操作和未接入能力的状态一致。

**Architecture:** 前后端分离。后端沿用 knowledge 模块的分层结构，知识库—文档—分段三级关系强制执行父归属校验；上传只负责对象存储保存与文档登记，检索测试等未接入能力按 501 处理。前端 PC 页面按权限显示配置、上传、分段和测试入口。

**Tech Stack:** React 19 + TypeScript + Vite（PC Web）；Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；MySQL/SQLite、MinIO、Alembic。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 4.1、5、6.1、6.4、7、9 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 前后端分离，不是单体；前端 React 生态，仅 PC Web；不做移动端。
- 权限码：`knowledge:list/create/update/delete/config/upload/document_delete/retry/segment_update/segment_delete/retrieval_test`；`list` 含文档列表和两种分段列表。
- 只授予 `create` 时使用系统默认配置；自定义嵌入/分段/检索参数需 `knowledge:config`；普通 `update` 只允许名称和描述。
- 文档和分段必须属于请求指定的知识库/文档父资源；拒绝请求不得写对象存储、改数据库或触发外部调用。
- 上传/重试仅按文件保存与登记/状态变更验收，不宣称向量化完成；检索测试在真实能力未接入时返回 501，不返回模拟成功。
- 本阶段只交付 Markdown 计划书；后续实现遵循 `CLAUDE.md` 的 `rongchuang-review-commit-push` 流程。

## Review Focus

1. 仅有 `knowledge:create` 的用户提交自定义嵌入/分段/检索参数时必须使用默认值或被拒绝，不能绕过 `config` 权限。
2. 仅有 `knowledge:update` 的用户修改嵌入模型、分段或检索参数时必须被拒绝，只允许名称/描述。
3. 跨知识库/跨文档的分段、文档重试和删除必须被拒绝，父资源归属校验在任何文件或数据库副作用之前执行。
4. 上传/重试在无权限时必须不写 MinIO、不登记文档、不改状态；对象存储失败时数据库不留下已登记文件。
5. 检索测试未接入时 401/403/501 语义分清，不能返回空结果或模拟成功；供应商/工具等其他占位测试同理。

## 模块范围

- **接口（15 条）**：知识库 CRUD、文档上传/列表/删除、文档重试、按文档/库分段列表、分段编辑/删除、检索测试、配置更新。
- **默认权限**：开发人员查看、创建、编辑、配置、上传、重试、编辑分段、检索测试；运营人员查看、上传、重试、编辑分段、检索测试；普通用户无权限；admin 全权。
- **UI**：知识库列表、创建、详情、文档、分段、检索测试页面；`/knowledge/:id/test` 需 `knowledge:retrieval_test`。
- **不在本模块**：模型嵌入模型接口（`model-plan.md`）、工具（`tool-plan.md`）。

## 架构设计

### 后端

- `src/modules/knowledge/api.py`：现有 15 条路由；每类操作使用各自权限码，查看路由用 `knowledge:list`。
- `src/modules/knowledge/service.py`：配置接口与更新接口职责分离；创建默认值；上传先校验知识库查看/上传权限和父关系，再保存文件与登记；失败回滚清理未登记文件。
- `src/modules/knowledge/repository.py`：知识库/文档/分段查询与父归属检查；`src/modules/knowledge/schema.py` 对配置、分段、上传字段做白名单。
- 对象存储：`minio_path` 只作为内部存储路径；上传/删除/重试的拒绝不得改变 MinIO 对象；文件大小、类型和错误信息不泄露凭据。
- 检索测试：先校验权限与父资源，再判断真实能力；未接入返回 501 `FEATURE_NOT_READY`，不改状态，不返回“空成功”。重试只做状态变更验收，不实现向量化/推理引擎。
- 审计：上传、删除、重试、配置和检索测试等事件按 `audit-plan.md` 写入。

### 前端

- `app/src/pages/knowledge/{List,Create,Detail,Documents,Segments,Test}.tsx`：列表/分页/搜索、创建（配置区按 `knowledge:config`）、文档上传/重试/删除、分段编辑/删除、检索测试。
- `app/src/services/knowledge.ts`、`services/api/knowledge.ts`：使用真实 API 类型；无权限隐藏入口；409/403/501 分类提示；上传进度与失败重试不重复提交。
- 静态原型：更新 `docs/ui/v5_kb.html`，标注配置权限区、父子归属错误、上传/重试状态、检索测试未开放和删除确认；HTML + CSS + JavaScript，PC 12 栅格。

## UI 设计（页面设计）

| 页面 | 路由 | 权限 | 关键内容 |
|---|---|---|---|
| 知识库列表/创建 | `/knowledge`、`/knowledge/create` | `knowledge:list` / `knowledge:create` | 列表、搜索分页；创建时默认值；自定义配置区按 `knowledge:config` 显示 |
| 知识库详情 | `/knowledge/:id` | `knowledge:list` | 概览、文档管理、配置只读/按权限编辑；名称/描述编辑需 `knowledge:update` |
| 文档与分段 | `/knowledge/:id/documents`、`.../segments` | `knowledge:list`；操作按各自权限 | 上传、删除、重试、分段编辑/删除；按文档过滤 |
| 检索测试 | `/knowledge/:id/test` | `knowledge:retrieval_test` | 未接入时显示未开放；无权限隐藏/直达无权 |

## 数据库设计

### 概念模型（类图）

```mermaid
classDiagram
  class BaseModel {
    +BigInt id
    +DateTime created_at
    +DateTime updated_at
  }
  class KnowledgeBase {
    +String name
    +String description
    +String status
    +Integer document_count
    +Integer segment_count
    +String embedding_model
    +String chunk_method
    +Integer chunk_size
    +Integer chunk_overlap
    +String retrieval_strategy
    +Integer top_k
    +Float similarity_threshold
    +String created_by
  }
  class Document {
    +BigInt knowledge_base_id
    +String file_name
    +String file_type
    +String file_size
    +String minio_path
    +String status
    +Integer segment_count
    +Integer word_count
    +String error_message
    +String uploaded_by
    +DateTime processed_at
  }
  class Segment {
    +BigInt knowledge_base_id
    +BigInt document_id
    +Integer position
    +Text content
    +Integer word_count
    +Integer token_count
    +Integer hit_count
  }
  BaseModel <|-- KnowledgeBase
  BaseModel <|-- Document
  BaseModel <|-- Segment
  KnowledgeBase "1" --> "*" Document : contains
  Document "1" --> "*" Segment : splits
  KnowledgeBase "1" --> "*" Segment : owns
```

### 物理模型（ER 模型）

```mermaid
erDiagram
  KNOWLEDGE_BASES ||--o{ DOCUMENTS : contains
  DOCUMENTS ||--o{ SEGMENTS : splits
  KNOWLEDGE_BASES ||--o{ SEGMENTS : owns
  KNOWLEDGE_BASES {
    BIGINT id PK
    VARCHAR name
    VARCHAR status
    VARCHAR embedding_model
    VARCHAR chunk_method
    INTEGER chunk_size
    INTEGER chunk_overlap
    VARCHAR retrieval_strategy
    INTEGER top_k
    FLOAT similarity_threshold
    VARCHAR created_by
  }
  DOCUMENTS {
    BIGINT id PK
    BIGINT knowledge_base_id FK
    VARCHAR file_name
    VARCHAR file_type
    VARCHAR file_size
    VARCHAR minio_path
    VARCHAR status
    INTEGER segment_count
    INTEGER word_count
    VARCHAR error_message
    VARCHAR uploaded_by
    DATETIME processed_at
  }
  SEGMENTS {
    BIGINT id PK
    BIGINT knowledge_base_id FK
    BIGINT document_id FK
    INTEGER position
    TEXT content
    INTEGER word_count
    INTEGER token_count
    INTEGER hit_count
  }
```

- 沿用现有 `knowledge_bases` / `documents` / `segments`；文档必须属于指定知识库，分段必须同时属于对应知识库和文档；外键/服务层双重校验。
- 文件元数据 `minio_path` 用于对象存储定位，不存文件正文；删除知识库/文档时的级联与原对象清理需在事务中一致，失败不遗留“已登记但无对象”或“无登记只有对象”的不可恢复状态。
- 检索测试不新增结果表；未接入能力不写入状态。权限相关表由 `permission-plan.md` 定义。

## 接口与权限

| 请求 | 权限 | 说明 |
|---|---|---|
| `GET /knowledge-bases`、`GET /knowledge-bases/{kb_id}`、`GET /knowledge-bases/{kb_id}/documents`、`GET /knowledge-bases/{kb_id}/segments`、`GET /knowledge-bases/{kb_id}/documents/{doc_id}/segments` | `knowledge:list` | 父 ID 必须匹配当前用户可访问的资源 |
| `POST /knowledge-bases`、`PUT /knowledge-bases/{kb_id}`、`DELETE /knowledge-bases/{kb_id}` | `create` / `update` / `delete` | 仅 create 用默认配置；普通 update 仅名称/描述 |
| `PUT /knowledge-bases/{id}/config` | `knowledge:config` | 嵌入/分段/检索参数；与普通 update 分离 |
| `POST /knowledge-bases/{kb_id}/documents`、`DELETE /knowledge-bases/{kb_id}/documents/{doc_id}`、`POST /knowledge-bases/{kb_id}/documents/{doc_id}/retry` | `upload` / `document_delete` / `retry` | 上传先验父知识库；重试只改状态 |
| `PUT /knowledge-bases/{kb_id}/segments/{seg_id}`、`DELETE /knowledge-bases/{kb_id}/segments/{seg_id}`、`POST /knowledge-bases/{kb_id}/retrieval-test` | `segment_update` / `segment_delete` / `retrieval_test` | 跨父资源拒绝；未接入检索返回 501 |

## 后续实施任务

- [ ] **Task 1：知识库权限与配置拆分** — 修改 `src/modules/knowledge/{api,service,schema,repository}.py`；先写默认创建、配置权限、普通更新字段限制、父归属和检索测试 501 测试，再实现并跑通。
- [ ] **Task 2：上传/重试/分段的文件与数据库一致性** — 修改上传/删除服务与对象存储调用；测试拒绝无副作用、对象失败回滚、跨知识库/跨文档访问。
- [ ] **Task 3：知识库页面与原型** — 修改 `app/src/pages/knowledge/*`、`app/src/services/knowledge.ts`、`docs/ui/v5_kb.html`；验证配置区、上传/重试、分段操作和测试入口按权限显示。
- [ ] **Task 4：回归与审计** — 接入上传/删除/重试/配置/测试事件，完成 AT-12 知识库相关验收，核对无模拟成功与真实后端模式。

## 验收

核对 AT-12 中嵌入模型/分段/检索配置权限、跨父资源操作、上传与重试边界、检索测试 401/403/501；确认失败场景不写文件/数据库且界面无越权入口。
