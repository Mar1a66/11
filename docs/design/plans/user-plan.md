# 用户模块（user）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 实现可由超级管理员完成账号创建、角色分配、启用/禁用、重置密码、编辑与删除，并保证账号生命周期与在线会话、审计记录一致。

**Architecture:** 前后端分离。后端沿用 user/role 模块的 API → Service → Repository → SQLAlchemy 分层，用户读写与 `user_roles` 关联在一个事务内完成；安全规则在服务层执行，并由路由策略保证权限。前端 PC 端复用系统管理的 React 页面，展示管理员专属操作和用户可见状态。

**Tech Stack:** React 19 + TypeScript + Vite（仅 PC Web）；Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；MySQL/SQLite、Redis/fakeredis、Alembic。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 3.1、4、5、6.1、6.2、7、8、9 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 架构固定：前后端分离，不是单体；前端 React 生态，仅 PC Web；不做鸿蒙、Android、iOS、微信小程序等移动端。
- 后端使用 Python 3.13 + FastAPI + SQLAlchemy + Pydantic；路由统一 `/api/v1`；响应保留 `{code, message, data}`。
- 授权逐请求读取数据库；多角色权限取并集；`admin` 固定拥有全部权限；权限码精确匹配，不识别通配符。
- 未登录/失效返回 HTTP 401，无权限返回 HTTP 403；拒绝不得产生业务写入、外部请求或文件变更。
- 账号创建、编辑、启停用、删除、重置密码、分配角色的权限码 `user:create/update/delete/status/reset_password/assign_role` 为管理员专属，不绑定给普通角色；`user:list` 等只读权限可按 PRD 4.2 委派。
- 密码规则按 `auth-plan.md` 与 PRD 3.2 执行（15～128 个 Unicode 码点、NFC、Argon2id、禁止弱密码/用户名/当前密码）；不能继续沿用“现行”规则。
- 角色授权变更须校验版本；任何操作不得使启用的超级管理员数量归零，且包含并发操作。
- 不新增公开注册、SSO、MFA、部门/租户或记录级权限；本阶段交付物只有 Markdown 计划书。
- 后续实现产物必须遵循 `CLAUDE.md` 中 `rongchuang-review-commit-push` 的双审、用户指定 commit message、本地提交和 GitHub 推送流程。

## Review Focus

1. 两个超级管理员并发撤销对方角色/禁用对方时，系统必须始终保留至少一个启用的超级管理员（AT-11）。
2. 管理员禁用、删除或通过管理页重置本人时，系统必须拒绝；清空本人角色同样不得导致无管理员可用（AT-11）。
3. 创建账号时出现重复用户名/邮箱、无效角色或不存在的角色，账号与角色关系不得留下半成品（AT-01）。
4. 删除有历史业务数据（如 Agent、知识库）的用户时，不得级联删除业务数据，审计主体仍可追溯（AT-14）。
5. 用户角色写入与其他管理员操作并发时，版本冲突必须返回 409 并刷新版本，不得静默覆盖；被禁用用户的所有旧会话必须立即失效（AT-06、AT-10）。

## 模块范围

- **账号 CRUD**：创建、搜索/分页/详情、仅允许修改邮箱并保持用户名；删除前必须先禁用并二次确认（PRD 3.1）。
- **状态与重置**：启用/禁用立即影响登录与会话；禁用撤销全部会话，重新启用不恢复旧令牌；管理员重置密码后撤销全部会话并强制下次登录改密。
- **角色分配**：`PUT /users/{id}/roles` 使用完整角色 ID 集合、去重、原子替换，并携带读取时的版本；角色集合允许为空，清空必须二次确认；仅 admin 可授予或撤销其他账号的 `admin` 角色且需二次确认；向用户展示角色名称及权限来源。
- **管理员边界**：仅超级管理员执行用户创建/编辑/启停用/删除/重置密码/分配角色；`admin` 自改角色、自禁、自删、管理页重置本人密码禁止。
- **UI**：`/system/users` 用户管理页；不涉及登录页（见 `auth-plan.md`）。

## 架构设计

### 后端

- `src/modules/user/api.py`：`GET /users`、`GET /users/search`、`GET /users/{user_id}`、`POST /users`、`PUT /users/{user_id}`（仅邮箱与 version）、`PUT /users/{user_id}/status`、`POST /users/{user_id}/reset-password`、`PUT /users/{user_id}/roles`、`DELETE /users/{user_id}`；`GET /users/{id}/roles` 供详情查询。
- `src/modules/user/service.py`：建号与角色绑定事务、密码状态、状态切换、删除前状态检查、角色集合校验、版本检查、管理员保护；只通过 repository 访问表。
- `src/modules/user/repository.py`：`users` / `user_roles` 查询；列表默认过滤/搜索字段与现有实现一致。
- `src/modules/user/schema.py`：创建字段 `username`、`email`、`password`、`role_ids`；编辑只接受 `email`、`version`；状态接口接受 `is_active`、`version`；重置接受 `temporary_password`、`version`。
- 与认证模块的边界：账号变更后调用认证模块的“撤销全部会话/递增 session_epoch”入口；`must_change_password` 在创建、重置和迁移标记时置 true。共享的会话字段见 `auth-plan.md`。
- 并发与保护：用户角色、启停用和删除在事务内检查与操作者相关的最后管理员约束；冲突返回 409，版本不一致返回 409；不得以通用编辑字段绕过状态/恢复角色等独立操作权限。
- 所有成功/失败的管理事件调用审计事件写入（`audit-plan.md`）。

### 前端

- `app/src/pages/system/Users.tsx`：分页用户列表、关键词搜索、角色多选展示、账号状态、最近登录时间、创建/编辑弹窗、启停用开关、重置密码、删除确认。
- `app/src/services/api/system.ts` 与 `app/src/services/system.ts`：用户 CRUD、状态、重置、角色分配；错误响应按 HTTP 401/403/409/422 分别展示。
- 按钮显示与禁用：只有具备 `user:create` 等权限且为超级管理员时展示写操作；管理员对本人禁用/删除/通过管理页重置的按钮禁用并给出原因；`user:list` 可只读委派。
- 列表数据在权限刷新、切页、聚焦和失权后按共享权限快照规则处理；无查看权时不请求用户数据。

## UI 设计（页面设计）

| 页面 | 路由 | 权限/访问条件 | 关键内容与状态 |
|---|---|---|---|
| 用户管理 | `/system/users` | `user:list` 可见；写操作默认仅 admin | 搜索、分页、用户名、邮箱、角色（多角色）、启用状态、最近登录；创建/编辑/分配角色/重置密码/启停用/删除 |
| 创建/编辑用户弹窗 | `/system/users` 内 | 分别需 `user:create` / `user:update` 且为 admin | 创建时必须至少一个有效角色；编辑仅更新邮箱且不使用角色字段；角色分配允许清空但须二次确认；密码输入不回填；错误时保留输入但清空密码 |
| 状态与重置确认 | `/system/users` 内 | 对应管理员专属权限 | 禁用/启用二次确认；管理员设置受控临时密码（`temporary_password`），成功后不返回/不回显明文到列表；用户旧会话失效 |
| 无权限提示 | `/system/users` | 已登录但无 `user:list` | 显示无权页并返回工作台，不请求用户列表 |

- 静态原型：更新 `docs/ui/v9_system.html` 的用户管理区，补齐多角色、账号状态、最近登录、管理员保护提示和禁用/删除确认；使用 HTML + CSS + JavaScript，桌面 12 栅格，不接真实 API。
- 角色选择器只加载当前操作者有权查看的角色；无角色查看权时按 PRD 的“已关联但内容受限”处理，编辑时保留原值。
- 所有管理操作展示 loading、失败错误、409 版本冲突后刷新、422 字段错误；用户可见 API 只返回本人令牌，不返回其他用户的值。

## 数据库设计

### 概念模型（类图）

```mermaid
classDiagram
  class BaseModel {
    +BigInt id
    +DateTime created_at
    +DateTime updated_at
  }
  class User {
    +String username
    +String email
    +String hashed_password
    +Boolean is_active
    +Boolean is_superuser
    +DateTime last_login
    +Boolean must_change_password
    +Integer version
    +Integer session_epoch
    +DateTime locked_until
    +JSON failed_at_json
  }
  class Role {
    +String code
    +String name
    +String description
    +Boolean is_builtin
    +Integer version
  }
  class UserRole {
    +BigInt user_id
    +BigInt role_id
  }
  class AuthSession {
    +String sid_hash
    +BigInt user_id
    +Integer epoch
    +DateTime expires_at
    +DateTime revoked_at
  }
  BaseModel <|-- User
  BaseModel <|-- Role
  User "1" --> "*" UserRole : assigned
  Role "1" --> "*" UserRole : includes
  User "1" --> "*" AuthSession : owns
```

### 物理模型（ER 模型）

```mermaid
erDiagram
  USERS ||--o{ USER_ROLES : has
  ROLES ||--o{ USER_ROLES : includes
  USERS ||--o{ AUTH_SESSIONS : owns
  USERS {
    BIGINT id PK
    VARCHAR username UK
    VARCHAR email UK
    VARCHAR hashed_password
    BOOLEAN is_active
    BOOLEAN is_superuser
    DATETIME last_login
    BOOLEAN must_change_password
    INTEGER version
    INTEGER session_epoch
    DATETIME locked_until
    JSON failed_at_json
    DATETIME created_at
    DATETIME updated_at
  }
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
  USER_ROLES {
    BIGINT user_id PK,FK
    BIGINT role_id PK,FK
  }
  AUTH_SESSIONS {
    VARCHAR sid_hash PK
    BIGINT user_id FK
    INTEGER epoch
    DATETIME issued_at
    DATETIME expires_at
    DATETIME revoked_at
  }
```

- `users`、`roles`、`user_roles` 沿用现有主键与关联结构；`auth_sessions` 按 `auth-plan.md` 新增，不假设当前代码已存在。`user_roles` 复合主键防重复，建议补充按 `role_id` 的反向索引以支持角色成员统计。
- `users.version` 是账号记录的乐观并发版本；`/users/me` 的 `authz_version` 取 `rbac_state.revision`，两者不混用。
- `users.version` 用于防止角色/资料并发覆盖；`must_change_password`、禁用状态与 `session_epoch` 共同保证会话撤销；`is_superuser` 仅作兼容字段，不独立授予权限。
- 账号删除不级联 Agent、知识库等业务数据，只解除角色关系、撤销会话并保留审计主体标识；禁止重新启用已删除用户的旧令牌。
- 新字段与迁移的字段名、类型、索引见 `auth-plan.md` 的 `users` 定义；本模块不重复创建该表。

## 接口与权限

| 请求 | 必需条件 | 说明 |
|---|---|---|
| `GET /users`、`GET /users/search`、`GET /users/{id}`、`GET /users/{id}/roles` | `user:list`（管理员可委派只读） | 不返回密码哈希；详情中的角色/权限来源按 PRD 4.2 裁剪 |
| `POST /users` | `user:create` 且 admin | 请求含初始密码与 `role_ids`，建号与角色关系原子成功/回滚 |
| `PUT /users/{id}` | `user:update` 且 admin | 仅邮箱与 version；用户名固定 |
| `PUT /users/{id}/status` | `user:status` 且 admin | 禁用立即撤销全部会话；启用不复活旧令牌 |
| `POST /users/{id}/reset-password` | `user:reset_password` 且 admin | 设置合规临时密码、清除失败锁定、标记 `must_change_password` |
| `PUT /users/{id}/roles` | `user:assign_role` 且 admin | 完整 ID 集合、去重、版本校验、原子替换；允许空集但清空需二次确认；授予/撤销 admin 角色需二次确认，保留至少一个启用管理员 |
| `DELETE /users/{id}` | `user:delete` 且 admin | 必须先禁用并二次确认；不级联删除业务数据 |
| `GET /users/me` | 已登录 | 由 user 模块 `src/modules/user/api.py` 提供；认证依赖校验会话，`permissions`/`authz_version` 由授权策略计算；不受 `user:list` 限制 |

## 后续实施任务

### Task 1: 用户账号数据模型与迁移

**Files:** 修改 `src/modules/user/model.py`、`src/modules/user/schema.py`；创建/修改 `alembic/versions/<rev>_user_lifecycle.py`；测试 `test/rbac/test_user_model.py`。

**Interfaces:** 产出 `users` 新字段、`user_roles` 复合主键与反向索引；依赖 `Role`/`AuthSession` 定义。

- [ ] Step 1: 先写模型/迁移断言：用户名与邮箱唯一、版本非空、角色关联复合主键、索引存在；运行得到失败。
- [ ] Step 2: 实现 model/schema/迁移；在临时库执行 upgrade → downgrade → upgrade。
- [ ] Step 3: 用存量数据库副本验证用户、角色关系不丢失；禁止以删库或重建用户表的方式修复迁移失败。

### Task 2: 账号管理 API 与管理员保护

**Files:** 修改 `src/modules/user/api.py`、`service.py`、`repository.py`、`schema.py`；测试 `test/rbac/test_users.py`。

**Interfaces:** 使用 `PageResult`、`ResponseSchema`；错误返回 409（冲突/版本/最后管理员）、422（字段校验）、403（管理员保护/无权限）。

- [ ] Step 1: 写失败测试覆盖创建成功与冲突回滚、仅邮箱编辑、禁用撤销会话、启用不复活令牌、创建/删除/重置权限、管理员自操作拒绝、最后一个管理员保护并发、角色版本冲突、清空角色二次确认及零角色用户不损坏、授予/撤销 admin 角色需二次确认且仅 admin 可执行、管理员专属权限不可绑定普通角色、`GET /users/me` 返回本人角色/权限/授权版本且受限会话裁剪；运行得到失败。
- [ ] Step 2: 实现服务与路由；使用“先锁操作者与目标、再校验 admin 数量、最后写”的同一事务顺序。
- [ ] Step 3: 与认证模块联调会话撤销/`session_epoch`；与审计模块联调成功/拒绝事件。
- [ ] Step 4: 运行 `pytest test/rbac/test_users.py -q`，逐条验证无部分写入与 401/403/409 状态。

### Task 3: 用户管理界面与静态原型

**Files:** 修改 `app/src/pages/system/Users.tsx`；修改 `app/src/services/api/system.ts`、`app/src/services/system.ts`；静态原型 `docs/ui/v9_system.html`；测试/人工验收 `docs/design/plans` 对应验收项。

**Interfaces:** 用户表单字段与 `UserCreate`/`UserUpdate` 对齐；角色多选返回角色 ID 与名称/编码；错误展示按 HTTP 状态分类。

- [ ] Step 1: 更新 `docs/ui/v9_system.html` 的用户管理静态状态（多角色、状态、最近登录、管理员保护、授予/撤销 admin 的二次确认弹窗）。
- [ ] Step 2: 接入真实接口，处理搜索/分页、角色分配、禁用/启用、重置密码、删除成功后的列表与权限快照刷新。
- [ ] Step 3: 验证普通角色直接访问 `/system/users` 或调用管理 API 的 403 行为；无权限时不调用业务数据接口。
- [ ] Step 4: 使用真实后端 `VITE_USE_MOCK=false` 完成 AT-01、AT-06、AT-10、AT-11 相关前端场景。

## 验收

- 覆盖 PRD AT-01（建号/角色成功与失败回滚）、AT-06（禁用/重置/改密后的会话）、AT-10（重复/版本/非法角色）、AT-11（管理员保护与并发）、AT-14（升级回归）中与用户模块相关的条目。
- 升级迁移、旧角色映射和 AT-14 的完整任务见 `permission-plan.md`；用户模块需联调旧账号过期、禁用/撤权结果和迁移后的首次改密。
- 核验所有管理写操作仅默认 admin 可得，只读委派仍受服务端逐请求授权；审计记录与业务变更同事务或按 PRD 7 的失败策略保存。
- 本计划书本身属于项目文档产物，提交前须通过 AI-Review-Agent 与 My-Review-Agent 并行双审，commit message 由用户指定。
