---
title: 状态与渲染：useState 与不可变性
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, Hooks, 状态]
---

这是「React 教程系列」卷二第 1 篇。React 的状态更新不是"改变量"，而是"提交一个新值并触发重渲染"。理解不可变性，才能避开一半以上的 React bug。

## useState 基本用法

```jsx
import { useState } from 'react'

const [count, setCount] = useState(0)
setCount(1)          // 直接给新值
setCount(c => c + 1) // 函数式更新：基于最新值
```

**函数式更新**在连续多次更新或异步场景下更安全：

```jsx
// ❌ 两次基于同一个旧值，结果只 +1
setCount(count + 1)
setCount(count + 1)

// ✅ 每次基于最新值，结果 +2
setCount(c => c + 1)
setCount(c => c + 1)
```

## 不可变更新对象与数组

```jsx
const [user, setUser] = useState({ name: 'Ada', age: 36 })

// ❌ 原地修改：引用没变，React 可能不重渲染
user.age = 37
setUser(user)

// ✅ 创建新对象
setUser(prev => ({ ...prev, age: 37 }))
```

数组同理：

| 操作 | ❌ 原地改 | ✅ 不可变 |
| --- | --- | --- |
| 添加 | `arr.push(x)` | `[...arr, x]` |
| 删除 | `arr.splice(i, 1)` | `arr.filter((_, j) => j !== i)` |
| 修改 | `arr[i] = x` | `arr.map((v, j) => j === i ? x : v)` |
| 排序 | `arr.sort()` | `[...arr].sort()` |

React 靠**引用比较**判断状态是否变化；原地修改保持同一引用，可能跳过渲染，也让时间旅行、记忆化与并发渲染失效。

## 状态更新是异步批处理的

```jsx
setCount(1)
console.log(count)   // 仍是旧值！本次渲染的 count 不会立刻变
```

状态和渲染是两回事：`setState` 安排一次重渲染，**下一次渲染时 `count` 才是新值**。需要基于更新后的状态做副作用，用 `useEffect`（下一篇）。

## 什么该放 state

| 数据 | 放 state？ |
| --- | --- |
| 会变化且影响渲染 | 是 |
| 可由现有 state 算出 | **否，用派生变量**（`const total = items.reduce(...)`） |
| 仅逻辑使用、不需渲染 | 否，用 `useRef` |
| 从服务端拿的缓存 | 可考虑专用数据缓存库（卷三第 10 篇） |

**别存冗余派生状态**：同时存 `items` 与 `activeCount`，容易不同步；直接每次渲染算出来（或大计算量用 `useMemo`，见[性能 Hooks]({{ '/posts/react-performance-hooks/' | relative_url }})）。

## 与 Vue 响应式的对照

| | Vue 3 | React |
| --- | --- | --- |
| 修改方式 | `state.count++`（代理自动追踪） | `setCount(c => c + 1)`（新值） |
| 对象局部改 | 直接改字段 | 展开创建新引用 |
| 检测 | 细粒度依赖追踪 | 组件函数重跑 + diff |

[Vue 响应式基础]({{ '/posts/vue-reactivity/' | relative_url }})里"代理深层响应"的便利，在 React 里换成"显式不可变 + 重渲染"的明确性——各有取舍。

## useReducer：复杂状态逻辑

```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'add': return [...state, action.item]
    case 'remove': return state.filter(i => i.id !== action.id)
    default: return state
  }
}
const [items, dispatch] = useReducer(reducer, [])
dispatch({ type: 'add', item })
```

当多个状态字段总是一起更新、或更新逻辑较复杂时，`useReducer` 把"怎么变"集中到纯函数，便于测试（见[可测性设计]({{ '/posts/se-testability/' | relative_url }})）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [组件结构与组合模式]({{ '/posts/react-composition/' | relative_url }}) |
| 卷二 · 本篇 | 状态与渲染：useState 与不可变性 |
| 卷二 · 下一篇 | [副作用与清理：useEffect]({{ '/posts/react-effects/' | relative_url }}) |
| 对照 | [Vue 响应式基础]({{ '/posts/vue-reactivity/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

## 踩坑与最佳实践

**原地改对象/数组再 setState**。引用不变可能不渲染，用展开/map/filter 创建新值。

**连续更新用旧值**。`setCount(c => c + 1)` 函数式更新。

**setState 后马上读 state**。读到的是本轮旧值，副作用放 `useEffect`。

**把派生值存成 state**。每次渲染算，或用 `useMemo`。

**所有状态都塞一个巨型对象**。按语义拆多个 `useState` 或用 `useReducer`。

## 小结

- `useState` 提交新值触发重渲染，连续更新用函数式形式
- 对象与数组一律**不可变更新**（展开、map、filter、slice）
- 状态更新是异步批处理的，本轮读不到新值
- 只存不可派生的最小状态；复杂逻辑用 `useReducer`

下一篇讲副作用：怎么与外部系统同步且不出错。

想深入的话，从这几个地方入手：

- [副作用与清理：useEffect]({{ '/posts/react-effects/' | relative_url }})
- [Vue 响应式基础]({{ '/posts/vue-reactivity/' | relative_url }})
