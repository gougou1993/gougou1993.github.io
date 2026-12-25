---
title: Vue.js 学习路线总览
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, 学习路线]
---

这是「Vue.js 教程系列」的总入口。博客之前完成了 [HTML]({{ '/html/' | relative_url }})、[CSS]({{ '/css/' | relative_url }})、[JavaScript]({{ '/js/' | relative_url }}) 三件套，以及 [TypeScript]({{ '/posts/typescript-basics/' | relative_url }}) 与 [Vite]({{ '/posts/vite-bundler/' | relative_url }})。这套系列补上前端框架这一层，以 **Vue 3 组合式 API** 为主线。

## 为什么学 Vue

Vue 以"渐进式"著称：核心是响应式与组件系统，路由、状态管理、构建工具按需引入。对已经掌握原生三件套的读者，Vue 的学习曲线相对平缓，且**响应式心智模型**对理解其他框架也有帮助。

```text
HTML（结构） + CSS（表现） + JavaScript（行为）
        ↓
Vue 3：响应式数据 → 组件化 → 状态与路由 → 工程化交付
```

## 与已有系列的关系

| 已有文章 | 本系列怎么用 |
| --- | --- |
| [JavaScript 基础与 DOM]({{ '/posts/javascript-dom-events/' | relative_url }}) | Vue 接管 DOM 更新，理解它更能明白框架解决什么 |
| [TypeScript 入门]({{ '/posts/typescript-basics/' | relative_url }}) | 第 10 篇类型化组件 |
| [构建工具：Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }}) | Vue 项目默认构建底座，只引用不重复 |
| [JavaScript 测试入门]({{ '/posts/javascript-testing/' | relative_url }}) | 第 11 篇组件测试的底座 |

## 学习路线

```text
卷一 · 基础与响应式：项目与组件 → 模板语法 → ref/reactive/computed → watch/生命周期
        ↓
卷二 · 组件与状态：props/emits/v-model → 插槽与 Composables → Pinia → 依赖注入
        ↓
卷三 · 路由工程与实战：Vue Router → TypeScript → 测试工程化 → 完整实战
```

## 篇目导航

侧栏 [Vue.js 系列]({{ '/vue/' | relative_url }}) 有完整目录。

### 卷一 · 基础与响应式

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [Vue 3 入门：创建项目与第一个组件]({{ '/posts/vue-getting-started/' | relative_url }}) | 已发布 |
| 2 | [模板语法与指令]({{ '/posts/vue-templates/' | relative_url }}) | 已发布 |
| 3 | [响应式基础：ref、reactive 与 computed]({{ '/posts/vue-reactivity/' | relative_url }}) | 已发布 |
| 4 | [侦听与生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }}) | 已发布 |

### 卷二 · 组件与状态

5. [组件通信：props、emits 与 v-model]({{ '/posts/vue-components/' | relative_url }})
6. [插槽与组合式函数]({{ '/posts/vue-composables/' | relative_url }})
7. [Pinia 状态管理]({{ '/posts/vue-pinia/' | relative_url }})
8. [依赖注入与组件复用模式]({{ '/posts/vue-patterns/' | relative_url }})

### 卷三 · 路由、工程与实战

9. [Vue Router 与单页应用]({{ '/posts/vue-router/' | relative_url }})
10. [TypeScript 与 Vue]({{ '/posts/vue-typescript/' | relative_url }})
11. [测试与工程化]({{ '/posts/vue-testing/' | relative_url }})
12. [实战：用 Vue 3 + Vite 做一个内容管理界面]({{ '/posts/vue-journey/' | relative_url }})

## 怎么读

- **按顺序读卷一、卷二**：建立响应式与组件心智模型
- **按需查卷三**：路由、TS、测试与实战
- **每篇示例都能直接跑**：复制 SFC 代码到 Vite 项目即可

## 小结

Vue 的核心不是记指令，而是理解**数据变化如何驱动视图更新、组件如何划分边界、状态该放在哪一层**。

想马上动手，从[第一篇]({{ '/posts/vue-getting-started/' | relative_url }})开始。

> 一句提醒：组合式 API 让逻辑复用更自由，也更考验职责划分——别把所有状态都堆进一个巨型 `setup()`。
