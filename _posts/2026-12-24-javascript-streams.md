---
title: 异步迭代与 Stream
date: 2026-12-24 12:53:00 +0800
categories: [技术教程]
tags: [JavaScript, Stream, 异步迭代]
---

这是「JavaScript 教程系列」卷二第 3 篇。前面处理异步的方式都是"等一个结果"或"等一组结果"。但遇到大文件、网络下载、实时日志时，数据是一块一块**流式**到来的——全读进内存再处理既慢又占空间。

这篇讲异步迭代器（`for await...of`）与 Node.js Stream。

## 同步迭代与异步迭代

普通数组可以用 `for...of`：

```js
for (const item of [1, 2, 3]) {
  console.log(item)
}
```

它依赖对象的 `[Symbol.iterator]` 方法，每次同步返回下一个值。

异步数据源则需要 `[Symbol.asyncIterator]`：每次 `next()` 返回一个 Promise，解析成 `{ value, done }`。语言为此提供了 `for await...of`：

```js
async function generate() {
  for (let i = 1; i <= 3; i++) {
    await new Promise(r => setTimeout(r, 100))
    yield i
  }
}

for await (const n of generate()) {
  console.log(n) // 每隔 100ms 输出 1, 2, 3
}
```

`async function*` 是异步生成器，每次 `yield` 产出一个值，调用方用 `for await` 逐项消费。

## Node.js Stream 四种类型

| 类型 | 方向 | 例子 |
| --- | --- | --- |
| `Readable` | 读 | 文件读取、HTTP 请求体 |
| `Writable` | 写 | 文件写入、HTTP 响应 |
| `Duplex` | 双向 | TCP socket |
| `Transform` | 转换后写出 | 压缩、加密、解析 |

### 流式复制文件

```js
import { createReadStream, createWriteStream } from 'node:fs'
import { pipeline } from 'node:stream/promises'

await pipeline(
  createReadStream('input.txt'),
  createWriteStream('output.txt'),
)
```

`pipeline` 是推荐写法：自动连接流、处理背压、传播错误、结束时清理资源。老写法 `readStream.pipe(writeStream)` 不会自动处理错误传播。

### 用 for await 读流

Node 的 `Readable` 实现了异步迭代器，可以直接：

```js
import { createReadStream } from 'node:fs'

const stream = createReadStream('large.log', { encoding: 'utf8' })
for await (const chunk of stream) {
  const lines = chunk.split('\n')
  // 逐块处理，不把整个文件读进内存
}
```

### Transform：边读边转换

```js
import { createReadStream } from 'node:fs'
import { Transform } from 'node:stream'
import { pipeline } from 'node:stream/promises'

const upper = new Transform({
  transform(chunk, _encoding, callback) {
    callback(null, chunk.toString().toUpperCase())
  },
})

await pipeline(createReadStream('input.txt'), upper, process.stdout)
```

多个 Transform 可以串成处理管道，每一步只处理当前块，内存占用恒定。

## 背压（Backpressure）

如果生产数据比消费快，数据会在缓冲区堆积，最终撑爆内存。背压机制让消费方反向通知生产方"慢点来"：

- `writable.write(chunk)` 返回 `false` 表示缓冲区已满
- 生产方应暂停，等 `writable` 发出 `'drain'` 事件再继续
- `pipeline` 自动处理这套协商，**优先用它**

手动处理时容易漏 `drain` 或重复监听，所以除非写底层库，别自己造轮子。

## Web Streams 与 Node Streams

浏览器有标准的 Web Streams API（`ReadableStream` / `WritableStream` / `TransformStream`），Node 也实现了兼容版本（`node:stream/web`）。

```js
const res = await fetch('https://example.com/large-file')
const reader = res.body.getReader()
while (true) {
  const { value, done } = await reader.read()
  if (done) break
  console.log(`收到 ${value.length} 字节`)
}
```

`fetch` 的 `response.body` 就是 `ReadableStream`。新代码优先用 Web Streams 标准，跨浏览器和 Node 通用；维护老 Node 项目时仍会遇到 `node:stream`。

## 实战：逐行读取大文件

`readline` 模块把流按行拆开，适合处理日志、CSV：

```js
import { createReadStream } from 'node:fs'
import { createInterface } from 'node:readline'

const rl = createInterface({
  input: createReadStream('access.log'),
  crlfDelay: Infinity,
})

let errors = 0
for await (const line of rl) {
  if (line.includes('ERROR')) errors++
}
console.log('错误行数：', errors)
```

即使文件有几个 GB，内存占用也只与单行长度相关。

## 异步迭代器的其他用途

- **分页 API**：把"下一页"封装成异步生成器，调用方用 `for await` 遍历全部条目
- **队列消费**：消费者 `for await (const job of queue)` 逐条处理
- **AI 流式输出**：大模型的 token 流本质就是异步可迭代对象

```js
async function* fetchAllPages(url) {
  let page = 1
  while (true) {
    const res = await fetch(`${url}?page=${page}`)
    const data = await res.json()
    if (data.items.length === 0) return
    yield* data.items
    page++
  }
}

for await (const item of fetchAllPages('/api/items')) {
  console.log(item)
}
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [async/await 与异步流程控制]({{ '/posts/javascript-async-await/' | relative_url }}) |
| 卷二 · 本篇 | 异步迭代与 Stream |
| 卷二 · 下一篇 | 实战：写一个并发请求与重试工具（待发布） |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**用 `pipe` 不处理错误**。改用 `pipeline`，它会传播错误并清理。

**忽略背压**。生产快于消费时内存膨胀；`pipeline` 会自动协商。

**把大文件 `readFile` 全读进内存**。用 `createReadStream` + `for await` 或 `readline`。

**在 `for await` 里串行 await 慢操作**。逐块处理本身是串行的；若块之间独立，考虑受控并发（但要控制内存）。

**手动调 `reader.read()` 不检查 `done`**。会死循环。

## 小结

流式处理的核心是把"一次性拿到全部数据"换成"逐块消费"：

- 异步迭代器（`[Symbol.asyncIterator]`）让异步数据源能用 `for await...of` 遍历
- Node Stream 分 `Readable` / `Writable` / `Duplex` / `Transform`，用 `pipeline` 连接最稳
- 背压由 `pipeline` 自动处理，避免生产过快撑爆内存
- Web Streams 是跨平台标准，`fetch` 的 `response.body` 就是 `ReadableStream`

下一篇做一场综合实战：写一个带限流、重试、超时的并发请求工具，把卷二的东西都用上。

想深入的话，从这几个地方入手：

- [MDN：for await...of](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/for-await...of)
- [Node.js：Stream 文档](https://nodejs.org/api/stream.html)
- [Node.js：readline 文档](https://nodejs.org/api/readline.html)
