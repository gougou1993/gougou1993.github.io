---
title: 数组、对象与常用内置 API
date: 2026-12-24 12:44:00 +0800
categories: [技术教程]
tags: [JavaScript, 数组, 内置API]
---

这是「JavaScript 教程系列」卷一第 2 篇。上一篇讲了变量、类型与函数，这篇把日常写代码最高频的数据结构与内置方法过一遍：数组、对象、解构、展开、`Map`/`Set`、`JSON`。

## 数组基础

```js
const nums = [1, 2, 3]
nums.push(4)          // 尾部追加，返回新长度
nums.pop()            // 尾部弹出，返回被删元素
nums.unshift(0)       // 头部插入（较慢，需移动所有元素）
nums.shift()          // 头部弹出（较慢）

nums.length           // 长度
nums[0]               // 按下标访问
nums.at(-1)           // 访问倒数第一个（ES2022）
```

`push`/`pop` 快，`unshift`/`shift` 慢——后者要移动整个数组。需要频繁从两端增删时考虑双端队列结构。

### 遍历与转换

| 方法 | 作用 | 返回 |
| --- | --- | --- |
| `forEach` | 逐个执行副作用 | `undefined` |
| `map` | 逐项转换 | 新数组（等长） |
| `filter` | 按条件筛选 | 新数组（变短） |
| `reduce` | 归约为一个值 | 任意值 |
| `find` / `findIndex` | 找第一个匹配项 | 元素 / 下标 |
| `some` / `every` | 是否存在 / 是否全部满足 | `boolean` |
| `flat` | 展平嵌套数组 | 新数组 |
| `sort` | 排序（**原地修改**） | 同一个数组 |

```js
const users = [
  { name: 'Ada', age: 36, active: true },
  { name: 'Grace', age: 85, active: false },
  { name: 'Linus', age: 55, active: true },
]

const names = users.filter(u => u.active).map(u => u.name)
// ['Ada', 'Linus']

const totalAge = users.reduce((sum, u) => sum + u.age, 0)
// 176
```

`reduce` 的第二个参数是累加器初值，别省略——空数组上没初值会抛错。

### sort 的坑

```js
[10, 2, 1].sort()          // [1, 10, 2] ← 默认按字符串排序！
[10, 2, 1].sort((a, b) => a - b) // [1, 2, 10] ✅
```

`sort` 默认把元素转成字符串比较，而且会**原地修改原数组**。不想改原数组先 `[...arr].sort(...)`。

### 常用切片方法

```js
const arr = [1, 2, 3, 4, 5]
arr.slice(1, 3)      // [2, 3]，不修改原数组
arr.splice(1, 2)     // [2, 3]，原地删除并从第 1 位起插入
```

`slice` 只读不改，`splice` 会改原数组，名字相近但行为不同。

## 对象

```js
const user = { name: 'Ada', age: 36 }
user.name            // 'Ada'
user['name']         // 'Ada'，动态键名时用
Object.keys(user)    // ['name', 'age']
Object.values(user)  // ['Ada', 36]
Object.entries(user) // [['name', 'Ada'], ['age', 36]]
```

### 解构与展开

```js
const { name, age = 0 } = user       // 对象解构，可给默认值
const { name: userName } = user      // 重命名
const [first, ...rest] = [1, 2, 3]   // 数组解构 + 剩余

const merged = { ...user, active: true }  // 浅合并
const { active, ...restUser } = merged    // 排除某个字段
```

展开是**浅拷贝**：嵌套对象仍共享引用。深拷贝需要 `structuredClone(obj)`（Node 17+ 与浏览器均支持）或专门库。

### 可选链与空值合并

```js
user.profile?.city          // profile 不存在时返回 undefined，不报错
user.getAddress?.()         // 方法不存在时安全跳过
const displayName = user.nickname ?? '匿名'  // 仅 null/undefined 时用默认值
```

`??` 和 `||` 不同：`0`、`''`、`false` 是有效值，用 `||` 会被误替换，`??` 不会。

## Map 与 Set

| 类型 | 是什么 | 适合 |
| --- | --- | --- |
| `Map` | 键值对集合，键可以是任意类型 | 需要对象作键、频繁增删、要求插入顺序 |
| `Set` | 不重复的值集合 | 去重、成员判断 |

```js
const counts = new Map()
counts.set('a', 1)
counts.set('a', counts.get('a') + 1)
for (const [key, value] of counts) {
  console.log(key, value)
}

const unique = [...new Set([1, 2, 2, 3])] // [1, 2, 3]
new Set([1, 2, 3]).has(2)                  // true，O(1)
```

用普通对象当字典时，键会被转成字符串，且可能撞上 `toString`、`__proto__` 等原型属性。需要真正的字典时用 `Map` 更安全。

## JSON

```js
const text = JSON.stringify({ name: 'Ada', tags: ['js'] })
const data = JSON.parse(text)
```

注意：

- `JSON.stringify` 会忽略 `undefined`、函数、`Symbol` 字段
- 循环引用会抛 `TypeError`
- `JSON.parse` 对非法 JSON 抛异常，解析外部输入要 `try/catch`
- 大对象序列化可加第三个参数做缩进：`JSON.stringify(obj, null, 2)`

## 实战：数据清洗管道

把数组方法串起来，写一段常见的业务处理：

```js
const orders = [
  { id: 1, amount: 120, status: 'paid' },
  { id: 2, amount: 0, status: 'paid' },
  { id: 3, amount: 80, status: 'cancelled' },
  { id: 4, amount: 250, status: 'paid' },
]

const summary = orders
  .filter(o => o.status === 'paid' && o.amount > 0)
  .map(o => ({ ...o, amountWithTax: o.amount * 1.06 }))
  .reduce((acc, o) => {
    acc.total += o.amountWithTax
    acc.ids.push(o.id)
    return acc
  }, { total: 0, ids: [] })

console.log(summary)
// { total: 392.2, ids: [1, 4] }
```

这种"筛选 → 转换 → 归约"的链式风格是 JS 数据处理的主流写法，每一步职责单一、容易测试。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [变量、类型与函数]({{ '/posts/javascript-basics/' | relative_url }}) |
| 卷一 · 本篇 | 数组、对象与常用内置 API |
| 卷一 · 后续 | [模块系统]({{ '/posts/javascript-modules/' | relative_url }}) · [事件循环]({{ '/posts/javascript-event-loop/' | relative_url }}) |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**`sort` 不加比较函数**。数字排序必须传 `(a, b) => a - b`。

**`sort` / `splice` 原地修改**。不想改原数组先复制。

**用 `||` 给默认值**。可能合法的 `0`、`''`、`false` 会被误覆盖，用 `??`。

**把展开当深拷贝**。`{ ...obj }` 只拷一层，嵌套对象仍共享引用。

**用普通对象当任意键字典**。键会被字符串化且有原型污染风险，用 `Map`。

**`reduce` 省略初值**。空数组会报错，始终显式给初值。

## 小结

这一篇覆盖了日常数据处理的主力工具：

- 数组：`map` / `filter` / `reduce` / `find` / `some` / `every`，注意 `sort` 与 `splice` 的原地修改
- 对象：解构、展开、可选链 `?.`、空值合并 `??`
- `Map` / `Set`：任意键字典与去重
- `JSON`：序列化与解析，注意丢失的字段和循环引用

把这些方法练熟，写业务代码会顺手很多。下一篇进入 JS 最容易让人困惑的部分：原型、类与 `this`。

想深入的话，从这几个地方入手：

- [MDN：Array](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN：Object](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object)
- [MDN：Map 与 Set](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide/Keyed_collections)
