---
title: 错误处理与调试
date: 2026-12-24 12:44:00 +0800
categories: [技术教程]
tags: [JavaScript, 错误处理, 调试]
---

这是「JavaScript 教程系列」卷一第 5 篇。代码出错是常态，关键是**让错误响亮、可定位、可恢复**，而不是静默吞掉或在生产环境炸出一堆看不懂的堆栈。

## 抛出与捕获异常

```js
function parseAge(input) {
  const n = Number(input)
  if (!Number.isInteger(n) || n < 0) {
    throw new Error(`Invalid age: ${input}`)
  }
  return n
}

try {
  const age = parseAge('abc')
  console.log(age)
} catch (err) {
  console.error('解析失败：', err.message)
} finally {
  console.log('总是执行')
}
```

- `throw` 可以是任意值，但**始终抛 `Error` 或其子类**，才能带上堆栈与类型
- `catch` 捕获对应 `try` 块里的同步异常（以及 `await` 的异步异常，见卷二）
- `finally` 无论成功失败都会执行，适合释放资源；但 `finally` 里的 `return` 会覆盖 `try`/`catch` 的返回值，别这么写

## 内置错误类型

| 类型 | 典型场景 |
| --- | --- |
| `Error` | 通用错误 |
| `TypeError` | 对 `null` 取属性、调用非函数 |
| `ReferenceError` | 访问未声明变量 |
| `SyntaxError` | 语法错误（通常在解析阶段就报） |
| `RangeError` | 数组长度为负、递归栈溢出 |
| `URIError` | `decodeURI` 参数非法 |

按类型区分处理：

```js
try {
  JSON.parse(text)
} catch (err) {
  if (err instanceof SyntaxError) {
    // 输入不是合法 JSON
  } else {
    throw err  // 不认识的错重新抛出去
  }
}
```

## 自定义错误

业务错误应带稳定的 `code`，方便上层判断和日志检索：

```js
class AppError extends Error {
  constructor(code, message, options = {}) {
    super(message, options)
    this.name = 'AppError'
    this.code = code
    this.cause = options.cause
  }
}

throw new AppError('INVALID_AGE', '年龄必须是非负整数', { cause: input })
```

调用方就可以按 `err.code` 分支，而不是脆弱地匹配 `err.message` 文案。`cause` 保留原始错误，便于溯源。

> 这和[ Agent Tools 教程]({{ '/posts/agent-tools-tutorial/' | relative_url }})里"错误要可恢复"的原则一致：给模型或上层一个稳定 code 和可操作提示，而不是裸堆栈。

## 不要静默吞掉错误

最常见的坏习惯：

```js
try {
  await doSomething()
} catch (err) {
  // 什么都不做，或只 console.log 然后继续
}
```

错误被吞掉后，程序带着错误状态继续跑，几步之后才以更诡异的方式崩掉，排查成本翻倍。

处理错误的三种正当方式：

1. **能恢复就恢复**：补默认值、重试、走降级路径
2. **不能处理就重抛**：加上下文后 `throw new AppError(..., { cause: err })`
3. **顶层统一兜底**：在入口处记录日志并向用户展示友好信息

## 常见错误场景

### JSON 解析外部输入

```js
function safeParse(text, fallback = null) {
  try {
    return JSON.parse(text)
  } catch {
    return fallback
  }
}
```

只有"输入可能非法且有明确降级值"时才该返回 fallback。

### 访问可能为 null 的属性

```js
user?.profile?.city ?? '未知'
```

可选链避免 `TypeError`，`??` 给默认值。

### 异步错误

`try/catch` 能捕获 `await` 的异常：

```js
try {
  const res = await fetch('/api/data')
  if (!res.ok) throw new Error(`HTTP ${res.status}`)
  const data = await res.json()
} catch (err) {
  console.error('请求失败：', err)
}
```

注意 `fetch` 只在**网络层失败**时 reject，HTTP 404/500 不会自动抛错，必须手动检查 `res.ok`。卷二会系统讲 Promise 与 `async/await`。

## 调试工具

### Node.js 调试

```bash
node --inspect-brk app.js
```

然后用 Chrome DevTools 打开 `chrome://inspect`，或在 VS Code 里配置 launch 断点调试。`--inspect-brk` 会在第一行暂停，方便从头跟。

常用断点手段：

```js
debugger            // 在有调试器附着时停在这里
console.log(obj)    // 简单直接，但记得清理
console.table(list) // 表格化查看数组/对象
console.trace()     // 打印调用堆栈
```

### 浏览器 DevTools

- **Sources**：打断点、单步执行、查看作用域与调用栈
- **Console**：`console.log` / `table` / `trace` / `time` / `timeEnd`
- **Network**：看请求状态、响应体、耗时
- **Performance**：定位长任务和掉帧（配合[事件循环]({{ '/posts/javascript-event-loop/' | relative_url }})理解）

### 打印对象的小技巧

```js
console.dir(obj, { depth: null })  // 展开深层嵌套
console.log({ name, age })         // 带变量名输出，比拼接清晰
```

## 错误边界与顶层兜底

在应用入口设最后一道防线：

```js
// Node.js
process.on('uncaughtException', err => {
  console.error('未捕获异常：', err)
  process.exitCode = 1
})
process.on('unhandledRejection', reason => {
  console.error('未处理的 Promise 拒绝：', reason)
})
```

这两个钩子是**兜底日志**，不是恢复机制——触发时进程状态可能已不一致，记录后应尽快退出并让进程管理器重启。真正该做的是在业务边界处正确处理错误。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [原型、类与 this]({{ '/posts/javascript-prototype-this/' | relative_url }}) |
| 卷一 · 本篇 | 错误处理与调试 |
| 卷一 · 后续 | [模块系统]({{ '/posts/javascript-modules/' | relative_url }}) · [事件循环]({{ '/posts/javascript-event-loop/' | relative_url }}) |
| 卷二 · 下一篇 | Promise 入门与实战（待发布） |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**`catch` 里什么都不做**。至少记录或重抛，别让程序带病运行。

**靠 `err.message` 字符串做判断**。定义稳定的 `err.code` 和自定义错误类。

**抛字符串或普通对象**。统一抛 `Error` 子类，才有堆栈和类型。

**`finally` 里 `return`**。会覆盖前面的返回值或异常，资源清理只做清理。

**以为 `fetch` 的 404 会进 `catch`**。必须手动检查 `res.ok`。

**把 `uncaughtException` 当恢复机制**。它只用于顶层记录，业务错误应在边界处理。

## 小结

错误处理的目标不是"不报错"，而是**让错误在正确层级被正确对待**：

- 抛 `Error` 子类，带稳定 `code` 与 `cause`
- 能恢复就恢复，不能处理就加上下文重抛，顶层统一兜底
- 绝不静默吞掉异常
- `try/catch` 管同步与 `await`；`fetch` 的 HTTP 状态要手动检查
- 调试用 `node --inspect-brk` 与浏览器 DevTools，断点比满屏 `console.log` 高效

至此卷一六篇全部写完：变量与函数 → 内置 API → 原型与 this → 模块 → 错误处理 → 事件循环。下一卷进入异步编程。

想深入的话，从这几个地方入手：

- [MDN：Error](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Error)
- [MDN：try...catch](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/try...catch)
- [Node.js：调试指南](https://nodejs.org/en/learn/getting-started/debugging)
