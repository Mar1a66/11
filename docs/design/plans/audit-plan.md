# 登录审计模块（audit）计划书

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **当前阶段：** 只编写设计与计划文档，不创建或修改实现代码、静态原型和数据库迁移。
>
> **定位：** 设计级模块计划书；本阶段不写代码。进入实施阶段后按本计划再用 writing-plans 补全逐步骤 TDD 断言与命令；与 docs/superpowers 下旧 RBAC 草稿冲突时，以本套计划与 PROJECT_SPEC_V2 为准。

**Goal:** 记录认证、账号和授权变更的安全事件，并为有权限的管理员提供可查询、脱敏的登录记录。

**Architecture:** 前后端分离。后端各模块通过统一事件写入接口向 `security_events` 写记录；成功业务的审计与业务变更在同一事务，认证失败等拒绝事件在独立事务持久化。查询模块提供 `/audit/login-events`，前端在系统审计页只开放登录记录视图。

**Tech Stack:** React 19 + TypeScript + Vite（PC Web）；Python 3.13 + FastAPI + SQLAlchemy 2.0 async + Pydantic v2；MySQL/SQLite、Alembic。

**Spec:** `docs/prd/PROJECT_SPEC_V2.md` 第 3、4.2、6.2、6.3、7、8 节；现状基线 `docs/PROJECT_SPEC.md`。

## Global Constraints

- 前后端分离，不是单体；前端 React 生态，仅 PC Web；不做移动端或小程序。
- 后端 Python + FastAPI + SQLAlchemy + Pydantic；接口前缀 `/api/v1`；鉴权失败 401、无权限 403。
- 审计记录不得包含明文密码、验证码、完整令牌、签名密钥、会话原值；未知用户名脱敏。
- 登录类事件建议保留 90 天后清理；其他事件按受限运维日志管理；审计记录不随用户/角色删除而级联删除。
- 仅开放登录记录查询，不建设通用审计平台；无权限目录写入或模拟数据。
- 本阶段只交付 Markdown 计划书；后续实现遵循 `CLAUDE.md` 的 `rongchuang-review-commit-push` 流程。

## Review Focus

1. 登录失败、锁定、权限拒绝等失败事件必须独立持久化，不能因业务异常回滚而消失。
2. 任何响应、错误、日志或审计字段不得出现明文密码、验证码、完整令牌；日志中未知用户名必须脱敏。
3. 删除用户/角色后审计主体标识仍可追溯，不与业务数据一起级联删除。
4. 登录记录筛选按时间、用户、结果分页且只返回登录类事件；无 `audit:login_list` 的请求返回 403。
5. 授权变更只记录权限/角色差异，不记录凭证或会话原值；请求标识和来源 IP 可追踪。

## 模块范围

- **事件写入**：登录成功/失败/锁定/退出、密码修改/重置、账号创建/资料变更/禁用/启用/删除、角色与授权变更、授权拒绝；字段含时间、主体、来源 IP、操作、目标、结果、原因、请求标识、差异。
- **查询接口**：`GET /audit/login-events`，权限 `audit:login_list`，参数 `from`、`to`、`user`、`result`、`page`、`page_size`；按时间倒序、id 倒序分页，仅登录事件。
- **UI**：系统审计页的登录记录查询；API Key、告警、系统设置和通用审计仍按 PRD 的未开放提示处理。
- 不在本模块：具体登录/密码/角色业务逻辑（由 auth、user、role、permission 模块计划定义）。

## 架构设计

### 后端

- 新建 `src/modules/audit/`（api/service/repository/schema）和事件写入服务；或复用 `src/core/rbac` 的事件相关组件，但必须有一个跨模块可调用的写入口。
- `security_events` 字段：`id`、`at`、`request_id`、`actor_id`、`subject`、`source_ip`、`action`、`target`、`result`、`reason`、`delta`；登录查询范围限定 `action` 为登录类。
- 成功业务：审计记录与业务变更同事务提交；失败业务：先回滚业务事务，再用独立会话写事件，避免 SQLite/MySQL 同库双写死锁。
- 事件写入是安全且幂等的调用边界：调用失败不得泄露敏感数据；查询只允许分页、筛选、按时间/ID 排序，不提供修改/删除接口。
- 清理策略：登录类事件建议 90 天清理；其他按受限运维策略；接口不暴露清理/修改能力。

### 前端

- `app/src/pages/system/Audit.tsx`：登录记录表格、时间范围/用户/结果筛选、分页、空态、加载失败；无权限时显示无权页。
- 不提供通用审计、API Key、告警、系统设置的模拟写操作；未开放页面仅显示未开放提示。
- 静态原型：更新 `docs/ui/v9_system.html` 审计页登录记录视图，使用 HTML + CSS + JavaScript，不接真实接口；其他审计模块保持不可用状态。

## UI 设计（页面设计）

| 页面 | 路由 | 权限 | 关键内容 |
|---|---|---|---|
| 登录记录 | `/system/audit` | `audit:login_list` | 时间范围、用户、结果筛选，时间/主体/来源 IP/结果/原因/请求标识列，分页 |
| 无权限 | `/system/audit` | 无登录记录权限 | 无权页，不请求记录数据 |
| 未开放功能 | `/system/audit` 的其他入口 | 默认仅 admin 可见 | 只显示未开放提示，不启用模拟写操作 |

## 数据库设计

### 概念模型（类图）

```mermaid
classDiagram
  class SecurityEvent {
    +BigInt id
    +DateTime at
    +String request_id
    +BigInt actor_id
    +String subject
    +String source_ip
    +String action
    +String target
    +String result
    +String reason
    +JSON delta
  }
```

### 物理模型（ER 模型）

```mermaid
erDiagram
  SECURITY_EVENTS {
    BIGINT id PK
    DATETIME at
    VARCHAR request_id
    BIGINT actor_id
    VARCHAR subject
    VARCHAR source_ip
    VARCHAR action
    VARCHAR target
    VARCHAR result
    VARCHAR reason
    JSON delta
  }
```

- 索引建议：`(at, id)`、`(subject, at)`、`(action, at)`；`source_ip` 只信任受控代理；`delta` 只存权限/角色差异。
- `actor_id` 为可空 `BIGINT`，**不建物理外键**（未知用户或用户删除后置空/保留主体标识），`subject` 保存脱敏主体标识；不设置随用户删除的级联删除。表不保存令牌、验证码、密码及会话原值。

## 接口与权限

| 请求 | 权限 | 说明 |
|---|---|---|
| `GET /audit/login-events` | `audit:login_list` | 按时间、用户、结果查询和分页；仅返回登录事件 |
| 权限/角色/用户查询 | 由各模块权限码控制 | 审计详情不泄露成员明细、密钥或凭证 |
| 未开放的系统审计功能 | 默认仅 admin 可见 | 不启用模拟写操作，仅展示未开放提示 |

## 后续实施任务

### Task 1: 审计数据模型与事件写入

**Files:** 创建 `src/modules/audit/{api,service,repository,schema}.py`、`alembic/versions/<rev>_security_events.py`；测试 `test/rbac/test_events.py`。

**Interfaces:** `record_event(...)` 接收 actor/subject/action/target/result/reason/request_id/source_ip/delta；写入后返回事件 ID；查询使用页码/时间筛选。

- [ ] 先写迁移与事件测试：字段/索引、失败事件独立提交、成功事件与业务同事务、脱敏、不级联删除；运行失败。
- [ ] 实现模型、迁移和写入服务；运行测试通过；验证 SQLite 与 MySQL 下的事务行为。
- [ ] 接入登录、用户、角色/权限拒绝事件；确认不记录敏感值。

### Task 2: 登录记录查询与界面

**Files:** 修改 `src/modules/audit/api.py`、`service.py`、`schema.py`；修改 `app/src/pages/system/Audit.tsx`、`app/src/services/api/system.ts`、`app/src/services/system.ts`；静态原型 `docs/ui/v9_system.html`。

**Interfaces:** 查询参数 `from/to/user/result/page/page_size`；结果按时间倒序和 id 倒序；错误按 401/403/422 返回。

- [ ] 先写查询权限、筛选、分页、排序、非登录事件过滤和 403 测试；运行失败。
- [ ] 实现查询接口与前端表格；无权限不请求数据，其他审计入口显示未开放。
- [ ] 使用真实后端完成 AT-13，核对无凭证原值、无模拟数据。

## 验收

- 覆盖 AT-13（登录日志/筛选/脱敏/未接入页面）及 AT-05、AT-11 相关事件追踪；确认新增记录在重启后仍可查询。
- 本计划书本身属于项目文档产物，提交前须通过 AI-Review-Agent 与 My-Review-Agent 并行双审，commit message 由用户指定。
