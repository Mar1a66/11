# 权限与授权策略模块（permission）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 用统一权限码目录和路由策略实现逐请求授权，并让前端菜单、路由、按钮按同一份服务端权限快照显示。

**Architecture:** 前后端分离。后端在 FastAPI 路由装配阶段登记“方法 + 路由模板 → 权限码/公开/本人”策略，请求进入业务前校验登录态和有效权限；权限目录由开发版本发布，后台只读。前端 React 通过 `/users/me` 获取内存权限快照，驱动菜单、路由和操作入口。

**Tech Stack:** React 19 + TypeScript + Vite（PC Web）；Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；MySQL/SQLite、Alembic。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 4.2、5、6.1、6.2、6.3、7 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 前后端分离，不是单体；前端 React 生态，仅 PC Web；不做任何移动端或小程序。
- 后端 Python + FastAPI + SQLAlchemy + Pydantic；路由前缀 `/api/v1`；成功响应保留 `code=200/message/data`。
- 服务端逐请求读取数据库权限：有效权限为多角色权限并集；`admin` 固定全权；权限码精确匹配、无通配符、未登记默认拒绝。
- 未登录/失效返回 HTTP 401；权限不足返回 HTTP 403；拒绝不得读业务数据、写库、写文件或发起外部请求。
- 会话/授权存储不可用时返回 HTTP 503 并停止受控操作；生产环境关闭公开接口文档或仅向超级管理员提供。
- 写入、测试等操作必须同时具有对应模块查看权；未知、停用、不可分配或缺少前置权限码的绑定整单拒绝。
- 前端隐藏只是体验措施；正式模式使用真实后端 `VITE_USE_MOCK=false`，不得回退 Mock。
- 不做行级/租户/部门隔离、公开注册、SSO、MFA、通用审计平台；本阶段只交付 Markdown 计划书。
- 后续实现产物遵循 `CLAUDE.md` 的 `rongchuang-review-commit-push` 流程，commit message 由用户指定。

## Review Focus

1. 没有登记权限码的受保护路由、通配码或停用码必须默认拒绝，不得因缺省配置而放行。
2. 仅有写入/测试权限但没有对应 `模块:list` 的绑定必须整单拒绝，原授权不变。
3. 前端隐藏按钮后直接调用 API 仍必须得到 403；失去查看权后页面必须清空数据并显示无权页。
4. 直接打开无权页面不得预取业务数据；权限快照刷新失败必须暂停受控操作而不是沿用旧权限。
5. `admin` 角色被删除、被削减或系统权限目录在线写接口恢复时必须阻止（AT-11、AT-12）。

## 模块范围

- **权限目录**：`GET /permissions`、`GET /permissions/search`、`GET /permissions/{id}` 使用 `permission:list`；移除权限目录创建、修改、删除三条写路由，旧调用返回 404/405。权限详情展示模块、启用状态、可分配标志和关联角色名称/编码。
- **路由授权**：现有 11 个模块共 76 条路由（含公开的登录与验证码）；移除权限目录 3 条写路由，新增 6 条接口，共 79 条模块接口（不含健康检查）；登录、验证码、健康检查公开，`/users/me` 为本人。具体映射以 PRD 6.1/6.2 与实施时的路由契约为准。
- **权限依赖与组合**：模块写/测试操作联选查看权；取消查看权列出受影响项；管理员专属码不能被普通角色绑定。
- **前端策略**：`/users/me` 返回 `roles`、`permissions`、`authz_version` 和改密标记；菜单、路由、按钮使用同一策略；401/403 分类处理。
- **权限码与默认分配（集中清单）**
  - 权限目录种子必须覆盖 PRD 6.1/6.2 全部操作码，特别补齐 `user:status`、`user:reset_password`、`audit:login_list`、`conversation:list`、`analytics:list`、`model:status`、`model:set_default`。
  - 管理员专属、不可绑定普通角色：`user:create/update/delete/status/reset_password/assign_role`、`role:create/update/delete/assign_permission`。
  - 默认仅 admin、可按角色委派：`user:list`、`role:list`、`permission:list`、`audit:login_list`、`model:status`、`model:set_default`。
  - 默认授予 `operator`：`conversation:list`、`analytics:list`；对应页面仅有前端入口，正式模式只显示未接入提示，不展示模拟数据或调用不存在的接口。
  - `permission:create/update/delete` 不再进入可分配目录（路由已移除）；无角色用户仍可登录并使用工作台、个人资料、个人设置和退出，`permissions=[]`，业务菜单隐藏。
  - `authz_version` 取 `rbac_state.revision`；`users.version`、`roles.version` 是行级乐观并发版本，不混用。
- **不在本模块**：角色/用户绑定（`role-plan.md`、`user-plan.md`）、登录创建（`auth-plan.md`）、业务模块状态机（各业务模块计划书）。

## 架构设计

### 后端

- 新建授权核心：`src/core/rbac/catalog.py` 定义 `模块:操作` 权限、公开/本人/管理员专属集合与路由键；`src/core/rbac/route.py` 以自定义 `APIRoute` 在业务处理器前校验；`src/core/rbac/policy.py` 计算权限并集与依赖规则。
- 启动校验：已完成挂载的 APIRoute 集合必须与策略目录完全一致，出现未知、重复或遗漏时中止启动；运行时不因缺省策略而放行。控制器/服务不信任前端传来的权限或用户 ID。
- 认证依赖：先执行令牌/会话/账号状态/改密限制校验，再解析目标路由权限；将冻结主体放入请求状态；业务路由不重复解析令牌。
- 权限读取：单次请求按用户联查角色和权限并集，避免按角色循环查询；`admin` 角色直接得到全部权限；管理变更提交后的下一请求即生效，无需等待令牌过期。
- `/users/me` 返回的 `authz_version` 来自 `rbac_state.revision`；无角色用户返回空权限，不拒绝登录。前端 `conversation:list`/`analytics:list` 页面在没有真实服务时只渲染未接入提示。
- 接口变更：权限目录写路由移除；权限详情增加模块、状态、可分配、关联角色摘要；其他业务路由接口路径不变。
- 错误约定：认证/授权失败返回真实 HTTP 401/403，响应保留结构，`code` 与 HTTP 状态一致；旧非权限业务异常维持原约定，避免连带回归。

### 前端

- `app/src/auth/`（AuthProvider、routePolicy、权限快照）管理 unknown/guest/restricted/ready/unavailable 状态；权限仅存内存，启动、登录、换页、聚焦、授权保存、403 时刷新 `/users/me`，前台每 30 秒刷新一次，隐藏暂停、恢复先校验。
- 路由、菜单、快捷入口、按钮共享 `routePolicy`；失权后卸载无权子组件并清空数据；页面刷新失败时暂停受控操作并显示重试，不自动重放写请求。
- `app/src/pages/system/Permissions.tsx` 改为只读列表/搜索/筛选/详情，隐藏新建、编辑、删除入口；关联角色摘要不暴露成员明细。
- 请求客户端区分 401 与 403：401 清本地令牌回登录；403 保留会话，按 `PASSWORD_CHANGE_REQUIRED` 或普通无权处理。

## UI 设计（页面设计）

| 页面 | 路由 | 访问条件 | 关键内容与状态 |
|---|---|---|---|
| 权限管理 | `/system/permissions` | `permission:list` | 模块筛选、编码/名称搜索、状态、可分配标志、关联角色；无新建/编辑/删除入口，无写操作 |
| 无权页 | 任意受保护路由 | 已登录但无页面权限 | 403、说明、返回工作台；不挂载业务子组件、不预取数据 |
| 菜单/工作台 | `/` 及公共布局 | 已登录 | 仅显示有权模块、卡片、快捷入口；无可见子项时隐藏分组；无任何业务权限时显示“暂无业务权限，请联系管理员” |
| 权限刷新状态 | 全局 | 权限服务不可用 | 暂停受控操作、显示重试、不展示模拟数据 |

- 静态原型：更新 `docs/ui/v9_system.html` 的权限页为只读视图，并在现有页面原型中标注无权/加载/权限变更状态；使用 HTML + CSS + JavaScript，沿用 240px 侧栏与桌面 12 栅格。
- 权限码以标签展示，支持按模块筛选；不得在原型中保留权限写按钮或模拟写接口。

## 数据库设计

### 概念模型（类图）

```mermaid
classDiagram
  class Permission {
    +BigInt id
    +String code
    +String name
    +String description
    +String module
    +Boolean enabled
    +Boolean assignable
  }
  class Role {
    +BigInt id
    +String code
    +String name
    +Boolean is_builtin
    +Integer version
  }
  class RolePermission {
    +BigInt role_id
    +BigInt permission_id
  }
  class RbacState {
    +Integer id
    +Integer revision
    +String migration_version
  }
  class RbacLegacyGrant {
    +BigInt migration_id
    +String legacy_role
    +String legacy_code
    +String mapped_code
    +String reason
  }
  Role "1" --> "*" RolePermission : grants
  Permission "1" --> "*" RolePermission : assigned
```

### 物理模型（ER 模型）

```mermaid
erDiagram
  PERMISSIONS ||--o{ ROLE_PERMISSIONS : includes
  ROLES ||--o{ ROLE_PERMISSIONS : grants
  PERMISSIONS {
    BIGINT id PK
    VARCHAR code UK
    VARCHAR name
    VARCHAR description
    VARCHAR module
    BOOLEAN enabled
    BOOLEAN assignable
  }
  ROLE_PERMISSIONS {
    BIGINT role_id PK,FK
    BIGINT permission_id PK,FK
  }
  RBAC_STATE {
    INTEGER id PK
    INTEGER revision
    VARCHAR migration_version
  }
  RBAC_LEGACY_GRANTS {
    BIGINT migration_id PK
    VARCHAR legacy_role
    VARCHAR legacy_code
    VARCHAR mapped_code
    VARCHAR reason
  }
```

- `permissions.code` 唯一；`enabled`、`assignable` 由迁移控制，后台不提供在线修改。权限目录新增、修改、删除只出现在版本迁移/初始化数据中。
- `rbac_state` 为单行（`id=1`），`revision` 作为授权版本，用于并发编辑和管理变更串行化；不把其放入 JWT 作为身份凭证。
- `role_permissions` 使用复合主键并补按权限反向索引；`rbac_legacy_grants` 仅迁移工具可写、运行时不参与鉴权。角色/权限实体与 `role-plan.md` 保持一致。
- 权限快照不落库到用户/JWT，服务端每次请求从 `users`→`user_roles`→`roles`→`role_permissions`→`permissions` 读取并求并集。

## 接口与权限

| 请求 | 条件与结果 |
|---|---|
| `GET /permissions`、`GET /permissions/search`、`GET /permissions/{id}` | `permission:list`；返回权限码、模块、状态、可分配和关联角色摘要 |
| `POST /permissions`、`PUT /permissions/{id}`、`DELETE /permissions/{id}` | 路由移除，返回 404/405，不产生数据变化 |
| `GET /users/me` | 登录后返回 `roles`、`permissions`、`authz_version`、`must_change_password` 等本人信息 |
| 79 条既有/新增路由 | 按 PRD 6.1/6.2 登记权限码或公开/本人；未登记接口不得上线，拒绝返回 401/403 |

**默认角色对照**：`admin` 全部权限；`developer`、`operator`、`user` 的默认操作按 PRD 4.1，系统管理权限默认仅 `admin`。所有写操作权限码的默认分配与角色模块初始化保持一致。

## 升级、迁移与回退（PRD §8 / AT-14）

- 迁移前暂停授权写入，备份数据库和应用版本，导出账号、角色、权限关系及差异预览；先在副本演练并验证可恢复；禁止以自动删库或重建路径修复失败。
- 管理员前置校验 `admin` 与 `is_superuser`、内置编码冲突和启用管理员数量；不一致时中止。保留管理员标识，升级时撤销所有旧令牌；生产首个管理员使用受控临时密码，已知演示凭证上线前必须替换。
- 存量授权：原 `operator` 保留 ID 和成员，迁为自定义 `legacy_operator`，仅保留原有实际可委派操作；新建标准 `operator` 不自动分配；原管理员映射到内置超级管理员；原自定义角色保留 ID、名称和成员，不自动追加默认权限。
- 权限转换：同名有效码沿用；旧 `role:assign` 仅映射到管理员的 `user:assign_role`；旧业务通配码仅展开为该模块既有明确操作，不自动赋予 `model:status`、`model:set_default`，`model:*` 不延伸到供应商；非管理员旧管理写权、未识别码、缺少前置查看权的绑定进入差异清单，默认不授予。保留旧码及关系的只读归档，禁止运行时识别通配符；存在待核准差异时暂停切换。
- 上线与回退：存量用户下次登录要求改密；重复执行不重复建角、扩权或再次强制已完成改密的用户；对比迁移前后成员、权限、业务数据和管理员可登录性，回归通过后再开放写入。切换前失败在隔离环境回滚事务或恢复经验证备份并保持旧会话失效；开放写入后失败先停服、冻结写入并保存增量，保留新密码哈希、禁用、撤权及会话撤销结果；旧程序不兼容新规则时只能离线恢复，禁止用旧库覆盖增量或恢复旧密钥。

## 后续实施任务

### Task 1: 路由权限目录与执行层

**Files:** 创建 `src/core/rbac/catalog.py`、`route.py`、`policy.py`；修改 `src/main.py`、`src/core/deps.py`；测试 `test/rbac/test_route_policy.py`、`test/rbac/test_permissions.py`。

**Interfaces:** 输入 HTTP 方法 + 路由模板，输出公开/本人/权限码/管理员专属之一；产出冻结请求主体和统一 401/403 错误。

- [ ] 先写测试：79 条路由全部登记、无重复/遗漏、未知路由拒绝、通配码/停用码不放行、admin 全权、普通角色取并集、权限更新下一请求生效、认证/授权存储不可用返回 503、生产环境文档访问关闭、无角色用户返回空权限、`authz_version` 来自 `rbac_state.revision`。
- [ ] 实现目录与自定义路由处理、启动集合校验；运行测试通过。
- [ ] 用 HTTP 实例验证 401/403/503/200 状态及拒绝无副作用，并接入各模块 API。

### Task 2: 权限目录只读与依赖规则

**Files:** 修改 `src/modules/permission/api.py`、`service.py`、`repository.py`、`schema.py`；修改 `alembic/versions`、`init_data.py`（本任务独占权限目录、四内置角色和默认授权的种子）；测试 `test/rbac/test_permission_catalog.py`。

**Interfaces:** 权限读取响应含模块、状态、可分配、关联角色摘要；权限写路由从 APIRouter 移除；角色授权依赖校验在保存角色权限时复用。

- [ ] 先写测试：三条权限写路由返回 404/405；读接口受 `permission:list` 控制；未知/停用/不可分配/缺少查看权依赖整单拒绝；种子包含集中清单列出的用户/审计/对话/统计/模型额外权限码，且管理员专属码不可绑定普通角色。
- [ ] 实现接口、字段迁移，并作为唯一 owner 写入权限目录、四内置角色和默认授权；运行测试并验证角色授权页面读取关联角色摘要。
- [ ] 校验旧客户端调用权限写接口无数据变化，记录拒绝审计。

### Task 3: 前端权限快照与只读权限页

**Files:** 创建/修改 `app/src/auth/`；修改 `app/src/App.tsx`、`app/src/layouts/DashboardLayout.tsx`、`app/src/pages/system/Permissions.tsx`、`app/src/services/system.ts`、`app/src/services/api/system.ts`；静态原型 `docs/ui/v9_system.html`。

**Interfaces:** `AuthProvider` 提供权限状态；`routePolicy` 对菜单/路由/按钮返回允许/隐藏/无权；`authz_version` 变化触发快照刷新。

- [ ] 更新 `docs/ui/v9_system.html` 权限页只读状态与全局无权/刷新失败提示。
- [ ] 接入 `/users/me`、401/403 处理、菜单/路由/按钮显隐及失权重载；验证无权限直达页面不请求业务数据、后端仍强制 403。
- [ ] 用真实后端完成权限目录只读与 AT-07、AT-08、AT-09、AT-12 相关前端场景，运行回归并检查无 Mock 回退。
- [ ] 验证 `conversation:list`/`analytics:list` 默认 operator 可见但页面只显示未接入提示；无角色用户仅见工作台/个人功能；权限快照刷新失败时暂停操作。

### Task 4: 升级、迁移与回退（PRD §8 / AT-14）

**Files:** 创建/修改 `src/core/rbac/migration.py`、`alembic/versions/<rev>_rbac_data.py`、`test/rbac/test_migration.py`、`test/rbac/test_upgrade_backup.py`；修改 `init_data.py`、`bootstrap_db.py` 中失败即删库/重建的路径。

**Interfaces:** 迁移输入为备份/导出路径，输出账号/角色/权限差异清单、`rbac_legacy_grants` 记录和迁移状态；迁移必须幂等；运行器禁止破坏性重建。

- [ ] Step 1: 在数据库副本做备份/恢复、连续执行两遍升级、模拟中断与恢复；断言用户/角色/成员/权限/业务数据保留，重复执行不重复建角扩权、不再次强制改密、首次登录强制改密、旧令牌失效且旧会话不复活（AT-14）。
- [ ] Step 2: 实现 admin/is_superuser 前置核对、legacy_operator 迁移、通配码仅折叠为既有明确操作、旧 `role:assign` 仅管理员映射、未知/不可委派/缺前置查看权的差异清单和切换阻断；把尚未改密的存量用户 `must_change_password` 置 true，已完成改密的用户不重复置位；运行时禁止通配符。
- [ ] Step 3: 实现切换前回滚与开放写入后的停服/冻结/增量保留路径；测试失败不得调用自动删库/重建；校验新旧程序兼容边界与密钥轮换。

## 验收

- 对应 AT-07（无权限拒绝）、AT-08（角色并集与即时生效）、AT-09（失权/权限服务不可用）、AT-12（路由覆盖、无权限目录写入、越界字段）、AT-14（升级/迁移/回退）；核对 HTTP 状态、数据副作用和前端无权页。
- 本计划书本身属于项目文档产物，提交前须通过 AI-Review-Agent 与 My-Review-Agent 并行双审，commit message 由用户指定。
