---
title: Promise 入门与实战
date: 2026-12-24 12:53:00 +0800
categories: [技术教程]
tags: [JavaScript, Promise, 异步]
---

这是「JavaScript 教程系列」卷二第 1 篇。上一篇讲了事件循环，知道异步回调会进任务队列。但直接用回调嵌套写异步流程，很快会掉进"回调地狱"：

```js
readFile('a.json', (err, a) => {
  if (err) return handle(err)
  readFile('b.json', (err, b) => {
    if (err) return handle(err)
    readFile('c.json', (err, c) => {
      if (err) return handle(err)
      // 三层缩进，错误还要每层处理
    })
  })
})
```

**Promise** 把异步操作封装成一个可组合的对象，让链条扁平、错误统一传播。

## Promise 的三种状态

一个 Promise 代表"未来会完成的一个值"，状态只会单向变化：

```text
pending（进行中）──> fulfilled（已成功，带 value）
                 └─> rejected（已失败，带 reason）
```

一旦落地（settled），就不会再变。

```js
const p = new Promise((resolve, reject) => {
  setTimeout(() => {
    if (Math.random() > 0.5) resolve('ok')
    else reject(new Error('failed'))
  }, 100)
})

p.then(
  value => console.log('成功：', value),
  error => console.error('失败：', error)
)
```

`new Promise` 的 executor 会**同步立即执行**；`resolve` / `reject` 在异步完成时调用。

## 链式调用

`then` 总是返回一个**新的 Promise**，所以能串成链：

```js
fetchUser(1)
  .then(user => fetchOrders(user.id))
  .then(orders => orders.filter(o => o.paid))
  .then(paid => console.log('已支付订单：', paid.length))
  .catch(err => console.error('任一步失败：', err))
  .finally(() => console.log('清理工作'))
```

关键规则：

- `then` 返回普通值 → 下一个 `then` 收到这个值
- `then` 返回 Promise → 下一个 `then` 等它落地后收到结果
- 链中任一步抛错或 reject → 跳过后续 `then`，直接进最近的 `catch`
- `finally` 无论成功失败都执行，拿不到值，适合做清理

> `catch` 只捕获**它之前**链条里的错误。如果 `catch` 自身又抛错，需要后面再有一个 `catch`。

## 组合方法

| 方法 | 行为 | 适合 |
| --- | --- | --- |
| `Promise.all` | 全部成功才成功；任一失败立刻 reject | 一组必须全成的并发请求 |
| `Promise.allSettled` | 等全部落地，返回每个的结果（成功/失败） | 批量任务，部分失败也要看其他结果 |
| `Promise.race` | 第一个落地的决定结果（成功或失败） | 超时竞速 |
| `Promise.any` | 第一个成功的决定结果；全失败才 reject | 多源冗余请求 |

```js
const [users, posts] = await Promise.all([
  fetch('/api/users').then(r => r.json()),
  fetch('/api/posts').then(r => r.json()),
])
```

`Promise.all` 有个陷阱：**一个失败会导致整体 reject，但其他请求仍在跑**，不会自动取消。需要中断要用 `AbortSignal`（卷二第 4 篇实战）。

### 实现超时

```js
function withTimeout(promise, ms) {
  let timer
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error(`超时 ${ms}ms`)), ms)
  })
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer))
}
```

`finally` 清掉定时器很重要，否则即使请求先成功，定时器仍会挂着占用事件循环。

## 常见误区

### 嵌套 Promise

```js
// ❌ 嵌套，失去了链的价值
doA().then(a => {
  doB(a).then(b => console.log(b))
})

// ✅ 扁平返回
doA()
  .then(a => doB(a))
  .then(b => console.log(b))
```

### 忘记 return

```js
// ❌ 没 return，下一步拿到 undefined
getUser()
  .then(user => { getOrders(user.id) })
  .then(orders => console.log(orders)) // undefined
```

箭头函数简写 `then(user => getOrders(user.id))` 自带 return，最不容易忘。

### 在 executor 里做同步耗时工作

```js
// ❌ 同步阻塞，Promise 不会让它变异步
new Promise(resolve => {
  const end = Date.now() + 3000
  while (Date.now() < end) {}
  resolve()
})
```

Promise 只组织异步结果，不把同步代码变成异步。

### 错误没被处理

```js
// 没有 catch，产生 unhandledRejection
fetch('/api').then(r => r.json())
```

每个 Promise 链末端都应有 `catch`，或在顶层用 `async/await` + `try/catch`。

## 把回调改造成 Promise

```js
import { readFile } from 'node:fs'
import { promisify } from 'node:util'

const readFileAsync = promisify(readFile)
const text = await readFileAsync('data.txt', 'utf8')
```

Node 内置 `promisify` 能把符合 `(err, value)` 约定的回调 API 转成 Promise。现代 Node 的 `fs/promises` 已直接提供 Promise 版本，优先用它们。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前篇 | [事件循环与并发模型]({{ '/posts/javascript-event-loop/' | relative_url }}) |
| 卷二 · 本篇 | Promise 入门与实战 |
| 卷二 · 下一篇 | async/await 与异步流程控制（待发布） |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**`then` 里忘了 `return`**。链条断掉，后续拿到 `undefined`。

**`Promise.all` 一个失败就整体失败，但其他请求没取消**。需要中断配合 `AbortController`。

**`withTimeout` 不清理定时器**。用 `finally` 清掉。

**每条链末端没有 `catch`**。会产生 `unhandledRejection`。

**用 Promise 包同步耗时代码**。它不会让同步阻塞变异步。

**把 `Promise.race` 当"全部完成"**。要全部结果用 `all` 或 `allSettled`。

## 小结

Promise 的核心是**把异步操作变成可链式组合的值**：

- 三态单向：`pending → fulfilled | rejected`
- `then` 返回新 Promise，错误沿链传播到最近的 `catch`，`finally` 做清理
- 组合：`all` / `allSettled` / `race` / `any` 按场景选
- 回调 API 用 `promisify` 或 `*/promises` 转换

下一篇讲 `async/await`——它让 Promise 链写起来像同步代码，同时保留全部异步能力。

想深入的话，从这几个地方入手：

- [MDN：Promise](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [MDN：Using promises](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide/Using_promises)
- [JavaScript.info：Promise](https://zh.javascript.info/promise-basics)
