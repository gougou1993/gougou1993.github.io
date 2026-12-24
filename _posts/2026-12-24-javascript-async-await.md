---
title: async/await 与异步流程控制
date: 2026-12-24 12:53:00 +0800
categories: [技术教程]
tags: [JavaScript, async, await, 异步]
---

这是「JavaScript 教程系列」卷二第 2 篇。`async/await` 是 Promise 的语法糖，让异步代码读起来像同步代码，但底层完全是 Promise 与事件循环。

对比一下：

```js
// Promise 链
function loadConfig() {
  return fetch('/api/user')
    .then(r => r.json())
    .then(user => fetch(`/api/config/${user.id}`))
    .then(r => r.json())
    .catch(err => {
      console.error(err)
      throw err
    })
}

// async/await
async function loadConfig() {
  try {
    const user = await fetch('/api/user').then(r => r.json())
    const res = await fetch(`/api/config/${user.id}`)
    return await res.json()
  } catch (err) {
    console.error(err)
    throw err
  }
}
```

逻辑一样，后者从上往下读，不用在 `then` 之间跳。

## 基本规则

- `async` 函数**总是返回 Promise**：`return 42` 等于 `return Promise.resolve(42)`；抛错等于返回 rejected Promise
- `await` 只能在 `async` 函数内使用（顶层 await 除外，见下文）
- `await` 暂停**当前 async 函数**，把后续代码作为微任务排进队列，主线程不阻塞，可以继续处理其他任务

```js
async function hello() {
  return 'hi'
}
hello().then(console.log) // 'hi'

async function fail() {
  throw new Error('boom')
}
fail().catch(err => console.error(err.message)) // 'boom'
```

## 错误传播

`try/catch` 可以捕获 `await` 的 rejection，多个 `await` 共用一个 `try` 即可：

```js
async function publish() {
  try {
    const build = await runBuild()
    const checked = await checkLinks(build)
    await deploy(checked)
  } catch (err) {
    console.error('发布失败：', err)
    throw new AppError('PUBLISH_FAILED', '发布流程中断', { cause: err })
  }
}
```

如果不用 `try/catch`，错误会沿着调用链一直冒泡，直到某处 `catch` 或变成 `unhandledRejection`。业务边界处统一包装带 `code` 的错误，便于上层处理（见[错误处理与调试]({{ '/posts/javascript-errors/' | relative_url }})）。

## 串行 vs 并发

最容易犯的性能错误是把本可并发的请求写成串行：

```js
// ❌ 串行：总耗时 = t1 + t2 + t3
const a = await fetchA()
const b = await fetchB()
const c = await fetchC()

// ✅ 并发：总耗时 ≈ max(t1, t2, t3)
const [a, b, c] = await Promise.all([fetchA(), fetchB(), fetchC()])
```

注意：`Promise.all([...])` 里的 Promise 在**数组构造时就已经开始执行**，`await` 只是等它们全部落地。

有依赖关系的才串行：

```js
const user = await getUser(id)
const orders = await getOrders(user.id) // 依赖 user.id
```

### 并发但不立即失败

```js
const results = await Promise.allSettled([
  fetchA(), fetchB(), fetchC(),
])
results.forEach((r, i) => {
  if (r.status === 'fulfilled') console.log(i, r.value)
  else console.error(i, r.reason)
})
```

批量任务里部分失败仍要看其他结果时，用 `allSettled` 而不是 `all`。

## 超时与取消

`await` 一个可能永远不返回的操作会挂住整个流程。用 `AbortController` 提供取消能力：

```js
async function fetchWithTimeout(url, ms) {
  const controller = new AbortController()
  const timer = setTimeout(() => controller.abort(), ms)
  try {
    const res = await fetch(url, { signal: controller.signal })
    if (!res.ok) throw new Error(`HTTP ${res.status}`)
    return await res.json()
  } finally {
    clearTimeout(timer)
  }
}
```

- `controller.abort()` 会让 `fetch` 抛出 `AbortError`
- `finally` 总是清掉定时器
- 传递 `signal` 给底层 API，才能真正在网络层中断，而不只是"不等了"

自己写的异步函数也可以接受 `signal` 并检查 `signal.aborted`，详见卷二第 4 篇的并发实战。

## 顶层 await

ESM 模块顶层可以直接 `await`（CommonJS 不行）：

```js
// config.mjs
import { readFile } from 'node:fs/promises'
export const config = JSON.parse(await readFile('config.json', 'utf8'))
```

注意：顶层 await 会**阻塞该模块的加载**，依赖它的模块都要等。适合启动配置，别在库代码里滥用。

## 异步迭代器与 for await

`for await...of` 用来遍历异步数据源（卷二第 3 篇细讲）：

```js
for await (const chunk of readableStream) {
  process.stdout.write(chunk)
}
```

## 常见误区

### 在循环里串行 await

```js
// ❌ 逐个等待，慢
for (const id of ids) {
  await sendRequest(id)
}

// ✅ 并发，受控
await Promise.all(ids.map(id => sendRequest(id)))
```

如果 `ids` 很多，一次性全并发会压垮下游，需要限流（第 4 篇实战）。

### 以为 await 阻塞整个线程

```js
async function main() {
  await new Promise(r => setTimeout(r, 1000))
  console.log('done')
}
main()
console.log('立刻输出') // 先输出这行
```

`await` 只暂停 `main`，主线程继续跑其他代码——这是[事件循环]({{ '/posts/javascript-event-loop/' | relative_url }})的直接体现。

### 在同步函数里用 await

会报 `SyntaxError`。要么给函数加 `async`，要么改用 `.then()`。

### 忘记 await

```js
async function update() {
  saveToDb(data)   // ❌ 没 await，函数提前返回，错误也捕获不到
  return 'ok'
}
```

除了确实想"发射后不管"的场景，都要 `await`。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [Promise 入门与实战]({{ '/posts/javascript-promise/' | relative_url }}) |
| 卷二 · 本篇 | async/await 与异步流程控制 |
| 卷二 · 后续 | 异步迭代与 Stream、并发实战（待发布） |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**把独立请求写成串行 await**。无依赖就用 `Promise.all` 并发。

**忘记 await 异步调用**。会丢结果、丢错误、提前返回。

**不用 AbortSignal 做超时**。仅靠 `Promise.race` 不会真正取消底层请求。

**在循环里无限制并发**。数据量大时加限流。

**在库模块里用顶层 await**。会拖慢所有依赖方加载。

**以为 await 阻塞主线程**。它只暂停当前 async 函数。

## 小结

`async/await` 让 Promise 链变成自上而下的顺序代码：

- `async` 函数总返回 Promise，`await` 等待 Promise 落地并抛出 rejection
- `try/catch` 统一捕获错误，可在边界包装成带 `code` 的业务错误
- 无依赖的异步操作用 `Promise.all` 并发；部分失败用 `allSettled`
- 超时与取消用 `AbortController` 并把 `signal` 传给底层 API
- `await` 只暂停当前函数，不阻塞事件循环

下一篇看异步迭代与 Node Stream，处理"数据流式到来"的场景。

想深入的话，从这几个地方入手：

- [MDN：async function](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/async_function)
- [MDN：await](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/await)
- [MDN：AbortController](https://developer.mozilla.org/zh-CN/docs/Web/API/AbortController)
