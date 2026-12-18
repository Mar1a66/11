# 认证模块（auth）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 为辰光 Agent 平台实现登录、独立会话、密码生命周期、失败锁定与退出撤销，并让后续业务接口只认可服务端校验过的身份。

**Architecture:** 前后端分离。后端由 `/api/v1/auth`、用户与会话服务、JWT 校验依赖和 SQLAlchemy 模型组成；每次受保护请求都验证签名、有效期、会话记录、账号状态和会话代次。前端 React PC 端只负责展示登录/改密状态并调用接口，权限由服务端返回的快照驱动。

**Tech Stack:** React 19 + TypeScript + Vite（仅 PC Web）；Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；PyJWT/HS256、bcrypt（存量）与 Argon2id（新密码）、MySQL/SQLite、Redis/fakeredis、Alembic。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 3、5、6.1、6.2、7、8、9 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 架构固定：前后端分离，不是单体；前端 React 生态，仅 PC Web；不做鸿蒙、Android、iOS、微信小程序等移动端。
- 后端使用 Python 3.13 + FastAPI + SQLAlchemy + Pydantic；路由统一前缀 `/api/v1`，响应保留 `{code, message, data}`。
- 授权采用服务端逐请求读取数据库：用户有效权限为全部角色的权限码并集，`admin` 固定拥有全部权限；权限码精确匹配，不识别通配符。
- 未登录、令牌无效或会话失效返回 HTTP 401；已登录但对操作无权限返回 HTTP 403；拒绝不得产生业务写入、外部请求或文件变更。
- 新密码统一 NFC 后按 15～128 个 Unicode 码点校验，保留首尾空格，拒绝弱密码、用户名和当前密码；新密码使用 Argon2id，存量 bcrypt 只用于兼容验证，旧算法无法验证的长输入走受控重置且不截断。
- 验证码为 4 位字母数字，忽略大小写，签发满 300 秒失效，校验时原子消费；失败不累计密码错误。
- 会话固定 30 分钟、不滑动续期；退出只撤销当前会话，改密、重置、禁用撤销该账号全部会话；重启后锁定与撤销结果仍有效。
- 日志不得记录明文密码、验证码、完整令牌、签名密钥或会话原值。
- 不新增公开注册、SSO、MFA 或通用审计平台；本阶段交付物只有 Markdown 计划书。
- 后续实现产物必须遵循 `CLAUDE.md` 中 `rongchuang-review-commit-push` 的双审、用户指定 commit message、本地提交和 GitHub 推送流程。

## Review Focus

1. 同一验证码并发提交两次时，最多只能成功一次（对应 AT-04）。
2. 15 分钟内错 4 次后成功登录，计数应清零；锁定期间的尝试不得续期，重启后不得提前解锁（AT-05）。
3. 改密、重置密码或禁用账号后，旧令牌必须失效，重新启用也不能复活旧令牌（AT-06）。
4. 管理员禁用/删除账号后，该用户所有在线会话应立即不可继续使用，且不影响其他账号（AT-06、AT-11）。
5. 未知用户名、错误密码、验证码错误和账号不可用之间不应通过响应内容/差异耗时暴露账号存在性，审计记录需脱敏。

## 模块范围

- **登录（PRD 3.1）**：提交 `username`、`password`、`captcha_key`、`captcha_code`；先校验验证码，再校验账号、密码、锁定和启用状态，成功签发 JWT 与服务端会话。
- **强制改密（PRD 3.1）**：新建、管理员重置或迁移标记的账号获得受限会话；受限会话只能查询本人、改密和退出，业务接口返回 403 `PASSWORD_CHANGE_REQUIRED`。
- **日常改密**：已登录用户提交原密码、新密码；成功后撤销全部会话并重新登录。
- **退出与锁定**：退出只撤销当前会话；账号在滚动 15 分钟内连续 5 次有效验证码下的密码错误后锁定 15 分钟；锁定不撤销既有会话。
- **登录日志**：登录成功、失败、锁定、退出、改密、重置等事件由审计模块持久化（本模块只产生调用）。
- **不在本模块**：账号创建、角色分配、启用/禁用、管理员重置密码的界面与权限校验（见 `user-plan.md`）；验证码接口和 Redis 存储细节（见 `captcha-plan.md`）；角色/权限目录（见 `role-plan.md`、`permission-plan.md`）。

## 架构设计

### 后端

- `src/modules/auth/api.py`：`POST /auth/login`（公开）、`POST /auth/logout`（本人当前会话）、`PUT /users/me/password`（本人）。`GET /users/me` 的 HTTP 路由由 user 模块拥有（`src/modules/user/api.py`），本模块只提供会话身份校验。
- `src/modules/auth/service.py`：登录决策、会话签发、密码校验、锁定计数、改密编排；只通过仓储读写数据库，不直接拼装 HTTP 响应。
- `src/modules/auth/state.py`：`auth_sessions` 与账号锁定/代次的持久化操作；提供会话查询、撤销、过期判断。
- `src/modules/auth/events.py`：向审计模块写入登录/密码/退出事件，失败事件也必须持久化。
- `src/utils/password_utils.py`：保留旧 bcrypt 校验入口；新写入使用 Argon2id；`password_policy.py` 负责 NFC、长度 15～128、弱密码表、用户名/当前密码比较。
- `src/utils/jwt_utils.py`：HS256，载荷只含身份标识与会话标识（`sub`、`jti`、`iat`、`exp`），不写入角色/权限快照；密钥只从环境配置读取，缺失时拒绝签发。
- `src/core/deps.py`：身份依赖执行“令牌 → 会话 → 账号状态 → 改密限制”判断，返回冻结的请求主体。后续业务路由统一使用该依赖与路由策略。
- 登录流程：验证码校验并消费 → 读取账号/验证锁定 → 校验密码（含旧哈希兼容）→ 检查账号启用（不要求至少一个角色；无角色用户仍可登录，仅保留本人基础功能）→ 创建会话记录并签发 JWT → 清理密码失败计数 → 写成功事件。密码错误先持久化失败计数/锁定再返回 401，避免异常回滚计数。
- 令牌校验流程：签名和时间窗 → 会话摘要命中且未撤销/未过期 → 账号启用且 `session_epoch` 与签发时一致 → 返回主体；否则 401。受限会话在路由策略层进一步限制为目标路由和字段。
- 改密/重置/禁用的事务边界：业务状态和撤销全部会话在同一事务中提交；提交失败不能返回成功。会话表不保存明文令牌，仅存 `sid_hash`。
- 验证码与锁定的实现参数严格沿用 PRD 3.2；本模块不新造第二套验证码或 token 格式。
- 授权版本口径：`GET /users/me` 的 `authz_version` 取 `rbac_state.revision`（`permission-plan.md` 定义）；`users.version`、`roles.version` 是各记录自身的乐观并发版本，不混用。

### 前端

- `app/src/services/auth.ts`、`app/src/services/api/auth.ts`、`app/src/services/mock/auth.ts`：登录、验证码、改密、退出；正式模式只使用真实 API。
- `app/src/pages/Login.tsx`：用户名/密码/验证码、换一张、提交中状态、登录失败统一提示；成功时只接受站内相对回跳地址。
- 新增 `app/src/pages/ChangePassword.tsx`：强制改密与日常改密复用表单组件；强制状态下仅展示改密、退出和必要的本人信息。
- `app/src/components/AuthGuard.tsx` 与启动身份恢复：本地无令牌、401 或受限期访问业务路由时转到登录/改密；不得把改密受限用户挂载到业务页面。
- 会话失效统一处理：收到 401 清理本地令牌与内存中的身份/权限快照并跳转登录；收到 403 保留登录，按 `PASSWORD_CHANGE_REQUIRED` 或普通无权提示分别处理，不自动重放写请求。

## UI 设计（页面设计）

| 页面 | 路由 | 访问条件 | 关键内容与状态 |
|---|---|---|---|
| 登录 | `/login` | 公开 | 品牌区、用户名、密码、验证码图片、换一张、提交中/验证码错误/账号或密码错误；成功只返回站内相对目标页 |
| 强制改密 | `/change-password` | 受限期或已登录个人改密 | 原密码、新密码、确认新密码及校验提示；受限期隐藏业务导航，只能退出或改密 |
| 个人设置中的改密 | `/settings` | 已登录 | 常规改密表单；成功后清除本地会话并用新密码登录 |
| 退出 | 顶栏/个人菜单 | 已登录 | 调用撤销接口；远端撤销失败时提示“远端会话尚未确认失效”，不得显示成功 |

- 沿用 `docs/design/ui/ChenguangAgentDesign.md` 的视觉规范（深蓝灰主色、暖金强调色、240px 侧边栏、桌面 12 栅格、可访问性对比度）；静态原型使用纯 HTML + CSS + JavaScript，不接真实接口。
- 本轮计划新增或更新的静态原型：`docs/ui/v10_auth.html`，包含登录、强制改密、改密成功/远端撤销失败等桌面状态；不改移动端（无移动端产品）。
- 空态、加载、验证码刷新、提交禁用、错误提示均需在原型中标注；401 与 403 明确区分，前端不得用 Mock 绕过失败。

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
  class AuthSession {
    +String sid_hash
    +BigInt user_id
    +Integer epoch
    +DateTime issued_at
    +DateTime expires_at
    +DateTime revoked_at
  }
  BaseModel <|-- User
  User "1" --> "*" AuthSession : owns
```

### 物理模型（ER 模型）

```mermaid
erDiagram
  USERS ||--o{ AUTH_SESSIONS : has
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
  AUTH_SESSIONS {
    VARCHAR sid_hash PK
    BIGINT user_id FK
    INTEGER epoch
    DATETIME issued_at
    DATETIME expires_at
    DATETIME revoked_at
  }
```

- `users` 新增 `must_change_password`（默认 false）、`version`（正整数，账号或角色变更递增）、`session_epoch`（禁用、改密、重置时递增）、`locked_until`、`failed_at_json`（仅保留窗口内最近 5 条失败时间）。存量 bcrypt 字段保留，改密成功后替换为 Argon2id 哈希。
- `auth_sessions` 以 `sid_hash`（令牌标识的 SHA-256 摘要）为主键，索引 `user_id`、`expires_at`；到期或撤销不可复活。`sid_hash` 长度按摘要固定长度设计，不存令牌明文。
- 登录失败计数、锁定状态和成功登录清零必须持久化；账号禁用/删除时同步撤销其会话（删除流程见用户模块）。
- 审计表 `security_events` 由 `audit-plan.md` 定义；本模块只通过事件写入接口产生记录。

## 接口与权限

| 请求 | 权限/访问条件 | 结果 |
|---|---|---|
| `POST /api/v1/auth/login` | 公开（需有效验证码） | 成功返回 `access_token`、`token_type`、`expires_at`、`must_change_password`；失败返回 401（验证码不合法按 PRD 返回 422） |
| `GET /api/v1/captcha`、`POST /api/v1/captcha` | 公开 | 由验证码模块提供；单独校验不签发会话 |
| `POST /api/v1/auth/logout` | 当前有效会话 | 撤销当前会话；受限会话也允许退出 |
| `PUT /api/v1/users/me/password` | 当前有效会话；受限会话也允许 | 校验原密码与两次新密码；成功后撤销全部会话 |
| `GET /api/v1/users/me` | 需登录（受限会话只返回本人标识、到期时间、改密标记） | 路由由 user 模块实现；正常会话增加 `roles`、`permissions`、`authz_version` |

## 后续实施任务

### Task 1: 认证安全数据模型与迁移

**Files:** 创建 `alembic/versions/<rev>_auth_security.py`；修改 `src/modules/user/model.py`、`src/modules/auth/state.py`；测试 `test/rbac/test_auth_schema.py`。

**Interfaces:** 使用 `BaseModel` 与现有的 `get_db`；产出 `users` 新字段和 `auth_sessions` 表（字段、索引见上文类图/ER 模型）。

- [ ] Step 1: 先写迁移测试，断言新字段、主键、外键、唯一约束与索引存在，并断言回滚不破坏用户数据；运行得到失败。
- [ ] Step 2: 实现 ORM 模型与迁移；在临时 SQLite 上执行 upgrade → downgrade → upgrade；运行该测试通过。
- [ ] Step 3: 验证会话摘要不存明文令牌；确认 `users` 存量数据不被清空。提交前走项目双审流程。

### Task 2: 登录、会话、锁定与退出

**Files:** 修改 `src/modules/auth/api.py`、`service.py`、`schema.py`、`state.py`；修改 `src/utils/jwt_utils.py`、`src/core/deps.py`；测试 `test/rbac/test_auth_login.py`。

**Interfaces:** `POST /auth/login`、`POST /auth/logout`；令牌载荷含 `sub`、`jti`、`iat`、`exp`；会话校验依赖返回请求主体。

- [ ] Step 1: 写失败测试覆盖：正确/错误密码、验证码错误不计入密码失败、4 次失败后成功后清零、第 5 次锁定 15 分钟、并发验证码、过期/撤销/禁用后 401、退出只撤销当前会话、零角色用户可登录且只保留本人基础功能；运行得到失败。
- [ ] Step 2: 实现服务端流程；确保密码失败计数在返回 401 前已提交，且锁定中尝试不续期。
- [ ] Step 3: 运行 `pytest test/rbac/test_auth_login.py -q`，预期全部通过；用真实接口验证 `Authorization: Bearer` 与 401 响应。
- [ ] Step 4: 调用审计事件写入，确认成功/失败/锁定/退出事件均在 `security_events` 留痕（与审计模块联调）。

### Task 3: 密码策略、强制改密与全端撤销

**Files:** 创建/修改 `src/utils/password_policy.py`、`src/utils/password_utils.py`；修改 `src/modules/auth/service.py`；测试 `test/rbac/test_password.py`、`test/rbac/test_password_change.py`。

**Interfaces:** 新密码校验接口按原始字符串校验（不裁剪首尾空格），返回合规/错误结论；改密接口使用当前会话并递增 `session_epoch`。

- [ ] Step 1: 先写边界测试：14/15/128/129 个码点、首尾空格、中文长密码、弱密码、与用户名相同、与当前密码相同、仅尾部不同的密码、旧 bcrypt 超长输入走受控重置而不截断；运行得到失败。
- [ ] Step 2: 实现 NFC 计数与拒绝规则、Argon2id 写入、bcrypt 兼容验证；受限期只允许本人查询/改密/退出；旧 bcrypt 无法验证的长输入引导管理员重置。
- [ ] Step 3: 实现改密成功后撤销全部会话；运行测试和真实接口验证旧令牌立即 401。
- [ ] Step 4: 补齐登录、改密、重置密码、禁用的事件调用；确认异常回滚不丢失失败计数。

### Task 4: 前端登录、改密与会话恢复

**Files:** 修改 `app/src/pages/Login.tsx`、`app/src/components/AuthGuard.tsx`、`app/src/services/auth.ts`、`app/src/services/api/auth.ts`、`app/src/services/api/client.ts`；新增 `app/src/pages/ChangePassword.tsx`；静态原型 `docs/ui/v10_auth.html`。

**Interfaces:** `authService.login/getCaptcha/logout/changePassword`；内存身份状态；401 清令牌、403 按原因处理。

- [ ] Step 1: 更新 `docs/ui/v10_auth.html` 静态原型，标注登录、强制改密、失败与撤销失败状态（HTML/CSS/JS，不接真实 API）。
- [ ] Step 2: 接入真实登录、验证码、改密、退出；验证正确/错误输入、换一张、提交中禁用、站内回跳过滤。
- [ ] Step 3: 验证业务路由在无令牌、令牌失效、强制改密、无权限四种情况下分别跳转；只使用真实后端 `VITE_USE_MOCK=false`。
- [ ] Step 4: 运行前后端相关回归测试，并调用 `GET /users/me` 确认 `roles`、`permissions`、`authz_version` 返回契约。

### Task 5: 清除既有敏感输出与启动安全收口

**Files:** 修改 `src/utils/jwt_utils.py`、`src/core/deps.py`、`src/modules/auth/service.py`、`src/modules/captcha/service.py`、`src/core/config.py`、`start.bat`；测试 `test/rbac/test_sensitive_output.py`。

**Interfaces:** JWT 密钥仅从环境配置读取并在升级时轮换；启动窗口不展示固定演示密码；敏感值不得进入标准输出、日志或异常信息。

- [ ] Step 1: 写扫描测试，覆盖标准输出/日志/异常中不出现完整 token、验证码答案、密码、密钥；断言缺少 `JWT_SECRET` 时拒绝签发、启动输出不含固定演示凭证。
- [ ] Step 2: 删除现有调试打印和固定演示密码展示；按配置读取密钥；如修改 `start.bat` 须保持 GBK + CRLF 约定。
- [ ] Step 3: 验证升级轮换密钥后旧令牌失效、新登录成功，并核对与审计模块脱敏策略一致。

## 验收

- 完成后逐项验证 PRD AT-01（账号与受保护请求）、AT-02（首登/重置强制改密）、AT-03（长密码边界）、AT-04（验证码并发/过期）、AT-05（锁定）、AT-06（多会话/退出/撤销）中与本模块有关的场景。
- 升级/回退、JWT 密钥轮换、旧令牌失效与 AT-14 的联动见 `permission-plan.md` 的升级迁移任务。
- 所有 401/403 场景检查 HTTP 状态和响应体结构；拒绝场景检查数据库、文件和外部请求均无副作用。
- 本计划书本身属于项目文档产物，提交前须通过 AI-Review-Agent 与 My-Review-Agent 并行双审，commit message 由用户指定。
