---
title: Fetch、CORS 与网络请求
date: 2026-12-24 12:53:00 +0800
categories: [技术教程]
tags: [JavaScript, Fetch, CORS]
---

这是「JavaScript 教程系列」卷三第 2 篇。浏览器里发网络请求主要用 `fetch`，而前端开发者最常撞上的墙就是 CORS。这篇把两者的机制讲清楚。

## fetch 基础

```js
const res = await fetch('https://api.example.com/users')

if (!res.ok) {
  throw new Error(`HTTP ${res.status}`)
}
const data = await res.json()
console.log(data)
```

几个必须记住的点：

- `fetch` **只在网络层失败时 reject**（断网、DNS 失败、被 CORS 拦截、被 abort）
- HTTP 404、500 仍算"请求成功"，`res.ok` 为 `false`，**必须手动检查**
- 响应体只能读一次：`res.json()` 读过后不能再 `res.text()`；需要多次用 `res.clone()`
- 默认不带 Cookie，也不发送跨域凭证

### 常见请求

```js
// GET 带查询参数
const params = new URLSearchParams({ page: '1', q: 'js' })
const res = await fetch(`/api/users?${params}`)

// POST JSON
const res = await fetch('/api/users', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name: 'Ada' }),
})

// 带凭证（同源或 CORS 允许）
const res = await fetch('/api/me', { credentials: 'include' })
```

`URLSearchParams` 会自动处理编码，比手动拼字符串安全。

### 中断请求

```js
const controller = new AbortController()
const timer = setTimeout(() => controller.abort(), 5000)

try {
  const res = await fetch(url, { signal: controller.signal })
  return await res.json()
} finally {
  clearTimeout(timer)
}
```

取消时 `fetch` 抛出 `AbortError`（`err.name === 'AbortError'`）。详见[ async/await 与异步流程控制]({{ '/posts/javascript-async-await/' | relative_url }})。

### 流式读取响应

```js
const res = await fetch('/api/stream')
for await (const chunk of res.body) {
  console.log(new TextDecoder().decode(chunk))
}
```

适合大文件下载或 AI 流式输出（见[异步迭代与 Stream]({{ '/posts/javascript-streams/' | relative_url }})）。

## CORS 是什么

**CORS（Cross-Origin Resource Sharing，跨源资源共享）** 是浏览器的安全机制，不是服务端限制，也不是 fetch 的 bug。

### 同源与跨源

两个 URL 的**协议、域名、端口**三者完全相同才算同源：

| URL | 与 `https://example.com` 的关系 |
| --- | --- |
| `https://example.com/api` | 同源 |
| `http://example.com/api` | 跨源（协议不同） |
| `https://api.example.com/api` | 跨源（域名不同） |
| `https://example.com:8443/api` | 跨源（端口不同） |

### 为什么需要 CORS

浏览器允许页面向其他源发请求，但**默认不允许 JS 读取跨源响应**——防止恶意网站拿着你的登录态去读银行、邮箱的数据。

服务端通过响应头明确授权：

```http
Access-Control-Allow-Origin: https://myapp.example
```

浏览器看到这个头与当前页面源匹配，才把响应交给 JS。`*` 表示允许任意源，但**不能与 `credentials: 'include'` 同时使用**。

### 预检请求（Preflight）

不是所有跨源请求都要先问服务端。满足"简单请求"条件（如 GET/POST、仅安全头、Content-Type 为 `text/plain` / `application/x-www-form-urlencoded` / `multipart/form-data`）的直接发。

带 `Content-Type: application/json`、自定义头、PUT/DELETE 等会先发一个 `OPTIONS` 预检：

```http
OPTIONS /api/users HTTP/1.1
Origin: https://myapp.example
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: Content-Type
```

服务端需回应允许的方法与头：

```http
Access-Control-Allow-Origin: https://myapp.example
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type
Access-Control-Max-Age: 86400
```

预检通过后，真正的请求才发出。`Access-Control-Max-Age` 让浏览器缓存预检结果，减少往返。

### 带凭证的跨源请求

```js
fetch('https://api.example.com/me', { credentials: 'include' })
```

服务端必须同时：

```http
Access-Control-Allow-Origin: https://myapp.example   // 不能是 *
Access-Control-Allow-Credentials: true
```

并且 Cookie 需设置 `SameSite=None; Secure`。

## 常见报错与排查

浏览器控制台最经典的两句：

```text
Access to fetch at '...' from origin '...' has been blocked by CORS policy:
No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

含义：**服务端没返回允许当前源的响应头**，浏览器拦截了响应。

排查顺序：

1. 看 Network 面板里该请求的响应头，确认有没有 `Access-Control-Allow-Origin` 且值匹配
2. 如果有 `OPTIONS` 预检，看预检是否被服务端正确放行（常漏 `OPTIONS` 路由）
3. 带 Cookie 时确认不是 `*`，且有 `Allow-Credentials: true`
4. 确认请求的协议、域名、端口确实如你所想

**关键认知：CORS 必须在服务端修，前端改不了。** 常见的错误应对：

- ❌ 在前端加个请求头"绕过 CORS"——不可能
- ❌ `mode: 'no-cors'`——能发出请求，但响应变成 opaque，JS **读不到内容**，不是解决办法
- ✅ 服务端加 CORS 头
- ✅ 开发环境用构建工具的代理（Vite `server.proxy`）把请求转发到同源路径
- ✅ 自己的后端做 BFF 代理

## CSRF 与同源策略

CORS 管"能不能读响应"，同源策略管"能不能访问 DOM/Cookie/Storage"。还有个相关概念 **CSRF**：诱导用户浏览器向已登录的站点发写请求。防御手段包括 SameSite Cookie、CSRF Token、检查 Origin 头。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [浏览器运行环境与事件机制]({{ '/posts/javascript-dom-events/' | relative_url }}) |
| 卷三 · 本篇 | Fetch、CORS 与网络请求 |
| 卷三 · 下一篇 | 浏览器存储与本地状态（待发布） |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**以为 404 会进 `catch`**。必须检查 `res.ok`。

**重复读响应体**。`json()` 之后不能 `text()`，需要就先 `clone()`。

**`mode: 'no-cors'` 当解法**。响应读不到，毫无意义。

**带 Cookie 却配 `Allow-Origin: *`**。浏览器直接拒绝，必须明确列出源。

**服务端漏了 `OPTIONS` 路由**。预检失败，真正请求永远发不出去。

**超时只用 `Promise.race`**。配合 `AbortController` 才真中断。

## 小结

- `fetch` 返回 Promise，HTTP 错误状态要手动查 `res.ok`，响应体只能读一次
- 用 `AbortController` 实现超时与取消，`finally` 里清定时器
- CORS 是浏览器保护机制：跨源读取需要服务端返回 `Access-Control-Allow-Origin`
- 带自定义头或 JSON 的跨源请求会先发 `OPTIONS` 预检，服务端要正确放行
- **CORS 只能在服务端修**，前端代理只适合开发或自有后端

下一篇讲浏览器里的几种存储方式，以及各自适合放什么。

想深入的话，从这几个地方入手：

- [MDN：Fetch API](https://developer.mozilla.org/zh-CN/docs/Web/API/Fetch_API)
- [MDN：CORS](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/CORS)
- [MDN：Using Fetch](https://developer.mozilla.org/zh-CN/docs/Web/API/Fetch_API/Using_Fetch)
