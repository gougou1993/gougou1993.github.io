---
title: React 入门：创建项目与 JSX
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, 基础]
---

这是「React 教程系列」卷一第 1 篇。从零创建 React 项目，认识 JSX 与函数组件，跑起第一个响应式界面。

## 创建项目

```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

Vite 的开发服务器与 HMR 见[构建工具：Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }})；这里沿用同一底座，不重复配置细节。

## 项目结构

```text
src/
├── main.jsx      # 挂载 React 应用
├── App.jsx       # 根组件
└── App.css       # 样式
```

`main.jsx`：

```jsx
import React from 'react'
import { createRoot } from 'react-dom/client'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(<App />)
```

`index.html` 提供 `<div id="root"></div>`，React 接管其内部渲染（与[ Vue 挂载]({{ '/posts/vue-getting-started/' | relative_url }})对照，也呼应[ DOM 树]({{ '/posts/javascript-dom-events/' | relative_url }})）。

## 第一个组件与 JSX

```jsx
import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)
  return (
    <button onClick={() => setCount(count + 1)}>
      点击了 {count} 次
    </button>
  )
}
```

JSX 规则：

| 规则 | 例子 |
| --- | --- |
| 插值用单花括号 | `{count}`、`{count + 1}` |
| 属性用 JS 表达式 | `className="btn"`、`style={对象字面量}` |
| 类名是 `className` 不是 `class` | `class` 是 JS 保留字 |
| 标签必须闭合 | `<img />`、`<br />` |
| 顶层单根（或用 Fragment） | `<>...</>` |

与[ HTML 属性]({{ '/posts/html-basics/' | relative_url }})和[ Vue 模板]({{ '/posts/vue-templates/' | relative_url }})对照：JSX 是"在 JS 里写标签"，因此天然能用变量、表达式与函数组合。

## 声明式与 `UI = f(state)`

```jsx
// 命令式（原生 DOM）
document.querySelector('#count').textContent = ++count

// React：声明式，状态变 → 组件函数重新执行 → 生成新 UI
const [count, setCount] = useState(0)
<button onClick={() => setCount(c => c + 1)}>{count}</button>
```

**每次 `setCount`，React 重新调用组件函数，用新的 `count` 渲染，再高效地更新 DOM**。这就是"不可变状态 + 重渲染"的核心，和 Vue 的响应式代理是两条不同路线。

## 组件的大小写约定

```jsx
<Counter />   // 大写开头 = 自定义组件
<button />    // 小写开头 = 原生 HTML 元素
```

JSX 用大小写区分组件与原生标签，写错大小写会报"未定义组件"或渲染成字面标签。

## 检查清单

```markdown
- [ ] npm run dev 启动成功
- [ ] 点击按钮数字递增
- [ ] 理解 JSX 插值用单花括号、className 而非 class
- [ ] 能说清 setCount 后发生了什么（组件函数重跑）
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 本篇 | React 入门：创建项目与 JSX |
| 卷一 · 后续 | [props 与列表渲染]({{ '/posts/react-props-rendering/' | relative_url }}) · [受控表单]({{ '/posts/react-forms/' | relative_url }}) |
| 对照 | [Vue 3 入门]({{ '/posts/vue-getting-started/' | relative_url }}) |
| 前置 | [Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

## 踩坑与最佳实践

**`class` 写成 HTML 属性**。JSX 用 `className`。

**JSX 插值写双花括号**。React 用单花括号插值，只有对象字面量作为属性值时才出现双层花括号。

**组件函数名小写**。小写会被当原生标签。

**直接改状态变量**（`count++`）而不调 setter。不会触发重渲染。

**以为 JSX 是模板字符串**。它是 JS 表达式，可参与赋值与函数返回。

## 小结

- `npm create vite@latest -- --template react` 快速起步
- JSX 在 JS 里写结构：单花括号插值、className、标签闭合、大写组件名
- 状态通过 `useState` 管理，setter 触发**组件函数重新执行**生成新 UI
- `UI = f(state)` 是理解 React 的起点

下一篇看 props、条件与列表渲染。

想深入的话，从这几个地方入手：

- [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }})
- [Vue 3 入门]({{ '/posts/vue-getting-started/' | relative_url }})
