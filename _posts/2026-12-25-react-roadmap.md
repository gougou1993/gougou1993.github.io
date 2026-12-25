---
title: React 学习路线总览
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, 学习路线]
---

这是「React 教程系列」的总入口。博客之前完成了 [HTML]({{ '/html/' | relative_url }})、[CSS]({{ '/css/' | relative_url }})、[JavaScript]({{ '/js/' | relative_url }}) 与 [Vue.js]({{ '/vue/' | relative_url }})，这套系列补上另一大主流前端框架，以 **React 18/19 函数组件 + Hooks** 为主线。

## React 与 Vue 的心智差异

| | Vue 3 | React |
| --- | --- | --- |
| 视图 | 模板 + 指令 | JSX（JavaScript 里写结构） |
| 状态 | 响应式代理，改了自动更新 | **不可变状态，setState 触发重渲染** |
| 副作用 | `watch` / 生命周期钩子 | `useEffect` + 依赖数组 |
| 生态 | 官方路由与状态库 | 社区选型（React Router、TanStack Query、Zustand） |

两者的共同点是**组件化 + 单向数据流 + 声明式视图**；差别在"状态变了以后，框架怎么知道该更新什么"。理解这一点，比背 Hook API 重要得多。

## 与已有系列的关系

| 已有文章 | 本系列怎么用 |
| --- | --- |
| [HTML]({{ '/posts/html-basics/' | relative_url }}) · [表单]({{ '/posts/html-forms/' | relative_url }}) | JSX 与受控表单的对照 |
| [CSS]({{ '/css/' | relative_url }}) | 组件样式与布局基础 |
| [JavaScript]({{ '/posts/javascript-basics/' | relative_url }}) · [TypeScript]({{ '/posts/typescript-basics/' | relative_url }}) | 逻辑语言与类型 |
| [Vite]({{ '/posts/vite-bundler/' | relative_url }}) · [Vitest]({{ '/posts/javascript-testing/' | relative_url }}) | 构建与测试底座 |
| [Vue.js 系列]({{ '/vue/' | relative_url }}) | 对照阅读，第 12 篇同题实战 |

## 学习路线

```text
卷一 · 基础与渲染：项目与 JSX → props/列表 → 受控表单 → 组合模式
        ↓
卷二 · Hooks 与状态：useState → useEffect → useMemo/useRef → Context/Zustand
        ↓
卷三 · 路由数据与工程：React Router → 数据获取 → TS/测试 → 同题实战
```

## 篇目导航

侧栏 [React 系列]({{ '/react/' | relative_url }}) 有完整目录。

### 卷一 · 基础与渲染

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [React 入门：创建项目与 JSX]({{ '/posts/react-getting-started/' | relative_url }}) | 已发布 |
| 2 | [props、条件与列表渲染]({{ '/posts/react-props-rendering/' | relative_url }}) | 已发布 |
| 3 | [事件与表单：受控组件]({{ '/posts/react-forms/' | relative_url }}) | 已发布 |
| 4 | [组件结构与组合模式]({{ '/posts/react-composition/' | relative_url }}) | 已发布 |

### 卷二 · Hooks 与状态

5. [状态与渲染：useState 与不可变性]({{ '/posts/react-state/' | relative_url }})
6. [副作用与清理：useEffect]({{ '/posts/react-effects/' | relative_url }})
7. [派生状态与性能：useMemo、useCallback、useRef]({{ '/posts/react-performance-hooks/' | relative_url }})
8. [状态组织：上提、Context 与 Zustand]({{ '/posts/react-state-architecture/' | relative_url }})

### 卷三 · 路由、数据与工程

9. [React Router 与单页应用]({{ '/posts/react-router/' | relative_url }})
10. [数据获取与缓存]({{ '/posts/react-data-fetching/' | relative_url }})
11. [TypeScript、测试与工程化]({{ '/posts/react-testing/' | relative_url }})
12. [实战：用 React + Vite 做一个内容管理界面]({{ '/posts/react-journey/' | relative_url }})

## 怎么读

- **按顺序读卷一、卷二**：建立"不可变状态 → 重渲染"的心智模型
- **按需查卷三**：路由、数据、测试与实战
- **与 Vue 对照**：同题实战能直观看到两种框架的组织差异

## 小结

React 的核心不是记住多少 Hook，而是**把 UI 看成状态的函数：`UI = f(state)`**，并理解不可变性、渲染时机与副作用边界。

想马上开始，从[第一篇]({{ '/posts/react-getting-started/' | relative_url }})读起。

> 一句提醒：React 把自由交给开发者，生态选型也更多——先选最简方案，遇到真实问题再引入状态库或缓存库。
