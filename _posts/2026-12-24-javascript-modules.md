---
title: 模块系统：从 CommonJS 到 ESM
date: 2026-12-24 12:44:00 +0800
categories: [技术教程]
tags: [JavaScript, ESM, CommonJS]
---

早期的 JavaScript 没有模块系统，所有脚本共享一个全局作用域，靠 `<script>` 标签顺序加载。后来社区和官方先后给出了方案：CommonJS、AMD、UMD，最终收敛到官方标准 **ESM（ES Modules）**。

这一篇讲清两种主流格式怎么写、怎么互相影响，以及项目里怎么选。理解模块是理解打包工具、TypeScript 和 Node 现代生态的前提。

## 为什么需要模块

没有模块时：

```html
<script src="utils.js"></script>
<script src="app.js"></script>
```

`utils.js` 里的变量全在全局，命名冲突、依赖顺序、循环引用都靠人肉管理。模块系统提供三件事：

- **作用域隔离**：每个文件有自己的作用域，不污染全局
- **显式依赖**：导入什么、导出什么一目了然
- **可组合**：文件之间按需引用，便于复用与测试

## CommonJS

Node.js 早期采用的格式，用 `require` 和 `module.exports`：

```js
// math.cjs
function add(a, b) {
  return a + b
}
module.exports = { add }

// 或逐个导出
exports.add = add
```

```js
// app.cjs
const { add } = require('./math.cjs')
console.log(add(1, 2))
```

特点：

- **运行时加载**：`require` 是函数调用，可以在条件分支里动态触发
- **同步**：适合服务端本地文件读取，不适合浏览器网络加载
- **导出是值的拷贝**（基本类型）：导出后修改原模块内部变量，导入方看到的是旧值

## ESM（ES Modules）

语言层面的官方标准，用 `import` / `export`：

```js
// math.mjs
export function add(a, b) {
  return a + b
}
export const PI = 3.14159
export default function multiply(a, b) {
  return a * b
}
```

```js
// app.mjs
import multiply, { add, PI } from './math.mjs'
// 或整体导入
import * as math from './math.mjs'

console.log(add(1, 2), multiply(2, 3), PI)
```

特点：

- **静态结构**：`import` / `export` 必须在顶层，模块依赖在代码执行前就能确定（打包工具据此做 tree-shaking）
- **异步加载**：浏览器原生支持，Node 也支持
- **导出是活绑定（live binding）**：导入方看到的是原模块变量的最新值

```js
// counter.mjs
export let count = 0
export function inc() { count++ }

// app.mjs
import { count, inc } from './counter.mjs'
console.log(count) // 0
inc()
console.log(count) // 1  ← live binding
```

## Node.js 里怎么选格式

Node 根据以下规则判断一个 `.js` 文件的模块格式：

| 条件 | 格式 |
| --- | --- |
| `.mjs` 扩展名 | ESM |
| `.cjs` 扩展名 | CommonJS |
| `.js` 且最近 `package.json` 的 `"type": "module"` | ESM |
| `.js` 其他情况 | CommonJS |

现代项目建议在 `package.json` 里显式声明：

```json
{
  "name": "my-app",
  "type": "module"
}
```

这样 `.js` 一律按 ESM 解析；需要 CommonJS 时写成 `.cjs`。

> ESM 里导入本地文件**必须带扩展名**：`import { add } from './math.js'` 不能省略 `.js`。CommonJS 的 `require('./math')` 则会自动补。这是从 CJS 迁到 ESM 最常见的报错（`ERR_MODULE_NOT_FOUND`）。

## 动态导入

ESM 也支持按需异步加载：

```js
const { default: dayjs } = await import('dayjs')
```

或在浏览器里：

```js
button.addEventListener('click', async () => {
  const { renderChart } = await import('./chart.js')
  renderChart()
})
```

打包工具会据此做代码分割，首屏只加载必要代码。

## 互操作

ESM 可以导入 CommonJS：

```js
import pkg from './legacy.cjs'   // 拿到 module.exports
const { foo } = pkg
```

CommonJS 里加载 ESM 则**不能直接用 `require`**（Node 22+ 在特定条件下支持 `require(esm)`，但别依赖），要用动态 `import()`：

```js
const { add } = await import('./math.mjs')
```

## 循环依赖

两个模块互相导入：

```text
a.js → b.js → a.js
```

- **CommonJS**：运行时按加载顺序逐步执行，可能拿到未完成导出的空对象
- **ESM**：静态分析后建立绑定，未初始化的绑定在访问时抛 `ReferenceError`

无论哪种格式，循环依赖都难维护。典型解法是**抽取公共模块**，把共享部分移到第三个文件，让依赖重新变成树。

## 包入口：main、exports、type

发布 npm 包时，`package.json` 的入口字段决定别人怎么导入：

```json
{
  "type": "module",
  "main": "./dist/index.cjs",
  "module": "./dist/index.mjs",
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs"
    }
  }
}
```

`exports` 是现代方案，能按导入方式（ESM vs CJS）给不同入口，还能限制外部访问哪些子路径。写库时优先用 `exports`，`main` 作为兼容回退。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [JavaScript 入门与实战]({{ '/posts/javascript-basics/' | relative_url }}) |
| 卷一 · 本篇 | 模块系统：从 CommonJS 到 ESM |
| 卷一 · 后续 | [事件循环与并发模型]({{ '/posts/javascript-event-loop/' | relative_url }}) |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**新项目默认 ESM**。在 `package.json` 写 `"type": "module"`。

**ESM 导入忘记扩展名**。本地路径必须写全，如 `./utils.js`。

**ESM 里用 `__dirname` / `__filename`**。这两个是 CommonJS 变量，ESM 下用 `import.meta.url` 配合 `fileURLToPath`。

**在 ESM 里 `require`**。别混用，需要导入 CJS 用 `import`，CJS 导入 ESM 用动态 `import()`。

**循环依赖靠运气**。抽取公共模块，把环打破。

**混淆 `export default` 与命名导出**。工具库优先命名导出，便于 tree-shaking 和 IDE 补全。

## 小结

模块系统解决的是"文件之间怎么组织"：

- **CommonJS**：`require` / `module.exports`，运行时同步加载，`require('./x')` 可省扩展名
- **ESM**：`import` / `export`，静态结构、活绑定、支持浏览器与动态导入，本地路径必须带扩展名
- **Node 选择**：`.mjs` / `.cjs` 显式区分，或 `package.json` 的 `"type": "module"`
- **发布包**：用 `exports` 按导入方式给不同入口

现代项目默认 ESM，必要时用 `.cjs` 兼容老代码。理解模块，后面看[构建工具]({{ '/posts/javascript-roadmap/' | relative_url }})（卷四待发布）和 TypeScript 的模块解析就会顺畅很多。

想深入的话，从这几个地方入手：

- [MDN：JavaScript modules](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide/Modules)
- [Node.js：Modules 文档](https://nodejs.org/api/modules.html) 与 [ESM 文档](https://nodejs.org/api/esm.html)
- [npm 入门与实战]({{ '/posts/npm-tutorial/' | relative_url }})——包管理与 `package.json`
