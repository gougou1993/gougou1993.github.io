---
title: 浏览器存储与本地状态
date: 2026-12-24 12:53:00 +0800
categories: [技术教程]
tags: [JavaScript, Storage, 浏览器]
---

这是「JavaScript 教程系列」卷三收官篇。浏览器里除了内存变量，还有几种持久化数据的地方：Cookie、localStorage、sessionStorage、IndexedDB，以及 Cache Storage。选错存储方式会带来安全问题或性能坑。

## 四种存储对比

| 方式 | 容量 | 寿命 | 随请求发送 | 可访问范围 | 适合 |
| --- | --- | --- | --- | --- | --- |
| Cookie | ~4 KB | 可设过期时间 | 是（同域） | 同域，可设 HttpOnly | 会话凭证 |
| localStorage | ~5–10 MB | 永久，直到手动清除 | 否 | 同源，所有标签页共享 | 主题、偏好设置 |
| sessionStorage | ~5–10 MB | 标签页关闭即清 | 否 | 同源，单标签页独立 | 临时表单、向导状态 |
| IndexedDB | 较大（按磁盘配额） | 持久 | 否 | 同源 | 大量结构化数据、离线应用 |

## localStorage / sessionStorage

API 只有字符串，存对象要自己序列化：

```js
localStorage.setItem('theme', 'dark')
const theme = localStorage.getItem('theme')

sessionStorage.setItem('draft', JSON.stringify({ title: '草稿', body: '...' }))
const draft = JSON.parse(sessionStorage.getItem('draft') || '{}')
```

几个注意点：

- **同步 API**：读写会阻塞主线程，别放大量数据或高频写入
- **只存字符串**：`JSON.stringify` / `JSON.parse`，解析外部数据要 `try/catch`
- **同源共享**：`localStorage` 在同一源的所有标签页共享，一个标签改了另一个不自动收到通知；需要同步可监听 `storage` 事件
- **不可信存储**：用户能手动改，浏览器扩展也能读，**绝不存密钥、token 或敏感数据**

```js
window.addEventListener('storage', e => {
  if (e.key === 'theme') applyTheme(e.newValue)
})
```

> `storage` 事件只在**其他标签页**修改时触发，当前标签页自己改不会触发。

## Cookie

Cookie 主要设计给服务端会话用，会自动随同域请求发送：

```http
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400
```

关键属性：

| 属性 | 作用 |
| --- | --- |
| `HttpOnly` | JS 无法读取，防 XSS 窃取会话 |
| `Secure` | 仅 HTTPS 传输 |
| `SameSite=Lax/Strict/None` | 控制跨站请求是否携带，防 CSRF |
| `Max-Age` / `Expires` | 过期时间；不设则为会话 Cookie |
| `Path` / `Domain` | 作用范围 |

JS 侧读写非 HttpOnly 的 Cookie：

```js
document.cookie = 'lang=zh; Path=/; Max-Age=604800; SameSite=Lax'
```

**会话凭证应交给服务端设置并加 `HttpOnly`**，不要自己用 JS 写进 Cookie——那等于把凭证暴露给任何脚本。

## IndexedDB

面向大量结构化数据的异步事务数据库：

```js
const req = indexedDB.open('my-app', 1)

req.onupgradeneeded = () => {
  const db = req.result
  if (!db.objectStoreNames.contains('notes')) {
    db.createObjectStore('notes', { keyPath: 'id' })
  }
}

req.onsuccess = () => {
  const db = req.result
  const tx = db.transaction('notes', 'readwrite')
  tx.objectStore('notes').put({ id: '1', text: '第一条笔记' })
  tx.oncomplete = () => console.log('已保存')
}
```

原生 API 比较繁琐，实际项目通常用封装库（如 Dexie）：

```js
import { openDB } from 'idb'

const db = await openDB('my-app', 1, {
  upgrade(db) { db.createObjectStore('notes', { keyPath: 'id' }) },
})
await db.put('notes', { id: '1', text: '第一条笔记' })
const note = await db.get('notes', '1')
```

适合：离线缓存、编辑器草稿、大量本地记录、File/Blob 存储。

## Cache Storage 与 Service Worker

PWA 用 Cache Storage 缓存静态资源，配合 Service Worker 实现离线可用：

```js
// Service Worker 中
self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request).then(cached => cached || fetch(event.request)),
  )
})
```

本站用的 Chirpy 主题就启用了 PWA 缓存——这也是为什么调试时有时需要强制刷新才能看到更新（见[缓存相关说明]({{ '/posts/github-pages-tutorial/' | relative_url }})）。

## 怎么选

```text
是会话凭证？            → Cookie（HttpOnly + Secure + SameSite）
少量偏好设置？          → localStorage
仅当前标签页临时状态？   → sessionStorage
大量结构化数据/离线？    → IndexedDB
静态资源离线缓存？       → Cache Storage + Service Worker
```

几个原则：

- **敏感信息不进前端存储**：密钥、token 放服务端或 HttpOnly Cookie
- **大数据不进 localStorage**：同步阻塞 + 容量小
- **离线能力用 IndexedDB + Service Worker**，不要硬塞 Cookie
- **隐私模式可能限制写入**：所有存储操作都要容错，别假设一定成功

```js
function safeSet(key, value) {
  try {
    localStorage.setItem(key, value)
    return true
  } catch {
    return false // 配额满或隐私模式禁用
  }
}
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [Fetch、CORS 与网络请求]({{ '/posts/javascript-fetch-cors/' | relative_url }}) |
| 卷三 · 本篇 | 浏览器存储与本地状态 |
| 卷四 · 下一篇 | TypeScript 入门与实战（待发布） |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**localStorage 存对象不序列化**。取出来是 `"[object Object]"`。

**localStorage 存 token**。前端存储可被 XSS 读取，凭证用 HttpOnly Cookie。

**高频或大数据写 localStorage**。同步 API 会卡主线程。

**用 JS 写会话 Cookie**。应交给服务端设置 `HttpOnly`。

**不处理存储异常**。隐私模式或配额满会抛错，包 `try/catch`。

**以为 `storage` 事件在当前标签页触发**。它只通知其他标签页。

## 小结

浏览器存储各有分工：

- **Cookie**：随请求发送，会话凭证的首选，配 `HttpOnly` / `Secure` / `SameSite`
- **localStorage / sessionStorage**：简单键值，同步 API，前者跨标签页持久、后者单标签页临时
- **IndexedDB**：异步事务数据库，适合大量结构化数据与离线应用
- **Cache Storage**：配合 Service Worker 缓存静态资源

核心安全原则：**前端存储不可信，敏感数据不落地；会话凭证交服务端管**。

卷三「浏览器与 DOM」到此结束，卷四转向工程化与 TypeScript。

想深入的话，从这几个地方入手：

- [MDN：Web Storage API](https://developer.mozilla.org/zh-CN/docs/Web/API/Web_Storage_API)
- [MDN：Cookies](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Cookies)
- [MDN：IndexedDB](https://developer.mozilla.org/zh-CN/docs/Web/API/IndexedDB_API)
