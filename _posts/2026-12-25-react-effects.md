---
title: 副作用与清理：useEffect
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, Hooks, 副作用]
---

这是「React 教程系列」卷二第 2 篇。`useEffect` 用来让组件与**外部系统**同步：请求、订阅、定时器、DOM API。它也是最容易误用的 Hook。

## 依赖数组决定何时执行

```jsx
useEffect(() => {
  document.title = `共 ${count} 条`
}, [count])   // count 变化时才重跑
```

| 写法 | 执行时机 |
| --- | --- |
| `useEffect(fn)` | 每次渲染后 |
| `useEffect(fn, [])` | 仅挂载后一次 |
| `useEffect(fn, [a, b])` | 挂载 + a/b 变化时 |
| `useEffect(fn, [])` + 返回清理函数 | 挂载、卸载时清理 |

依赖数组用 `Object.is` 逐项比较；对象/数组每次渲染都是新引用，会导致每次都重跑。

## 清理函数：防泄漏与竞态

```jsx
useEffect(() => {
  const controller = new AbortController()
  fetch(`/api/posts?q=${keyword}`, { signal: controller.signal })
    .then(r => r.json())
    .then(setPosts)
    .catch(e => { if (e.name !== 'AbortError') setError(e) })

  return () => controller.abort()   // 依赖变化或卸载时取消旧请求
}, [keyword])
```

**没有清理是 React 最常见的 bug 来源**：快速输入时旧请求晚到覆盖新结果，或定时器/事件监听在卸载后继续跑。与[ Vue onCleanup]({{ '/posts/vue-watch-lifecycle/' | relative_url }})、[小程序 onUnload]({{ '/posts/wmp-lifecycle-routing/' | relative_url }})的清理原则一致：**谁注册，谁清理**。

### 定时器与订阅

```jsx
useEffect(() => {
  const id = setInterval(() => setNow(Date.now()), 1000)
  return () => clearInterval(id)
}, [])
```

## 什么时候不需要 Effect

**很多代码不该写在 `useEffect` 里**：

| 场景 | 别这样 | 应该 |
| --- | --- | --- |
| 由 props/state 算出值 | `useEffect` 里 setState | 渲染时直接计算 / `useMemo` |
| 事件触发的逻辑 | 改 state 再靠 Effect 响应 | 直接写在事件处理函数里 |
| 响应某个状态变化做请求 | 监听派生 state | 在触发事件里发请求，或交给[数据缓存库]({{ '/posts/react-data-fetching/' | relative_url }}) |

React 官方文档反复强调：**Effect 是"与外部系统同步"的逃生舱，不是数据流的替代品**。先问"能不能在渲染或事件里做"。

## 依赖数组的诚实原则

```jsx
// ❌ 漏了 keyword，闭包里读到旧值
useEffect(() => { fetch(`/api?q=${keyword}`) }, [])

// ✅ 用到谁就声明谁
useEffect(() => { fetch(`/api?q=${keyword}`) }, [keyword])
```

如果加进依赖后 Effect 重跑太频繁，通常说明**该把逻辑挪出 Effect 或用 ref/函数式更新**，而不是删依赖骗过 linter（ESLint 的 `react-hooks/exhaustive-deps` 规则会提醒）。

## 严格模式下的双调用

开发模式 `StrictMode` 会故意挂载→卸载→再挂载一次，以暴露缺失的清理逻辑。**Effect 执行两次不是 bug**，而是帮你发现"没清理定时器/请求"的问题；生产构建只执行一次。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [useState 与不可变性]({{ '/posts/react-state/' | relative_url }}) |
| 卷二 · 本篇 | 副作用与清理：useEffect |
| 卷二 · 下一篇 | [useMemo / useCallback / useRef]({{ '/posts/react-performance-hooks/' | relative_url }}) |
| 相关 | [Vue 侦听与生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }}) · [并发与取消]({{ '/posts/javascript-concurrency-tool/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

## 踩坑与最佳实践

**Effect 里没清理请求/定时器**。竞态与内存泄漏，返回清理函数。

**依赖数组漏项**。闭包读到旧值，用到谁声明谁。

**用 Effect 同步派生状态**。渲染时直接算。

**依赖放对象/数组每次都变**。拆基本类型依赖，或用 `useMemo` 稳定引用。

**把 StrictMode 双调用当 bug**。它是在帮你验证清理是否完整。

## 小结

- `useEffect` 用于与外部系统同步，依赖数组控制执行时机
- 返回清理函数取消请求、定时器与订阅，防泄漏与竞态
- 派生值与事件逻辑不应塞进 Effect
- 依赖要诚实声明，用 `exhaustive-deps` 兜底；StrictMode 双调用是特性

下一篇看三个容易误用的性能/引用 Hook。

想深入的话，从这几个地方入手：

- [useState 与不可变性]({{ '/posts/react-state/' | relative_url }})
- [Vue 侦听与生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }})
