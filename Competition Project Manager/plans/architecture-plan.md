# 大学生竞赛项目管家 — 系统架构规划

## 1. 项目概述

面向高校学生的竞赛项目全流程管理平台，实现竞赛信息浏览、团队组建、报名申请、作品/成果提交与管理的核心业务闭环。

### 1.1 技术栈

| 层次 | 技术选型 | 版本 | 说明 |
| --- | --- | --- | --- |
| 后端语言 | JDK | 17 | LTS |
| 后端框架 | Spring Boot | 3.2.x | 单体模块化 |
| 安全框架 | Spring Security + JWT | 6.x / jjwt 0.12.x | 无状态认证 + 角色鉴权 |
| ORM | MyBatis-Plus | 3.5.x | 简化 CRUD |
| 数据库 | MySQL | 8.0 | 业务数据持久化 |
| 缓存 | Redis | 7.x | Token 缓存、验证码、热点数据 |
| 接口文档 | springdoc-openapi | 2.x | OpenAPI 3 自动生成 |
| 工具库 | Lombok / MapStruct / Validation | — | 代码简化、DTO 映射、参数校验 |
| 前端框架 | Vue | 3.x | Composition API |
| 构建工具 | Vite | 5.x | 前端构建 |
| UI 组件 | Element Plus | 2.x | 后台 UI |
| 状态管理 | Pinia | 2.x | 前端状态 |
| 路由 | Vue Router | 4.x | 前端路由 |

## 2. 总体架构

```mermaid
flowchart TB
    subgraph Client[前端客户端]
        UI[Vue3 + Vite + Element Plus]
        RT[Vue Router]
        PN[Pinia 状态管理]
        AX[Axios 请求封装]
    end

    subgraph Backend[后端单体模块化工程]
        API[cpm-admin 启动模块 - Controller 层]
        SYS[cpm-system 系统模块 - 用户/角色/认证]
        CMP[cpm-competition 竞赛模块 - 竞赛/团队/报名/作品]
        FRA[cpm-framework 框架模块 - Security/Redis/MyBatis-Plus]
        COM[cpm-common 公共模块 - 通用返回/异常/工具]
    end

    subgraph Data[数据层]
        DB[(MySQL 8)]
        RD[(Redis 7)]
    end

    UI --> RT --> PN --> AX
    AX -->|REST/JSON| API
    API --> SYS
    API --> CMP
    SYS --> FRA
    CMP --> FRA
    FRA --> COM
    SYS --> DB
    CMP --> DB
    FRA --> RD
```

## 3. 后端工程结构与目录

采用 **Maven 多模块 + 单体部署** 结构，逻辑分层、物理分模块，兼顾模块边界清晰与部署简单。

```text
Competition_Project_Manager/
├── pom.xml                          # 父工程：依赖版本管理
├── cpm-common/                      # 公共模块
│   └── src/main/java/com/cpm/common/
│       ├── core/                    # 统一返回体 R、ResultCode、分页 PageResult
│       ├── exception/               # 业务异常、全局异常处理器
│       └── utils/                   # 通用工具类
├── cpm-framework/                   # 框架核心模块
│   └── src/main/java/com/cpm/framework/
│       ├── config/                  # MyBatis-Plus、Redis、Security 配置
│       ├── security/                # JWT 过滤器、UserDetails、鉴权入口
│       └── redis/                   # RedisTemplate 封装、缓存工具
├── cpm-modules/
│   ├── cpm-system/                  # 系统模块
│   │   └── src/main/java/com/cpm/system/
│   │       ├── controller/          # 用户、角色、登录认证接口
│   │       ├── service/             # 业务逻辑
│   │       ├── mapper/              # MyBatis-Plus Mapper
│   │       └── entity/              # sys_user、sys_role、sys_user_role
│   └── cpm-competition/             # 竞赛模块（核心业务）
│       └── src/main/java/com/cpm/competition/
│           ├── controller/          # 竞赛、团队、报名、作品接口
│           ├── service/
│           ├── mapper/
│           └── entity/              # competition、team、enrollment、work
└── cpm-admin/                       # 启动模块（Web 入口）
    └── src/main/java/com/cpm/
        └── CpmApplication.java      # @SpringBootApplication 主类
    └── src/main/resources/
        ├── application.yml
        ├── application-dev.yml
        └── application-prod.yml
```

### 3.1 模块依赖关系

```mermaid
flowchart LR
    ADMIN[cpm-admin 启动模块] --> CMP[cpm-competition]
    ADMIN --> SYS[cpm-system]
    CMP --> FRA[cpm-framework]
    SYS --> FRA
    FRA --> COM[cpm-common]
```

## 4. 前端工程结构与目录

```text
cpm-web/
├── package.json
├── vite.config.js
├── index.html
└── src/
    ├── main.js                    # 入口
    ├── App.vue
    ├── api/                       # 按模块划分的接口封装
    │   ├── auth.js                # 登录认证
    │   ├── competition.js         # 竞赛
    │   ├── team.js                # 团队
    │   ├── enrollment.js          # 报名
    │   └── work.js                # 作品
    ├── assets/                    # 静态资源
    ├── components/                # 通用组件
    ├── layouts/                   # 布局（侧边栏 + 顶部）
    ├── router/                    # 路由（含路由守卫）
    │   └── index.js
    ├── store/                     # Pinia 状态（user、token）
    │   └── modules/
    ├── utils/                     # request 封装、token 工具
    │   ├── request.js
    │   └── auth.js
    └── views/                     # 页面
        ├── login/                 # 登录页
        ├── competition/           # 竞赛列表/详情/管理
        ├── team/                  # 团队管理
        ├── enrollment/            # 报名管理
        └── work/                  # 作品管理
```

## 5. 数据库设计（核心表）

### 5.1 系统表

| 表名 | 说明 | 核心字段 |
| --- | --- | --- |
| sys_user | 用户表 | id, username, password, real_name, role_type, avatar, status |
| sys_role | 角色表 | id, role_code, role_name |
| sys_user_role | 用户-角色关联 | user_id, role_id |

### 5.2 业务表

| 表名 | 说明 | 核心字段 |
| --- | --- | --- |
| competition | 竞赛表 | id, title, category, level, organizer, sign_start_time, sign_end_time, status |
| team | 团队表 | id, competition_id, team_name, leader_id, status |
| team_member | 团队成员表 | id, team_id, user_id, role, join_time |
| enrollment | 报名表 | id, competition_id, team_id, apply_user_id, status, submit_time |
| work | 作品/成果表 | id, team_id, competition_id, work_name, work_type, description, attachment_url, submit_time, review_status |

### 5.3 核心 ER 关系

```mermaid
erDiagram
    sys_user ||--o{ sys_user_role : 拥有
    sys_role ||--o{ sys_user_role : 被分配
    sys_user ||--o{ team_member : 加入
    sys_user ||--o{ team : 担任队长
    team ||--o{ team_member : 包含
    competition ||--o{ team : 关联
    competition ||--o{ enrollment : 接收报名
    team ||--o{ enrollment : 提交报名
    team ||--o{ work : 提交作品
```

## 6. 认证与鉴权流程

```mermaid
sequenceDiagram
    participant U as 前端
    participant C as 认证接口
    participant R as Redis
    participant S as 业务接口

    U->>C: 登录 username/password
    C->>C: 校验密码 BCrypt
    C->>C: 生成 JWT Token
    C->>R: 缓存 Token/用户信息
    C-->>U: 返回 Token
    U->>S: 携带 Authorization: Bearer Token
    S->>S: JWT 过滤器解析并校验
    S->>R: 校验 Token 是否有效
    S-->>U: 返回业务数据
```

要点：
- JWT 采用 Access Token（短时效）方案，Token 缓存于 Redis 以支持主动失效/退出。
- 三角色：`STUDENT` / `TEACHER` / `ADMIN`，通过 Spring Security `@PreAuthorize` 做方法级鉴权。
- 前端路由守卫校验 Token，未登录跳转登录页。

## 7. 统一接口规范

### 7.1 统一响应结构

```json
{
  "code": 200,
  "message": "success",
  "data": {}
}
```

状态码约定：`200` 成功、`400` 参数错误、`401` 未认证、`403` 无权限、`500` 服务异常。

### 7.2 RESTful 接口约定

| 模块 | 方法 | 路径示例 | 说明 |
| --- | --- | --- | --- |
| 认证 | POST | /api/auth/login | 登录 |
| 竞赛 | GET | /api/competition/page | 分页查询竞赛 |
| 竞赛 | POST | /api/competition | 新增竞赛 |
| 团队 | POST | /api/team | 创建团队 |
| 团队 | POST | /api/team/member | 添加成员 |
| 报名 | POST | /api/enrollment | 提交报名 |
| 报名 | PUT | /api/enrollment/{id}/audit | 审核报名 |
| 作品 | POST | /api/work | 提交作品 |

## 8. Redis 缓存策略

| 用途 | Key 示例 | 过期策略 |
| --- | --- | --- |
| 登录 Token | login:token:{userId} | 与 Token 有效期一致 |
| 验证码 | captcha:{uuid} | 5 分钟 |
| 竞赛热点数据 | competition:detail:{id} | 主动失效 + 定期刷新 |
| 字典/角色缓存 | dict:type:{type} | 主动失效 |

## 9. 开发与部署

- 环境：`dev` / `prod` 通过 `application-{env}.yml` 区分。
- 后端统一前缀 `/api`，前端 Vite 开发环境代理 `/api` 到后端。
- 后端打包为单体可执行 Jar，模块间以 Maven 依赖组装。

## 10. 后续实施步骤（供 Code 模式执行）

1. 初始化父工程 `pom.xml`，建立多模块 Maven 结构。
2. 搭建 `cpm-common` 公共模块（统一返回体、异常）。
3. 搭建 `cpm-framework` 框架模块（Security、Redis、MyBatis-Plus）。
4. 搭建 `cpm-system` 系统模块（用户/角色/认证）。
5. 搭建 `cpm-competition` 竞赛模块（竞赛/团队/报名/作品）。
6. 搭建 `cpm-admin` 启动模块与配置文件。
7. 初始化前端 `cpm-web` 工程与基础目录。
8. 实现登录认证与前端路由守卫联调。
