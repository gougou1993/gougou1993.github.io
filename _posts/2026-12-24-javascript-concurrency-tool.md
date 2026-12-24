---
title: 实战：写一个并发请求与重试工具
date: 2026-12-24 12:53:00 +0800
categories: [技术教程]
tags: [JavaScript, 并发, 重试, 实战]
---

这是「JavaScript 教程系列」卷二收官篇。把前面四篇（事件循环、Promise、async/await、Stream）合起来，写一个真实项目里常用的小工具：**带并发上限、超时、重试与取消的批量请求函数**。

需求很具体：有一批 URL 要请求，但不能一次性全发出去压垮服务端；偶发失败要重试；单个请求不能无限等待；外部要能随时取消整批任务。

## 第 1 版：并发池

先实现最核心的"最多同时跑 N 个"：

```js
async function mapWithConcurrency(items, limit, worker) {
  const results = new Array(items.length)
  let index = 0

  async function run() {
    while (index < items.length) {
      const i = index++
      results[i] = await worker(items[i], i)
    }
  }

  const runners = Array.from(
    { length: Math.min(limit, items.length) },
    () => run(),
  )
  await Promise.all(runners)
  return results
}
```

原理：起 `limit` 个 worker 协程，它们共享 `index`，谁完成一项就领下一项。结果按原下标写入，保持顺序。

```js
const results = await mapWithConcurrency(urls, 3, async url => {
  const res = await fetch(url)
  return res.json()
})
```

### 一个失败会怎样

`Promise.all(runners)` 在任一 runner 抛错时立刻 reject，但其他 runner 仍在跑，且无法取消。应对方式二选一：

- 用 `allSettled` 等全部结束，返回每项的状态
- 传入 `AbortSignal`，一个失败时取消其余（下面会做）

## 第 2 版：单次请求带超时与重试

```js
function delay(ms, signal) {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(resolve, ms)
    signal?.addEventListener('abort', () => {
      clearTimeout(timer)
      reject(new DOMException('Aborted', 'AbortError'))
    }, { once: true })
  })
}

async function fetchWithRetry(url, {
  retries = 2,
  timeoutMs = 5000,
  signal,
} = {}) {
  let lastError
  for (let attempt = 0; attempt <= retries; attempt++) {
    if (signal?.aborted) throw new DOMException('Aborted', 'AbortError')

    const controller = new AbortController()
    const onAbort = () => controller.abort()
    signal?.addEventListener('abort', onAbort, { once: true })
    const timer = setTimeout(() => controller.abort(), timeoutMs)

    try {
      const res = await fetch(url, { signal: controller.signal })
      if (!res.ok) throw new Error(`HTTP ${res.status}`)
      return await res.json()
    } catch (err) {
      lastError = err
      if (signal?.aborted) throw err
      if (attempt < retries) {
        await delay(200 * 2 ** attempt, signal) // 指数退避
      }
    } finally {
      clearTimeout(timer)
      signal?.removeEventListener('abort', onAbort)
    }
  }
  throw lastError
}
```

几个设计点：

- **超时用 AbortController**：真正中断底层 `fetch`，不只是 `Promise.race` 放弃等待
- **指数退避**：`200ms → 400ms → 800ms`，给服务端恢复时间，避免重试风暴
- **监听外部 signal**：外部取消时停止重试、清掉定时器
- **`finally` 清理**：避免定时器与监听器泄漏
- **可重试的错误**：示例对所有错误重试；生产中通常只对网络错误和 5xx 重试，4xx 直接失败

> Node.js 18+ 和浏览器都提供 `AbortController` 与 `DOMException`。

## 第 3 版：组合起来

```js
async function batchFetch(urls, {
  concurrency = 3,
  retries = 2,
  timeoutMs = 5000,
  signal,
} = {}) {
  return mapWithConcurrency(
    urls,
    concurrency,
    url => fetchWithRetry(url, { retries, timeoutMs, signal }),
  )
}
```

用法：

```js
const controller = new AbortController()

const p = batchFetch(urls, {
  concurrency: 5,
  retries: 3,
  timeoutMs: 3000,
  signal: controller.signal,
})

// 用户点取消或整体超时
setTimeout(() => controller.abort(), 20000)

try {
  const data = await p
  console.log('全部完成：', data.length)
} catch (err) {
  if (err.name === 'AbortError') console.log('已取消')
  else console.error('失败：', err)
}
```

## 用 Evals 验证它

按[ Agent 评估入门与实战]({{ '/posts/agent-evals-tutorial/' | relative_url }})的思路，给这个工具写几条确定性断言：

```js
import assert from 'node:assert/strict'

// 1. 结果顺序与输入一致
const out = await mapWithConcurrency([10, 20, 30], 2, async x => x * 2)
assert.deepEqual(out, [20, 40, 60])

// 2. 并发上限生效（记录同时在跑的数量）
let active = 0
let maxActive = 0
await mapWithConcurrency([1, 2, 3, 4, 5], 2, async () => {
  active++
  maxActive = Math.max(maxActive, active)
  await new Promise(r => setTimeout(r, 20))
  active--
})
assert.ok(maxActive <= 2, `并发超出上限：${maxActive}`)

// 3. 取消能中止
const controller = new AbortController()
controller.abort()
await assert.rejects(
  () => fetchWithRetry('https://example.com', { signal: controller.signal }),
  { name: 'AbortError' },
)
```

这类断言不需要真实网络，跑得快且稳定，适合放进 CI。

## 还能怎么扩展

| 需求 | 改法 |
| --- | --- |
| 部分失败不中断整批 | worker 里 `catch` 后返回 `{ ok: false, error }` |
| 按错误类型决定是否重试 | 判断 `err.status` 或 `err.name`，只对瞬时错误重试 |
| 加抖动避免同时重试 | 退避时间加随机量 `delay * (0.5 + Math.random())` |
| 进度回调 | 每完成一项调用 `onProgress(done, total)` |
| 结果流式消费 | 用异步生成器 `yield` 每项结果（见[异步迭代与 Stream]({{ '/posts/javascript-streams/' | relative_url }})） |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [异步迭代与 Stream]({{ '/posts/javascript-streams/' | relative_url }}) |
| 卷二 · 本篇 | 实战：并发请求与重试工具 |
| 卷三 · 下一篇 | 浏览器运行环境与事件机制（待发布） |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**无限并发压垮下游**。始终设 `concurrency` 上限。

**所有错误都重试**。4xx 等客户端错误重试没有意义，只重试瞬时故障。

**固定间隔重试**。指数退避 + 抖动更友好。

**超时只用 `Promise.race`**。底层请求仍在跑；用 `AbortController` 真取消。

**不清理定时器和监听器**。放 `finally` 里清。

**`Promise.all` 一个失败就丢掉其余结果**。需要保留用 `allSettled` 或在 worker 内自行处理。

## 小结

这个工具把卷二的四块拼在了一起：

- **事件循环**：`await` 暂停当前函数而非阻塞主线程
- **Promise**：`Promise.all` 等待多个 worker，`allSettled` 保留部分结果
- **async/await**：把异步流程写成顺序代码，错误用 `try/catch` 统一处理
- **AbortController + 定时清理**：实现真取消与超时

再加并发池、指数退避、确定性断言，就是一个能直接用在项目里的生产级雏形。卷二到此结束，卷三转向浏览器环境。

想深入的话，从这几个地方入手：

- [MDN：AbortController](https://developer.mozilla.org/zh-CN/docs/Web/API/AbortController)
- [Node.js：assert 模块](https://nodejs.org/api/assert.html)
- [MDN：fetch](https://developer.mozilla.org/zh-CN/docs/Web/API/Fetch_API)
