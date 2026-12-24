---
title: API 设计：契约、错误与版本
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, API, 设计]
---

这是「软件工程教程系列」卷二第 4 篇。API 是系统之间的契约。一旦发布，就有外部调用方依赖它——所以设计时要优先考虑**清晰、一致、可演进**，而不是"能返回数据就行"。

## REST 基础约定

```text
GET    /api/posts              # 列表
GET    /api/posts/:id          # 单个
POST   /api/posts              # 创建
PUT    /api/posts/:id          # 全量替换
PATCH  /api/posts/:id          # 部分更新
DELETE /api/posts/:id          # 删除
```

| 方法 | 语义 | 幂等 |
| --- | --- | --- |
| `GET` | 读取，不产生副作用 | 是 |
| `POST` | 创建或触发动作 | 否 |
| `PUT` | 全量替换资源 | 是 |
| `PATCH` | 部分更新 | 通常否 |
| `DELETE` | 删除 | 是 |

**幂等**意味着重复调用一次和多次效果相同。网络重试时幂等性极其重要——客户端超时后不知道请求是否到达，安全重试依赖幂等。

常用状态码：

| 码 | 含义 |
| --- | --- |
| 200 | 成功 |
| 201 | 创建成功，配 `Location` 头 |
| 204 | 成功但无响应体（删除常用） |
| 400 | 请求参数错误 |
| 401 | 未认证 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 409 | 状态冲突（如重复创建） |
| 429 | 触发限流 |
| 500 | 服务端内部错误 |

## 请求与响应格式

```http
POST /api/posts HTTP/1.1
Content-Type: application/json

{
  "title": "API 设计",
  "tags": ["软件工程"]
}
```

```http
HTTP/1.1 201 Created
Location: /api/posts/42

{
  "id": 42,
  "title": "API 设计",
  "tags": ["软件工程"],
  "created_at": "2026-12-24T14:49:00+08:00"
}
```

一致性约定：

- 字段名统一 `snake_case` 或 `camelCase`，别混用
- 时间统一 ISO 8601 带时区
- 列表响应带分页元信息（`items`、`total`、`page`、`page_size`）
- 别在成功响应里混 `code: 0` 这类冗余字段——HTTP 状态码已经表达了结果

## 错误响应

结构化的错误让调用方能程序化处理：

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "title 不能为空",
    "details": [
      { "field": "title", "reason": "required" }
    ],
    "request_id": "req_abc123"
  }
}
```

要点：

- **稳定 `code`**：调用方按 code 分支，不要解析 `message` 文案
- **人类可读 `message`**：面向开发者排查，不要泄露内部堆栈或敏感信息
- **`request_id`**：联系日志与工单，便于溯源
- 404 不泄露资源是否存在于其他用户（避免信息枚举）

这和[ Agent Tools 设计]({{ '/posts/agent-tools-tutorial/' | relative_url }})、[DSH 自定义错误]({{ '/posts/dsh-plugin-security/' | relative_url }})里"稳定错误码"的原则一致。

## 分页与过滤

```text
GET /api/posts?page=2&page_size=20&tag=python&sort=-created_at
```

| 方式 | 说明 |
| --- | --- |
| Offset 分页 | `page` + `page_size`，简单，深翻页性能差 |
| Cursor 分页 | `cursor=xxx&limit=20`，稳定，适合大与实时数据集 |

响应带 `next_cursor` 或 `has_more`，调用方不必猜还有没有下一页。

## 幂等与并发

- 创建类 `POST` 支持 `Idempotency-Key` 请求头：同一 key 重复提交返回同一结果，不重复创建
- 更新类接口支持乐观锁：`If-Match: <version>`，版本不符返回 409，避免覆盖别人的修改
- 明确并发语义：最后写入赢、还是拒绝冲突

## 版本与向后兼容

```text
/api/v1/posts
```

但版本化不是逃避兼容的借口。优先做**向后兼容的演进**：

| 改动 | 兼容性 |
| --- | --- |
| 新增响应字段 | 安全（调用方忽略未知字段） |
| 新增可选请求参数 | 安全 |
| 新增端点 | 安全 |
| 删除字段 / 改字段类型 / 改语义 | 破坏性，需新版本 |
| 必填参数增加 | 破坏性 |

原则：**宽进严出（Postel 定律）**——接受输入时 tolerant，输出时严格一致；弃用旧字段先标记 `deprecated` 并给迁移期，再移除。

## 认证与安全

- 用 HTTPS，不自建 token 机制，优先标准（OAuth 2 / API Key / JWT 按场景选）
- 密钥不进 URL（会留在日志与浏览器历史），放 `Authorization` 头
- 限流（429 + `Retry-After`），防滥用
- 输入校验与输出转义，防注入与 XSS（见[ Fetch/CORS]({{ '/posts/javascript-fetch-cors/' | relative_url }})与[插件安全]({{ '/posts/dsh-plugin-security/' | relative_url }})）

## 文档与契约测试

API 契约应可执行：

- 用 OpenAPI 描述端点、参数、响应与错误
- 生成客户端 SDK 与文档，减少手写偏差
- 契约测试在 CI 中验证实现没偏离文档（卷三会讲）

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [架构风格]({{ '/posts/se-architecture-styles/' | relative_url }}) |
| 卷二 · 本篇 | API 设计：契约、错误与版本 |
| 卷二 · 下一篇 | [数据建模与数据库设计基础]({{ '/posts/se-data-modeling/' | relative_url }}) |
| 总览 | [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }}) |
| 导航页 | [软件工程系列]({{ '/se/' | relative_url }}) |

## 踩坑与最佳实践

**用 GET 做写操作**。违反语义，缓存与预取可能触发副作用。

**所有错误都返回 200 + code: 1**。破坏 HTTP 语义，监控和客户端库都失效。

**靠 message 文案做判断**。文案会变且可能本地化，用稳定 code。

**响应结构各处不一致**。统一字段命名、时间格式、分页结构。

**随意删字段改类型**。破坏调用方，先弃用再迁移。

**创建接口不幂等**。网络重试导致重复数据。

## 小结

API 设计的核心是**把契约当产品维护**：

- 用 HTTP 方法与状态码表达语义，注意幂等性
- 请求/响应格式与命名全局一致
- 错误带稳定 `code`、可读 `message` 与 `request_id`
- 分页、过滤、乐观锁、限流提前设计
- 优先向后兼容演进，破坏性改动才升版本
- 用 OpenAPI 与契约测试把文档变成可执行约束

下一篇往下走一层：数据怎么建模、表怎么设计。

想深入的话，从这几个地方入手：

- [RESTful API 设计指南](https://restfulapi.net/)
- [Google API Design Guide](https://cloud.google.com/apis/design)
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
