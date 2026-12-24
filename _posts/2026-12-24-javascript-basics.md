---
title: JavaScript 入门与实战：变量、类型与函数
date: 2026-12-24 12:44:00 +0800
categories: [技术教程]
tags: [JavaScript, 基础]
---

这是「JavaScript 教程系列」卷一第一篇。假定你装好了 Node.js（没装先看 [nvm 入门与实战]({{ '/posts/nvm-tutorial/' | relative_url }})），会用终端跑 `node`。这篇把语言最底层的几块讲清：值、类型、变量、函数、作用域、闭包。

## 运行一段 JavaScript

建一个 `hello.js`：

```js
console.log('Hello, JavaScript!')
console.log(process.version)
```

运行：

```bash
node hello.js
```

也可以直接 `node` 进入交互式 REPL，敲一行看一行，适合试语法。

## 变量声明

JS 有三种声明方式，现代代码基本只用后两种：

| 声明 | 作用域 | 可重新赋值 | 提升 | 建议 |
| --- | --- | --- | --- | --- |
| `var` | 函数作用域 | 是 | 是（初始化为 undefined） | 避免使用 |
| `let` | 块作用域 | 是 | 有暂时性死区 | 需要改变时用 |
| `const` | 块作用域 | 否 | 有暂时性死区 | 默认选择 |

```js
const PI = 3.14159
let count = 0
count += 1

// const 禁止重新赋值，但对象内容仍可改
const user = { name: 'Ada' }
user.name = 'Grace'   // ✅
// user = {}          // ❌ TypeError
```

默认用 `const`，只有确实需要重新赋值才换 `let`。这能让读代码的人一眼看出哪些绑定不会变。

> `var` 的历史遗留问题：它没有块作用域，在 `if` 或 `for` 里声明会泄漏到函数外层，还允许重复声明。新代码没有理由再用它。

## 数据类型

JS 有 8 种原始类型 + 对象类型：

| 类型 | 例子 |
| --- | --- |
| `number` | `42`、`3.14`、`NaN`、`Infinity` |
| `bigint` | `9007199254740993n` |
| `string` | `'hi'`、`"hi"`、`` `hi` `` |
| `boolean` | `true`、`false` |
| `undefined` | 未赋值的变量 |
| `null` | 显式表示"空" |
| `symbol` | `Symbol('id')` |
| `object` | `{}`、`[]`、函数、日期…… |

几个容易踩的点：

- `typeof null === 'object'` 是历史 bug，判空要用 `value === null`
- `NaN !== NaN`，判断 NaN 用 `Number.isNaN(x)`
- 数字都是双精度浮点，`0.1 + 0.2 !== 0.3`；比较小数用容差
- `undefined` 是"没给值"，`null` 是"主动设为空"，语义不同

### 类型检查

```js
typeof 42           // 'number'
Array.isArray([1])  // true
Number.isNaN(NaN)   // true
```

### 模板字符串

```js
const name = 'Ada'
const age = 36
console.log(`${name} is ${age} years old`)
```

反引号字符串支持多行和插值，比字符串拼接清晰得多。

## 真值与类型转换

JS 在需要布尔值时会自动转换。以下值都是 **falsy**：

```js
false, 0, -0, 0n, '', null, undefined, NaN
```

其余全为 truthy。注意空数组 `[]`、空对象 `{}` 都是 **truthy**：

```js
Boolean([])   // true
Boolean({})   // true
```

判断数组是否为空要用 `arr.length > 0`，别写 `if (arr)`。

### == 与 ===

```js
'42' == 42    // true  （隐式转换）
'42' === 42   // false （严格相等）
```

**永远用 `===` 和 `!==`**，避免隐式类型转换带来的意外。

## 函数

### 几种写法

```js
// 函数声明（会提升）
function add(a, b) {
  return a + b
}

// 函数表达式
const multiply = function (a, b) {
  return a * b
}

// 箭头函数（最常用）
const subtract = (a, b) => a - b
const square = x => x * x
const greet = name => {
  const msg = `Hello, ${name}`
  return msg
}
```

箭头函数简洁，但**没有自己的 `this`**（卷一第 3 篇会讲），且不能作为构造函数。

### 默认参数、剩余参数、展开

```js
function greet(name = 'world', ...tags) {
  return `Hello, ${name}. Tags: ${tags.join(', ')}`
}

const nums = [1, 2, 3]
const copy = [...nums, 4]      // [1, 2, 3, 4]
const point = { x: 1, y: 2 }
const full = { ...point, z: 3 } // { x: 1, y: 2, z: 3 }
```

`...` 在参数位置是收集剩余参数，在数组/对象字面量里是展开，用途不同但符号相同。

## 作用域与闭包

`let` / `const` 有块作用域：

```js
if (true) {
  const x = 10
}
// console.log(x)  // ReferenceError
```

**闭包**指函数"记住"了它定义时所在的词法环境，即使外层函数已经返回：

```js
function makeCounter() {
  let count = 0
  return () => ++count
}

const counter = makeCounter()
console.log(counter()) // 1
console.log(counter()) // 2
console.log(counter()) // 3
```

`count` 没有被销毁，因为返回的函数仍然引用它。闭包是 JS 里实现私有状态、工厂函数、柯里化的基础——后面讲模块、异步、React Hooks 都会反复遇到。

### 一个常见坑：循环里的变量

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0)
}
// 输出 3, 3, 3（var 只有一个变量）

for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0)
}
// 输出 0, 1, 2（每轮迭代都有独立的 i）
```

这也是 `let` 优于 `var` 的经典理由。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 本篇 | JavaScript 入门与实战：变量、类型与函数 |
| 卷一 · 后续 | [模块系统]({{ '/posts/javascript-modules/' | relative_url }}) · [事件循环]({{ '/posts/javascript-event-loop/' | relative_url }}) |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**默认用 `const`**。需要重新赋值再改 `let`，别用 `var`。

**用 `===` 不用 `==`**。隐式转换是 bug 温床。

**判空要区分 `null` 与 `undefined`**。判数组空用 `length`，别依赖 truthy。

**小数比较用容差**。`Math.abs(a - b) < 1e-9` 而不是 `a === b`。

**箭头函数不是万能替代**。需要自己的 `this` 或作为构造函数时，用普通函数。

## 小结

这一篇铺了 JS 的地基：

- `const` 默认、`let` 可变、不用 `var`
- 8 种原始类型 + 对象；注意 `typeof null`、`NaN`、`0.1 + 0.2`
- `===` 严格相等，记清 falsy 列表
- 函数声明、表达式、箭头函数；默认参数、剩余参数、展开
- 块作用域与闭包——函数会记住定义时的环境

下一篇补上数组、对象与常用内置 API，把数据处理的基本功练熟。

想深入的话，从这几个地方入手：

- [MDN：JavaScript 基础](https://developer.mozilla.org/zh-CN/docs/Learn/JavaScript/First_steps)
- [JavaScript.info：基础](https://zh.javascript.info/first-steps)
- [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }})
