# 验证码模块（captcha）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 提供 4 位图片验证码的签发、原子消费和校验能力，保证登录验证码一次性、300 秒有效并与密码失败计数分离。

**Architecture:** 前后端分离。验证码由后端生成并保存在 Redis（本地 fakeredis），通过公开 GET/POST 接口和登录请求内校验使用；前端只在登录页展示图片、刷新和提交，不保存验证码答案。

**Tech Stack:** React 19 + TypeScript + Vite（PC Web）；Python 3.13 + FastAPI + Pillow/captcha、Redis/fakeredis、Pydantic v2。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 3.2、5、6.1、6.2、7、9 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 前后端分离，不是单体；前端 React 生态，仅 PC Web；不做移动端。
- 验证码为 4 位字母数字，忽略大小写；签发满 300 秒失效；提交校验时原子消费，无论对错都刷新，同一验证码并发最多成功一次。
- 验证码错误不计入、不清零密码错误失败计数；单独校验不签发会话；登录流程自行校验。
- 公开接口仅限 GET /captcha、POST /captcha；生产多进程必须共享 Redis，故障返回 503，不降级 Mock。
- 不记录验证码明文、答案或完整 Redis 值到日志、响应和审计。
- 本阶段只交付 Markdown 计划书；后续实现遵循 `CLAUDE.md` 的 `rongchuang-review-commit-push` 流程。

## Review Focus

1. 同一验证码并发提交两次时最多成功一次；提交后无论答对答错都必须被消费。
2. 第 300 秒及之后提交必须失效；签发后重启或跨实例仍能按同一有效期判定。
3. 验证码错误不得累计到密码失败锁定计数，也不得清零已有密码失败计数。
4. 生产多进程/多实例必须共享验证码状态；Redis 不可用时返回 503，而不是接受任意验证码或进入 Mock。
5. 验证码明文、图片答案和 Redis 原值不得进入日志、异常堆栈、审计或前端本地存储。

## 模块范围

- **签发**：`GET /captcha` 生成 UUID key + 4 位随机字母数字 + 图片 base64；`captcha:{key}` 写入 Redis，TTL 300 秒；返回 key 与图片。
- **校验**：`POST /captcha` 和 `POST /auth/login` 共用消费逻辑；大小写不敏感比较；原子取走后再比较；错误不累计密码失败。
- **UI**：登录页验证码图片、换一张按钮、提交中状态、验证码错误提示。
- 不在本模块：登录流程（`auth-plan.md`）、密码策略与锁定（`auth-plan.md`）。

## 架构设计

### 后端

- `src/modules/captcha/api.py`：公开 `GET /captcha`（签发）、`POST /captcha`（独立校验）；接口前缀 `/api/v1/captcha`。
- `src/modules/captcha/service.py`：生成验证码、缓存写入、原子 GETDEL/等价原子操作、有效期校验、忽略大小写比较；接口和登录服务共用同一个消费入口，禁止两套校验。
- Redis 键 `captcha:{key}`，值只保存答案和必要的签发时间/元数据，TTL 300 秒；签发满 300 秒失效；配置只从环境读取。生产 Redis 不可用时返回 503 并停止验证码流程。
- 登录服务调用验证码消费接口后才进行账号/密码校验；验证码失败不进入密码失败计数路径；验证码错误与密码错误分别按 PRD 映射到 422/401。
- 不把答案写入 JWT、数据库或日志；不引入一次性内存字典替代 Redis。

### 前端

- `app/src/pages/Login.tsx` 调用 `authService.getCaptcha()` 获取 `key` 与 `image`；点击“换一张”重新签发；提交时发送 `captcha_key`、`captcha_code`。
- 验证码错误后刷新图片并清空输入；提交中禁用重复提交；不把答案持久化到 localStorage/sessionStorage。
- 静态原型：在 `docs/ui/v10_auth.html` 登录状态中标注图片加载、刷新、错误和提交中；使用 HTML + CSS + JavaScript，不接真实 API。

## UI 设计（页面设计）

| 页面 | 路由 | 访问条件 | 关键内容与状态 |
|---|---|---|---|
| 登录 | `/login` | 公开 | 4 位图片验证码、输入框、换一张、加载失败/刷新失败、验证码错误、提交中禁用 |
| 验证码服务不可用 | `/login` | 公开 | 提示稍后重试，不进入模拟模式、不接受本地生成的假答案 |

## 数据库设计

### 概念模型（类图）

```mermaid
classDiagram
  class CaptchaChallenge {
    +String key
    +String code
    +DateTime issuedAt
    +DateTime expiresAt
    +Boolean consumed
  }
  class LoginRequest {
    +String captcha_key
    +String captcha_code
  }
  LoginRequest ..> CaptchaChallenge : consumes
```

### 物理模型（Redis；无关系数据库表，附逻辑 ER 映射）

本模块**不新增关系数据库表**；物理存储是 Redis 键空间，以下 ER 映射仅表达逻辑记录，不代表新建关系表：

```text
captcha:{key} -> {code, issued_at}    TTL 300s
```

```mermaid
erDiagram
  CAPTCHA_CHALLENGE {
    STRING key PK
    STRING code
    DATETIME issued_at
    INT ttl_seconds
  }
```

- 不使用 MySQL/SQLite 持久化验证码答案；Redis 或 fakeredis 作为唯一存储；本地开发可替换 fakeredis，但接口契约和原子消费语义必须一致。
- 键名与答案不得进入业务表、审计记录或日志；多进程/多实例需共享同一 Redis 存储。

## 接口与权限

| 请求 | 权限 | 结果 |
|---|---|---|
| `GET /captcha` | 公开 | 返回 `{key, image}`（图片 base64）；TTL 300 秒 |
| `POST /captcha` | 公开 | 校验并原子消费；不签发会话；错误不影响密码失败计数 |
| `POST /auth/login` | 公开（验证码提交） | 自行校验，同一验证码并发最多成功一次 |

## 后续实施任务

- [ ] **Task 1：验证码签发与 Redis 存储** — Files: `src/modules/captcha/{api,service,schema}.py`、`src/infra/redis_cache.py`；测试 `test/rbac/test_captcha.py`。先写 TTL、字符集、图片返回、Redis 不可用 503、日志脱敏测试，再实现签发和配置读取。
- [ ] **Task 2：原子消费与登录共用校验** — Files: `src/modules/captcha/service.py`、`src/modules/auth/service.py`；测试并发 GETDEL、答错也消费、满 300 秒失效、验证码失败不累计密码失败；实现后运行并通过。
- [ ] **Task 3：登录页验证码交互** — Files: `app/src/pages/Login.tsx`、`app/src/services/auth.ts`、`app/src/services/api/auth.ts`、`docs/ui/v10_auth.html`；测试刷新、提交中、错误刷新、503 提示，不启用 Mock。
- [ ] **Task 4：多进程与回归** — 启动共享 Redis 验证跨实例行为，运行 AT-04 相关场景，检查日志和前端存储无验证码明文。

## 验收

- 逐项验证 AT-04（验证码并发、错误重试、满 300 秒、验证码失败不累计密码错误）及 422/401 错误映射；确认服务重启后有效期语义保持。
- 本计划书提交前须通过 AI-Review-Agent 与 My-Review-Agent 并行双审，commit message 由用户指定。
