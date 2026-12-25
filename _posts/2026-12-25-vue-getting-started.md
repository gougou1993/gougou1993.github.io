---
title: Vue 3 入门：创建项目与第一个组件
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, 基础]
---

这是「Vue.js 教程系列」卷一第 1 篇。从零创建 Vue 3 项目，认识单文件组件（SFC），跑起第一个响应式页面。

## 创建项目

```bash
npm create vue@latest
```

交互式选择 TypeScript、Vue Router、Pinia、Vitest 等（本系列先不全选，后面按需引入）。初始化后：

```bash
cd <your-project>
npm install
npm run dev
```

[Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }})里讲过 Vite 的开发服务器与 HMR，Vue 官方脚手架正是基于 Vite，改代码即时可见。

## 项目结构

```text
src/
├── main.js          # 创建应用并挂载
├── App.vue          # 根组件
└── components/
    └── Counter.vue  # 自定义组件
```

`main.js`：

```js
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
```

`index.html` 里提供一个 `<div id="app"></div>`，Vue 接管这个挂载点内部的渲染（呼应[ DOM 与事件]({{ '/posts/javascript-dom-events/' | relative_url }})：框架替你管理 DOM 更新）。

## 单文件组件（SFC）

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
function increment() {
  count.value++
}
</script>

<template>
  <button @click="increment">点击了 {{ count }} 次</button>
</template>

<style scoped>
button { padding: 8px 16px; border-radius: 6px; }
</style>
```

三部分职责清晰：

| 块 | 作用 |
| --- | --- |
| `<script setup>` | 组合式 API 逻辑，顶层变量与函数自动暴露给模板 |
| `<template>` | 声明式视图，描述"UI 长什么样" |
| `<style scoped>` | 组件局部样式，只作用于本组件（原理见[ CSS Modules]({{ '/posts/css-architecture/' | relative_url }})） |

**`<script setup>` 是 Vue 3 推荐写法**，比 `setup()` 函数少一层样板；本系列全程使用。

## 声明式 vs 命令式

原生 JS 改计数：

```js
// 命令式：手动找元素、改文本
document.querySelector('#count').textContent = ++count
```

Vue：

```vue
<!-- 声明式：只描述状态与视图的关系 -->
<button @click="count++">{{ count }}</button>
```

**你改状态，Vue 负责更新 DOM**。这就是响应式框架的核心价值，也是后面几篇要展开的机制。

## 第一个组件拆分

把计数器抽成可复用组件：

```vue
<!-- Counter.vue -->
<script setup>
import { ref } from 'vue'
const count = ref(0)
</script>

<template>
  <button @click="count++">计数：{{ count }}</button>
</template>
```

```vue
<!-- App.vue -->
<script setup>
import Counter from './components/Counter.vue'
</script>

<template>
  <h1>我的第一个 Vue 应用</h1>
  <Counter />
  <Counter />
</template>
```

两个 `<Counter />` 各自维护独立状态——**组件实例彼此隔离**，这是组件化的基础。

## 检查清单

```markdown
- [ ] npm run dev 启动成功，页面可见
- [ ] 点击按钮数字随之变化
- [ ] 理解 script / template / style 三块职责
- [ ] 能抽出一个组件并在 App.vue 中复用两次
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 本篇 | Vue 3 入门：创建项目与第一个组件 |
| 卷一 · 后续 | [模板语法与指令]({{ '/posts/vue-templates/' | relative_url }}) · [响应式基础]({{ '/posts/vue-reactivity/' | relative_url }}) |
| 前置 | [Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }}) · [DOM 事件]({{ '/posts/javascript-dom-events/' | relative_url }}) |
| 总览 | [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }}) |
| 导航页 | [Vue.js 系列]({{ '/vue/' | relative_url }}) |

## 踩坑与最佳实践

**用 Vue 2 的 Options API 教程套 Vue 3**。本系列以 `<script setup>` 组合式 API 为主。

**在 `<script setup>` 里用 `this`**。组合式 API 没有 `this`，直接用变量。

**`<style>` 不加 `scoped` 导致样式串组件**。默认加 `scoped`，全局样式单独放。

**手动操作 DOM 改状态**。让响应式数据驱动视图，别绕开 Vue。

## 小结

- `npm create vue@latest` 创建基于 Vite 的 Vue 3 项目
- SFC 把逻辑（`<script setup>`）、视图（`<template>`）、样式（`<style scoped>`）收在一个文件里
- Vue 是声明式的：改状态，DOM 由框架更新
- 组件实例状态独立，可复用

下一篇系统看模板语法与常用指令。

想深入的话，从这几个地方入手：

- [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }})
- [Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }})
