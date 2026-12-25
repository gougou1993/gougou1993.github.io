---
title: 响应式基础：ref、reactive 与 computed
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, 响应式]
---

这是「Vue.js 教程系列」卷一第 3 篇。Vue 3 的响应式系统是整个框架的心脏：理解 `ref`、`reactive`、`computed` 的差异，就理解了组件状态该怎么组织。

## ref：任意值的响应式引用

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const user = ref({ name: 'Ada' })

count.value++
user.value.name = 'Grace'
</script>

<template>
  <p>{{ count }} · {{ user.name }}</p>
</template>
```

要点：

- `ref` 包装任意类型（基本类型、对象、数组）
- **脚本里访问要 `.value`**，模板里自动解包，不需要 `.value`
- 适合：独立基本值、以后可能整体替换的对象、组件间传递的引用

## reactive：对象的响应式代理

```js
import { reactive } from 'vue'

const state = reactive({ count: 0, user: { name: 'Ada' } })
state.count++
state.user.name = 'Grace'
```

- 直接用，不用 `.value`
- **只能用于对象/数组**，不能包装基本类型
- 适合：一组强相关、整体使用的局部状态（如表单对象）

## ref 还是 reactive

| 场景 | 推荐 |
| --- | --- |
| 单个基本值（计数、开关、字符串） | `ref` |
| 会整体替换的对象（`user.value = newUser`） | `ref` |
| 字段多且就地修改的表单/状态对象 | `reactive` |
| 从组合式函数返回状态 | 优先 `ref`（解构不丢响应性） |

**拿不准就用 `ref`**：它更统一、解构更安全。

### 解构陷阱

```js
const state = reactive({ count: 0, name: 'Ada' })
let { count } = state   // ❌ 解构后 count 是普通数字，不再响应
count++
```

需要用 `toRefs`：

```js
import { toRefs } from 'vue'
const { count } = toRefs(state)
count.value++
```

`ref` 则没有这个问题（返回的就是引用，传递和解构都保活）。

## computed：派生状态

```js
import { ref, computed } from 'vue'

const items = ref([{ price: 10, active: true }, { price: 25, active: false }])
const total = computed(() =>
  items.value.filter(i => i.active).reduce((sum, i) => sum + i.price, 0)
)
```

特性：

- **缓存**：依赖不变时重复读取不重算
- **懒执行**：被读取时才计算
- **只读默认**：要可写需提供 getter/setter

```js
const fullName = computed({
  get: () => `${first.value} ${last.value}`,
  set: v => { [first.value, last.value] = v.split(' ') }
})
```

| | `computed` | 方法调用 |
| --- | --- | --- |
| 缓存 | 有 | 无，每次渲染都重算 |
| 适合 | 依赖状态的派生值 | 带参数的格式化、一次性动作 |

## 响应式代理的边界

```js
const state = reactive({ items: [] })
const raw = { a: 1 }
state.items.push(raw)
state.items[0] === raw   // false：访问时返回的是代理
```

- Vue 3 用 `Proxy` 实现深层响应式，无需 `Vue.set`
- 新增属性也能响应（不像 Vue 2）
- 但代理与原始对象不是同一个引用；需要原始对象用 `toRaw`
- 把响应式对象放进 `Map`/`Set` 或用 `JSON.stringify` 时要留意代理行为

[原型与对象]({{ '/posts/javascript-prototype-this/' | relative_url }})里讲过 Proxy 的语言基础，这里正是它的典型应用。

## 状态组织原则

```text
单一数据源：同一份状态只存一次，其余用 computed 派生
就近管理：组件私有状态放组件内，跨组件共享再上提（卷二 Pinia）
最小响应面：不需要响应的常量别包 ref/reactive
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [模板语法与指令]({{ '/posts/vue-templates/' | relative_url }}) |
| 卷一 · 本篇 | 响应式基础：ref、reactive 与 computed |
| 卷一 · 下一篇 | [侦听与生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }}) |
| 相关 | [JavaScript 原型与对象]({{ '/posts/javascript-prototype-this/' | relative_url }}) |
| 总览 | [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }}) |
| 导航页 | [Vue.js 系列]({{ '/vue/' | relative_url }}) |

## 踩坑与最佳实践

**脚本里忘了 `.value`**。这是 Vue 3 新手最高频错误，用 IDE 类型提示辅助。

**解构 `reactive` 后失去响应性**。用 `toRefs`，或优先 `ref`。

**用 `reactive` 包装基本类型**。无效，用 `ref`。

**模板里重复算派生值**。用 `computed` 缓存。

**存冗余状态**（同时存 `items` 和 `activeCount`）。派生值一律 `computed`，避免不同步。

## 小结

- `ref` 包装任意值，脚本需 `.value`、模板自动解包；默认优先选它
- `reactive` 只用于对象，直接访问，解构需 `toRefs`
- `computed` 提供带缓存的派生状态，单一数据源 + 派生优先
- Vue 3 基于 Proxy 实现深层响应，新增属性也能响应

下一篇讲副作用：侦听变化与生命周期钩子。

想深入的话，从这几个地方入手：

- [模板语法与指令]({{ '/posts/vue-templates/' | relative_url }})
- [侦听与生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }})
