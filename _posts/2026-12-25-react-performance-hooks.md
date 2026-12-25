---
title: 派生状态与性能：useMemo、useCallback、useRef
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, Hooks, 性能]
---

这是「React 教程系列」卷二第 3 篇。三个 Hook 分别解决**昂贵计算缓存、函数引用稳定、不触发渲染的可变值**。它们常被滥用，先讲什么时候不用。

## useMemo：缓存昂贵派生值

```jsx
const visible = useMemo(
  () => items.filter(i => i.active).sort((a, b) => a.name.localeCompare(b.name)),
  [items]
)
```

- 依赖不变则复用上次结果，避免每次渲染重算
- **适合真有计算量的场景**（大列表过滤排序、复杂转换）
- 简单计算（`a + b`、`items.length`）直接算，别包 `useMemo`——缓存本身也有成本

与[ Vue computed]({{ '/posts/vue-reactivity/' | relative_url }})相似，但 Vue 自动追踪依赖，React 要手写依赖数组。

## useCallback：稳定函数引用

```jsx
const handleSelect = useCallback(id => {
  setSelected(id)
}, [])
```

用途主要是：

1. 把函数传给 `React.memo` 包裹的子组件，避免引用变化导致子组件重渲染
2. 作为 `useEffect` 的依赖，避免每次渲染都触发 Effect

```jsx
const Child = React.memo(function Child({ onSelect }) { /* ... */ })
```

**不需要到处包 `useCallback`**：函数每次重建本身很便宜，只有它作为 memo 子组件的 prop 或 Effect 依赖时才有价值。

## useRef：不触发渲染的可变值

```jsx
const inputRef = useRef(null)      // 访问 DOM
const timerRef = useRef(null)      // 存定时器 id
const prevRef = useRef(count)      // 存上一次的值

useEffect(() => {
  prevRef.current = count
}, [count])
```

| | `useState` | `useRef` |
| --- | --- | --- |
| 改变是否触发重渲染 | 是 | **否** |
| 用途 | 影响视图的数据 | DOM 引用、计时器、上次值、不渲染的缓存 |

**别用 ref 绕过状态**：如果值变化需要反映到界面，就该用 state。

## 三个 Hook 的决策表

| 问题 | 选 |
| --- | --- |
| 结果需要显示，且计算昂贵 | `useMemo` |
| 函数要传给 `React.memo` 子组件或作 Effect 依赖 | `useCallback` |
| 需要记住一个值但不想触发渲染 | `useRef` |
| 只是普通计算 / 普通函数 | 都不用 |

## 性能排查顺序

```text
1. 先用 React DevTools Profiler 找出真正慢的组件
2. 看是不是渲染次数太多（状态粒度、Context 范围）
3. 看是不是单次渲染太重（列表虚拟化、拆分组件）
4. 最后才考虑 useMemo / useCallback / React.memo
```

**过早记忆化反而增加复杂度与内存占用**，和[软件工程性能优化]({{ '/posts/css-performance/' | relative_url }})"先量再优化"一致。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [useEffect]({{ '/posts/react-effects/' | relative_url }}) |
| 卷二 · 本篇 | useMemo、useCallback、useRef |
| 卷二 · 下一篇 | [状态组织：上提、Context 与 Zustand]({{ '/posts/react-state-architecture/' | relative_url }}) |
| 相关 | [Vue computed]({{ '/posts/vue-reactivity/' | relative_url }}) · [性能度量]({{ '/posts/css-performance/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

## 踩坑与最佳实践

**所有函数都包 `useCallback`**。增加噪音，只在引用稳定性真的有价值时用。

**所有计算都包 `useMemo`**。简单计算直接算。

**用 ref 存要显示的值**。改 ref 不触发渲染，界面不会更新。

**依赖数组漏项或乱填**。与 `useEffect` 一样，声明真实依赖。

**没测量就优化**。用 Profiler 定位再动手。

## 小结

- `useMemo` 缓存昂贵派生值，`useCallback` 稳定函数引用，`useRef` 存不触发渲染的可变值
- 三者都有成本，只在真实场景使用
- 先由 Profiler 定位瓶颈，再决定记忆化
- 依赖数组要诚实，与 `useEffect` 同理

下一篇讲状态组织：什么时候上提、什么时候用 Context、什么时候上外部 Store。

想深入的话，从这几个地方入手：

- [useEffect]({{ '/posts/react-effects/' | relative_url }})
- [状态组织]({{ '/posts/react-state-architecture/' | relative_url }})
