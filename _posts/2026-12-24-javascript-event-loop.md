---
title: 事件循环与并发模型
date: 2026-12-24 12:44:00 +0800
categories: [技术教程]
tags: [JavaScript, Event Loop, 并发]
---

JavaScript 是单线程语言，却能处理大量并发 I/O、定时器、用户事件。秘密在于**事件循环（Event Loop）**：它让 JS 在单线程上调度同步代码与异步回调。

理解事件循环，就能解释"为什么 `setTimeout(fn, 0)` 不立刻执行""为什么 Promise 比 setTimeout 先输出"这类经典问题，也是卷二异步编程的地基。

## 单线程与调用栈

JS 只有一个主线程，同一时刻只能执行一段代码。函数调用会压入**调用栈（Call Stack）**：

```js
function third() { console.log('third') }
function second() { third() }
function first() { second() }
first()
```

```text
调用栈：
[third]  ← 执行中
[second]
[first]
```

函数返回后逐层弹出。如果递归没有终止条件，栈会溢出（`RangeError: Maximum call stack size exceeded`）。

单线程的好处是没有多线程数据竞争；坏处是**任何耗时同步操作都会阻塞后续代码**——所以网络请求、文件 I/O、定时器都不能靠同步等待。

## 运行时组成

一个 JS 运行时（浏览器或 Node.js）大致由这些部分组成：

```text
调用栈（Call Stack）        同步执行的代码
        ↓
Web APIs / Node APIs        定时器、I/O、网络（由宿主提供，可并发）
        ↓
任务队列（Task Queue）       setTimeout、I/O 等回调
微任务队列（Microtask Queue） Promise.then、queueMicrotask、MutationObserver
        ↑
事件循环：栈空 → 清空微任务 → 取一个宏任务 → 重复
```

注意：**事件循环本身不在 JS 引擎里，而在宿主环境（浏览器 / Node.js）实现**。ECMAScript 规范定义的是作业队列，宿主负责调度。

## 宏任务与微任务

| 类型 | 常见来源 |
| --- | --- |
| 宏任务（Task） | `setTimeout`、`setInterval`、I/O、用户事件、脚本整体 |
| 微任务（Microtask） | `Promise.then/catch/finally`、`queueMicrotask`、`process.nextTick`（Node） |

执行顺序的核心规则：

```text
1. 执行当前同步代码（调用栈清空）
2. 清空微任务队列（全部执行完，包括执行过程中新加入的）
3. 取一个宏任务执行
4. 回到第 2 步
```

看一个经典例子：

```js
console.log('1')

setTimeout(() => console.log('2'), 0)

Promise.resolve()
  .then(() => console.log('3'))
  .then(() => console.log('4'))

console.log('5')
```

输出：

```text
1
5
3
4
2
```

解释：

1. 同步代码输出 `1`、`5`，注册了 setTimeout 回调和 Promise.then
2. 栈空，先清空微任务：输出 `3`，随后第二个 `.then`（`4`）也是微任务，一并清空
3. 再取一个宏任务：执行 setTimeout 回调，输出 `2`

> **`setTimeout(fn, 0)` 不是"立刻执行"**，而是"尽早放进宏任务队列"，永远排在同步代码和所有微任务之后。

### 微任务里再排微任务

```js
Promise.resolve().then(() => {
  console.log('A')
  Promise.resolve().then(() => console.log('B'))
})
Promise.resolve().then(() => console.log('C'))
```

输出 `A, B, C`——因为微任务队列会被**完全清空**，包括执行期间新加入的。如果微任务无限派生微任务，页面或进程会卡死（宏任务得不到执行）。

## 浏览器与 Node 的差异

### 浏览器

- 渲染（样式计算、布局、绘制）发生在宏任务之间，浏览器会尽量保持 60fps
- 长时间同步代码或过长的微任务链会阻塞渲染，导致掉帧
- 需要与渲染同步时用 `requestAnimationFrame`，不急的后台任务可用 `requestIdleCallback`

### Node.js

Node 的事件循环分阶段（timers → pending callbacks → idle/prepare → poll → check → close callbacks），每个阶段有自己的回调队列。

- `process.nextTick()` 的优先级**高于 Promise 微任务**，会在当前操作结束后立刻执行，滥用会饿死事件循环
- `setImmediate()` 在 check 阶段执行，和 `setTimeout(fn, 0)` 的先后在顶层代码里**不保证固定顺序**，但在 I/O 回调里 `setImmediate` 总是先于 `setTimeout`

```js
setTimeout(() => console.log('timeout'), 0)
setImmediate(() => console.log('immediate'))
// 顶层执行时顺序不固定
```

日常写 Node 代码记住"微任务优先于宏任务、`nextTick` 优先于 Promise"就够；只有写底层库时才需要抠阶段细节。

## 并发不等于并行

- **并发（concurrency）**：多个任务在一段时间内交替推进
- **并行（parallelism）**：多个任务同一时刻真正同时执行

JS 主线程是并发而非并行。I/O 等耗时操作由宿主交给底层线程池或系统异步接口完成，完成后把回调排进队列，主线程再执行。

要真正并行做 CPU 密集计算，用 **Web Worker**（浏览器）或 **Worker Threads**（Node.js），它们有独立的事件循环和内存，通过消息通信。

## 实战：别阻塞事件循环

```js
// ❌ 阻塞：同步等待 3 秒，期间无法响应任何事件
const end = Date.now() + 3000
while (Date.now() < end) {}

// ✅ 不阻塞：把工作交给异步 API
await new Promise(resolve => setTimeout(resolve, 3000))
```

对于 CPU 密集任务（大数组排序、图像处理），拆成小块通过 `setTimeout` / `setImmediate` 让出主线程，或交给 Worker：

```js
function processInChunks(items, chunkSize, handle) {
  let i = 0
  function next() {
    const end = Math.min(i + chunkSize, items.length)
    for (; i < end; i++) handle(items[i])
    if (i < items.length) setTimeout(next, 0)
  }
  next()
}
```

每处理一小块就让出一次，浏览器仍能渲染、服务器仍能响应请求。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 本篇 | 事件循环与并发模型 |
| 卷一 · 前篇 | [模块系统]({{ '/posts/javascript-modules/' | relative_url }}) · [变量、类型与函数]({{ '/posts/javascript-basics/' | relative_url }}) |
| 卷二 · 下一篇 | Promise 入门与实战（待发布） |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**以为 `setTimeout(fn, 0)` 会立刻跑**。它排在同步代码和所有微任务之后。

**在微任务里无限递归**。微任务队列不清空就不会进入下一个宏任务，会卡死运行时。

**用同步阻塞代码等 I/O**。会冻结页面或卡住整个 Node 服务。

**滥用 `process.nextTick`**。优先级过高，可能饿死其他阶段。

**把 CPU 密集计算直接放主线程**。拆块让出，或交给 Worker。

**以为单线程就没有并发问题**。共享的异步状态、请求顺序仍可能出竞态，卷二会专门讲。

## 小结

事件循环的核心就三句话：

1. 同步代码先跑，调用栈清空
2. **微任务全部清空**（Promise 等）
3. 取**一个宏任务**（setTimeout、I/O 等），回到第 2 步

JS 是单线程并发而非并行：I/O 由宿主异步处理，完成后回调入队；CPU 密集工作要拆块或交给 Worker，别阻塞主线程。

这是卷一的收官篇，也是卷二异步编程的地基。下一步看 Promise 如何把回调组织成可组合、可传播错误的结构。

想深入的话，从这几个地方入手：

- [MDN：Event loop](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Event_loop)
- [Node.js：事件循环指南](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [Philip Roberts: What the heck is the event loop?](https://www.youtube.com/watch?v=8aGhZQkoFbQ)——经典讲解
