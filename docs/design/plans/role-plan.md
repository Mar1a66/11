# 角色模块（role）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 实现内置四角色与自定义角色的生命周期、角色权限组合授权、版本并发保护和超级管理员保护，为服务端授权提供稳定的角色—权限关系。

**Architecture:** 前后端分离。后端角色模块继续使用现有 FastAPI 分层与 `roles` / `role_permissions` / `user_roles` 关系表；角色写操作在事务内校验操作者权限、目标版本、权限依赖和管理员数量。前端 PC 端复用系统管理角色页，按权限快照展示组合授权、差异和冲突后的重新加载。

**Tech Stack:** React 19 + TypeScript + Vite（仅 PC Web）；Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；MySQL/SQLite、Alembic。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 4、5、6.1、6.2、7、8、9 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 架构固定：前后端分离，不是单体；前端 React 生态，仅 PC Web；不做鸿蒙、Android、iOS、微信小程序等移动端。
- 后端使用 Python 3.13 + FastAPI + SQLAlchemy + Pydantic；路由统一 `/api/v1`；响应保留 `{code, message, data}`。
- 授权逐请求读取数据库；有效权限为多角色并集；`admin` 固定拥有全部权限；权限码精确匹配，不识别通配符。
- 未登录/失效返回 HTTP 401，无权限返回 HTTP 403；拒绝不得产生业务写入、外部请求或文件变更。
- 内置 `admin` 角色固定全权、不可删除；内置角色不可修改编码/名称；自定义角色编码创建后不变。
- 任何角色/用户角色变更必须在同一事务内保证至少一个启用的超级管理员；管理员自改角色禁止；超级管理员角色的授予/撤销需二次确认。
- 写入、测试等操作依赖该模块的查看权；收到未知、停用、缺失前置或不可分配权限码时整单拒绝。
- 不做行级/租户/部门隔离、公开注册、SSO、MFA 或通用审计平台；本阶段交付物只有 Markdown 计划书。
- 后续实现产物必须遵循 `CLAUDE.md` 中 `rongchuang-review-commit-push` 的双审、用户指定 commit message、本地提交和 GitHub 推送流程。

## Review Focus

1. 删除仍有成员的自定义角色时，应先返回 409 并展示人数；成员未解除前不得删除（AT-10）。
2. 修改内置角色编码/名称、删除 `admin`、管理员自改角色或撤销最后一名启用管理员时，必须拒绝且无部分写入（AT-11）。
3. 两个管理员并发修改同一角色权限时，版本不符者返回 409、刷新版本，不能覆盖已保存的授权（AT-10）。
4. 提交缺少查看权的写入权限、未知/停用权限码或管理员专属权限时，原授权必须保持不变。
5. 清空用户角色、角色权限差异展示与权限来源必须与服务端并集结果一致，避免界面显示与真实授权不一致（AT-08、AT-11）。

## 模块范围

- **内置角色（PRD 4.1）**：`admin`（超级管理员，全部权限）、`developer`（开发人员）、`operator`（运营人员）、`user`（普通用户）。默认权限矩阵以 PRD 4.1 为准；`model:status`、`model:set_default` 默认仅 admin。
- **默认授权补充**：`operator` 默认包含 `conversation:list`、`analytics:list`（对应仅前端入口页面，按 PRD 6.3 未接入时只显示提示）；`audit:login_list` 与 `user/role/permission:list` 默认仅 admin，可按 PRD 只读委派；`user/role` 写权限码为管理员专属，不可绑定普通角色；`model:status/set_default` 默认仅 admin 但可单独委派。管理员专属与可委派清单的集中定义见 `permission-plan.md`。
- **角色生命周期**：`GET /roles`/`GET /roles/search`/`GET /roles/{id}` 查询；`POST /roles` 创建；`PUT /roles/{id}` 仅修改名称/描述；`DELETE /roles/{id}` 删除；`PUT /roles/{id}/permissions` 单独组合授权。
- **组合授权**：同一角色授权展示已选权限及来源；保存时携带版本号与完整权限 ID 集合；权限依赖按 PRD 4.2 联选。
- **不在本模块**：用户与角色的绑定（见 `user-plan.md`）、权限目录维护只能通过迁移/版本发布（见 `permission-plan.md`）、登录会话（见 `auth-plan.md`）。

## 架构设计

### 后端

- `src/modules/role/api.py`：角色 CRUD 与 `PUT /roles/{id}/permissions`；写操作要求超级管理员；读接口要求 `role:list`。
- `src/modules/role/service.py`：字段校验、内置角色保护、权限 ID 合法性/依赖校验、版本检查、管理员数量保护、影响人数计算、事务提交。
- `src/modules/role/repository.py`：角色列表分页/搜索、成员数统计、权限集合加载；提供明确的关联表读写方法。
- `src/modules/role/schema.py`：角色名称/描述/编码与权限 ID 集合、版本字段；响应包含 `is_builtin`、`version`、成员数、权限模块/状态摘要（按查看权裁剪）。
- 权限校验：每个写接口在路由策略层校验管理员专属权限；在服务层再次核对管理员角色，保证即使数据库遗留错误关联也无法越权。
- 并发：角色写请求校验读取时的 `roles.version`；成功后递增 `roles.version` 和全局 `rbac_state.revision`；冲突返回 409 并要求客户端重新读取角色当前信息，不能用全局 revision 代替行级版本。
- 删除/清空约束：有成员角色返回 409；清空用户角色需二次确认并再次检查管理员保护；内置角色删除直接拒绝。
- 审计：角色创建、更新、删除、权限变更及拒绝事件交给 `audit-plan.md` 的事件写入；授权变更记录差异而不是明文凭证。

### 前端

- `app/src/pages/system/Roles.tsx`：角色列表、搜索/分页、创建/编辑/删除、权限分配抽屉/对话框、受影响人数和差异确认。
- `app/src/services/api/system.ts`、`app/src/services/system.ts`：角色接口与错误处理；保存失败 409 后重新加载，不静默覆盖。
- 权限分配组件：按模块分组展示权限，联选查看权依赖，取消查看权时列出受影响项；权限码只读展示，不提供权限目录的新建/编辑/删除入口。
- 权限快照与路由：无 `role:list` 时不加载角色数据；无写权限时隐藏/禁用写入口，服务端仍强制校验。

## UI 设计（页面设计）

| 页面 | 路由 | 访问条件 | 关键内容与状态 |
|---|---|---|---|
| 角色管理列表 | `/system/roles` | `role:list` | 角色名称/编码、内置标记、成员数、权限数、描述、创建/编辑/删除（按权限与内置标记控制） |
| 角色编辑与组合授权 | `/system/roles` 内弹窗/抽屉 | `role:update` 且为超级管理员 | 基本信息、权限分组多选、依赖联选提示、受影响用户数、变更前后差异、保存/取消 |
| 权限分配保存冲突 | 同上 | 同上 | 版本冲突显示 409，提示重新加载并保留用户输入的安全内容，不自动覆盖 |
| 删除角色确认 | 同上 | `role:delete` 且为超级管理员 | 已分配角色时显示 409/受影响人数并阻止删除；无成员时二次确认 |
| 无权限 | `/system/roles` | 无 `role:list` | 无权页 + 返回工作台，不请求角色列表 |

- 静态原型：更新 `docs/ui/v9_system.html` 的角色管理状态，包含多角色/权限多选、依赖联选、差异确认和 409 冲突状态；使用 HTML + CSS + JavaScript，桌面 12 栅格，符合现有设计规范，不接真实接口。
- 角色编码创建后只读展示；`admin` 角色的权限矩阵只读且不可删除；所有禁用按钮都要说明原因。

## 数据库设计

### 概念模型（类图）

```mermaid
classDiagram
  class BaseModel {
    +BigInt id
    +DateTime created_at
    +DateTime updated_at
  }
  class Role {
    +String code
    +String name
    +String description
    +Boolean is_builtin
    +Integer version
  }
  class Permission {
    +String code
    +String name
    +String description
    +String module
    +Boolean enabled
    +Boolean assignable
  }
  class RolePermission {
    +BigInt role_id
    +BigInt permission_id
  }
  class UserRole {
    +BigInt user_id
    +BigInt role_id
  }
  BaseModel <|-- Role
  BaseModel <|-- Permission
  Role "1" --> "*" RolePermission : grants
  Permission "1" --> "*" RolePermission : granted_by
  Role "1" --> "*" UserRole : assigned_to
```

### 物理模型（ER 模型）

```mermaid
erDiagram
  ROLES ||--o{ ROLE_PERMISSIONS : grants
  PERMISSIONS ||--o{ ROLE_PERMISSIONS : includes
  ROLES ||--o{ USER_ROLES : assigned
  ROLES {
    BIGINT id PK
    VARCHAR code UK
    VARCHAR name
    VARCHAR description
    BOOLEAN is_builtin
    INTEGER version
    DATETIME created_at
    DATETIME updated_at
  }
  PERMISSIONS {
    BIGINT id PK
    VARCHAR code UK
    VARCHAR name
    VARCHAR description
    VARCHAR module
    BOOLEAN enabled
    BOOLEAN assignable
    DATETIME created_at
    DATETIME updated_at
  }
  ROLE_PERMISSIONS {
    BIGINT role_id PK,FK
    BIGINT permission_id PK,FK
  }
  USER_ROLES {
    BIGINT user_id PK,FK
    BIGINT role_id PK,FK
  }
```

- `roles` 保留 `code` 唯一约束；新增 `is_builtin`（内置角色保护）与 `version`（并发授权检查）。
- `role_permissions`、`user_roles` 保留复合主键防止重复；补充按 `permission_id`、`role_id` 的反向索引，以支持权限影响人数和角色成员统计。
- 权限目录只能由版本迁移/开发发布更新（`enabled`/`assignable` 控制可用与可分配）；不在角色页面增删权限定义。`admin` 角色的全权由角色语义保证，不依赖可被修改的组合。
- `roles.version` 用于角色记录的乐观并发；`/users/me` 的 `authz_version` 来自全局 `rbac_state.revision`（`permission-plan.md`），不混用。
- 角色成员关系与审计主体标识分离，删除角色不删除审计记录和业务数据；升级迁移的旧角色映射详见 `permission-plan.md` 的迁移约束。

## 接口与权限

| 请求 | 必需条件 | 说明 |
|---|---|---|
| `GET /roles`、`GET /roles/search`、`GET /roles/{id}` | `role:list` | 返回角色、成员数、权限摘要；不泄露成员明细给无 `user:list` 的用户 |
| `POST /roles` | `role:create` 且 admin | 角色编码唯一、创建后不变；默认权限为空或由界面选择 |
| `PUT /roles/{id}` | `role:update` 且 admin | 仅可改名称/描述；携带权限字段整单拒绝；内置角色编码/名称和 admin 全权不可改 |
| `DELETE /roles/{id}` | `role:delete` 且 admin | 内置角色/有成员角色拒绝；返回 409 及受影响人数 |
| `PUT /roles/{id}/permissions` | `role:assign_permission` 且 admin | 完整权限集合 + version；依赖整单校验；成功返回新版本 |

## 后续实施任务

### Task 1: 角色与组合授权数据模型

**Files:** 修改 `src/modules/role/model.py`、`permission/model.py`、`alembic/versions/<rev>_role_versioning.py`；测试 `test/rbac/test_role_schema.py`。

**Interfaces:** 产出 `roles.is_builtin/version`、`permissions.module/enabled/assignable`、关联表索引与 `rbac_state.revision`（与 `permission-plan.md` 共用）。

- [ ] Step 1: 先写唯一约束、复合主键、索引、外键及读取 `permission-plan.md` 种子后的四角色/默认矩阵失败测试（本模块不重复写入种子）；运行得到失败。
- [ ] Step 2: 实现模型/迁移并验证临时库 upgrade → downgrade → upgrade；种子角色、权限和默认授权由 `permission-plan.md` Task 2 独占创建。
- [ ] Step 3: 核对存量角色成员与权限不丢失；迁移重复执行不得重复建角或扩权。

### Task 2: 角色生命周期与并发授权

**Files:** 修改 `src/modules/role/api.py`、`service.py`、`repository.py`、`schema.py`；测试 `test/rbac/test_roles.py`。

**Interfaces:** 角色 CRUD/组合授权错误码 401/403/409/422；`version` 随写操作递增；管理写操作仅 admin。

- [ ] Step 1: 写失败测试覆盖：内置角色保护、角色编码唯一/不可改、有成员删除 409、版本冲突 409、`PUT /roles/{id}` 携带权限字段整单拒绝、权限依赖/未知码/管理员专属码整单拒绝、最后管理员与管理员自改保护；运行得到失败。
- [ ] Step 2: 在事务内按“锁操作者/目标 → 校验版本与管理员数量 → 替换完整权限集合 → 写审计”的顺序实现。
- [ ] Step 3: 运行 `pytest test/rbac/test_roles.py -q`，并验证错误操作后权限与成员关系完全不变。
- [ ] Step 4: 联调授权即时生效：角色权限提交后下一请求按新规则判定，无需重新登录。

### Task 3: 角色管理界面与静态原型

**Files:** 修改 `app/src/pages/system/Roles.tsx`、`app/src/services/api/system.ts`、`app/src/services/system.ts`；静态原型 `docs/ui/v9_system.html`。

**Interfaces:** 使用角色列表/详情/成员数/权限分组接口；保存请求带 version 与完整权限 ID 集合；错误按状态呈现。

- [ ] Step 1: 更新 `docs/ui/v9_system.html` 角色管理静态状态：权限多选、依赖提示、差异/人数确认、内置角色只读、409 冲突。
- [ ] Step 2: 接入真实 API，验证权限快照驱动的创建/编辑/删除/授权按钮；失败后不丢失安全输入。
- [ ] Step 3: 验证普通角色/无权限用户访问角色页和管理 API 的 403 行为。
- [ ] Step 4: 使用真实后端完成 AT-10、AT-11 的前端场景并做回归。

## 验收

- 覆盖 PRD 4.1 的四内置角色与默认矩阵、AT-08（权限来源/并集）、AT-10（并发/已分配角色/非法权限）、AT-11（管理员保护）中与角色模块有关的条目。
- 升级迁移、legacy_operator 映射与 AT-14 由 `permission-plan.md` 的迁移任务统一定义，本模块需在验收中联调。
- 所有写入核对审计事件、版本号、原子性与无副作用；不通过非 admin 途径获得管理员专属管理权。
- 本计划书本身属于项目文档产物，提交前须通过 AI-Review-Agent 与 My-Review-Agent 并行双审，commit message 由用户指定。
