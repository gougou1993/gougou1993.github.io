---
title: Vue Router 与单页应用
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, 路由]
---

这是「Vue.js 教程系列」卷三第 1 篇。多页面应用需要路由：URL 与视图的映射、导航、参数传递与权限守卫。

## 基本配置

```bash
npm install vue-router@4
```

```js
// router/index.js
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  { path: '/', component: () => import('../views/Home.vue') },
  { path: '/posts/:slug', component: () => import('../views/Post.vue'), name: 'post' },
  { path: '/:pathMatch(.*)*', component: () => import('../views/NotFound.vue') },
]

export default createRouter({
  history: createWebHistory(),
  routes,
})
```

```js
// main.js
import { createApp } from 'vue'
import router from './router'
import App from './App.vue'

createApp(App).use(router).mount('#app')
```

`createWebHistory()` 用 HTML5 History API，URL 干净（`/posts/vue-router`）；静态托管需配置 fallback 到 `index.html`（见[ GitHub Pages 教程]({{ '/posts/github-pages-tutorial/' | relative_url }})里 SPA 路由的同类注意事项）。内网或简单场景可用 `createWebHashHistory()`（`#/posts/...`），无需服务端配合。

## 出口与导航

```vue
<!-- App.vue -->
<nav>
  <RouterLink to="/">首页</RouterLink>
  <RouterLink :to="{ name: 'post', params: { slug: 'vue-router' } }">文章</RouterLink>
</nav>
<RouterView />
```

| 组件 / API | 作用 |
| --- | --- |
| `<RouterLink>` | 生成链接，避免整页刷新 |
| `<RouterView>` | 渲染当前路由匹配的组件 |
| `useRoute()` | 读当前路由（params、query、meta） |
| `useRouter()` | 编程式导航（`router.push`） |

```js
import { useRoute, useRouter } from 'vue-router'
const route = useRoute()
const router = useRouter()

function go() {
  router.push({ name: 'post', params: { slug: route.params.slug } })
}
```

## 嵌套路由

```js
{
  path: '/admin',
  component: () => import('../views/AdminLayout.vue'),
  children: [
    { path: '', component: () => import('../views/AdminHome.vue') },
    { path: 'posts', component: () => import('../views/AdminPosts.vue') },
  ]
}
```

父组件的 `<RouterView />` 渲染子路由，适合后台布局复用。

## 导航守卫与权限

```js
router.beforeEach((to, from) => {
  const token = localStorage.getItem('token')
  if (to.meta.requiresAuth && !token) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
})
```

- `beforeEach` 全局前置守卫，用于登录、审计、标题设置
- `to.meta` 携带路由元信息（权限、标题）
- **守卫只控 UI 入口，不是安全边界**：后端必须独立校验权限（见[风险、安全与合规门槛]({{ '/posts/ai-pm-risk/' | relative_url }})）

## 懒加载与滚动行为

```js
scrollBehavior(to, from, savedPosition) {
  if (savedPosition) return savedPosition
  if (to.hash) return { el: to.hash }
  return { top: 0 }
}
```

路由组件用 `() => import(...)` 自动代码分割，配合[异步组件]({{ '/posts/vue-patterns/' | relative_url }})与 Vite 构建产物分析（见[构建优化]({{ '/posts/se-cicd-pipeline/' | relative_url }})）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [依赖注入与组件复用]({{ '/posts/vue-patterns/' | relative_url }}) |
| 卷三 · 本篇 | Vue Router 与单页应用 |
| 卷三 · 下一篇 | [TypeScript 与 Vue]({{ '/posts/vue-typescript/' | relative_url }}) |
| 相关 | [GitHub Pages]({{ '/posts/github-pages-tutorial/' | relative_url }}) · [组件复用模式]({{ '/posts/vue-patterns/' | relative_url }}) |
| 总览 | [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }}) |
| 导航页 | [Vue.js 系列]({{ '/vue/' | relative_url }}) |

## 踩坑与最佳实践

**History 模式部署到静态托管却不配 fallback**。刷新子路由 404，配 fallback 或改用 hash 模式。

**把守卫当权限校验**。前端只控展示，后端必须独立授权。

**所有路由组件首屏全加载**。用动态 import 懒加载。

**路由参数变化但组件不重新创建**。用 `watch(() => route.params.slug, ...)` 响应变化（见[侦听]({{ '/posts/vue-watch-lifecycle/' | relative_url }})）。

**用 `<a href>` 做站内跳转**。用 `<RouterLink>` 避免整页刷新。

## 小结

- Vue Router 用 `createRouter` + `createWebHistory` 建立 URL 与组件的映射
- `<RouterLink>` / `<RouterView>` 配合 `useRoute` / `useRouter` 完成声明式与编程式导航
- 嵌套路由复用布局，导航守卫控 UI 入口（不是安全边界）
- 路由组件懒加载 + `scrollBehavior` 改善首屏与体验

下一篇讲 TypeScript 与 Vue 的配合。

想深入的话，从这几个地方入手：

- [TypeScript 与 Vue]({{ '/posts/vue-typescript/' | relative_url }})
- [GitHub Pages 入门与实战]({{ '/posts/github-pages-tutorial/' | relative_url }})
