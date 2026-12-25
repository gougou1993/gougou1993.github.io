---
title: React Router 与单页应用
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, 路由]
---

这是「React 教程系列」卷三第 1 篇。React 本身不含路由，社区标准是 React Router。这篇讲路由配置、布局嵌套、参数与懒加载。

## 基本配置

```bash
npm install react-router-dom
```

```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom'

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">首页</Link>
        <Link to="/posts">文章</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/posts" element={<PostList />} />
        <Route path="/posts/:slug" element={<PostDetail />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  )
}
```

| Vue Router | React Router |
| --- | --- |
| `createRouter` + `routes` 数组 | `<Routes>` + `<Route>` 组件 |
| `<RouterLink>` | `<Link>` |
| `<RouterView>` | `<Outlet />`（嵌套布局） |
| `useRoute()` | `useParams()` / `useLocation()` |
| `useRouter()` | `useNavigate()` |

对照[ Vue Router]({{ '/posts/vue-router/' | relative_url }})迁移会很快。

## 参数与导航

```jsx
import { useParams, useNavigate } from 'react-router-dom'

function PostDetail() {
  const { slug } = useParams()
  const navigate = useNavigate()
  // 用 slug 取数据；用 navigate('/posts') 编程式跳转
}
```

路由参数变化时组件可能复用，必要时用 `useEffect` 监听 `slug`（见[ useEffect]({{ '/posts/react-effects/' | relative_url }})）。

## 嵌套布局与 Outlet

```jsx
<Route element={<AdminLayout />}>
  <Route path="admin" element={<AdminHome />} />
  <Route path="admin/posts" element={<AdminPosts />} />
</Route>
```

```jsx
function AdminLayout() {
  return (
    <div>
      <AdminSidebar />
      <Outlet />   {/* 子路由在这里渲染 */}
    </div>
  )
}
```

与[ Vue 嵌套路由]({{ '/posts/vue-router/' | relative_url }})一致：布局复用、子视图替换。

## 懒加载路由

```jsx
import { lazy, Suspense } from 'react'
const PostDetail = lazy(() => import('./PostDetail'))

<Route path="/posts/:slug" element={
  <Suspense fallback={<p>加载中…</p>}><PostDetail /></Suspense>
} />
```

首屏不加载非必要页面代码，配合 Vite 自动分包（见[资源加载]({{ '/posts/html-resource-loading/' | relative_url }})）。

## loader / action 思路

新版 React Router（v6.4+ / v7）支持数据路由：

```jsx
const router = createBrowserRouter([
  { path: '/posts/:slug', element: <PostDetail />, loader: async ({ params }) =>
      fetch(`/api/posts/${params.slug}`).then(r => r.json()) }
])
```

`loader` 在渲染前取数据，组件用 `useLoaderData()` 读取，减少"先渲染空态再请求"的闪烁。小项目用组件内请求 + 数据缓存库即可，不必强上数据路由。

## 部署注意

`BrowserRouter` 用 History API，静态托管需配置 fallback 到 `index.html`，否则刷新子路由 404（见[ GitHub Pages 教程]({{ '/posts/github-pages-tutorial/' | relative_url }})与[ Vue Router 部署注意]({{ '/posts/vue-router/' | relative_url }})）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [状态组织]({{ '/posts/react-state-architecture/' | relative_url }}) |
| 卷三 · 本篇 | React Router 与单页应用 |
| 卷三 · 下一篇 | [数据获取与缓存]({{ '/posts/react-data-fetching/' | relative_url }}) |
| 对照 | [Vue Router]({{ '/posts/vue-router/' | relative_url }}) · [GitHub Pages]({{ '/posts/github-pages-tutorial/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

## 踩坑与最佳实践

**History 模式部署不配 fallback**。刷新子路由 404，配重写或改 `HashRouter`。

**用 `<a href>` 做站内跳转**。整页刷新，用 `<Link>`。

**路由参数变化却不重新取数据**。监听 `slug` 变化（见 `useEffect`）。

**所有路由组件首屏全加载**。用 `lazy` + `Suspense`。

**权限只靠前端路由守卫**。后端必须独立校验（见[风险与合规]({{ '/posts/ai-pm-risk/' | relative_url }})）。

## 小结

- React Router 用 `<Routes>` / `<Route>` 声明路由，`<Link>` 导航，`useParams` / `useNavigate` 读参与跳转
- `<Outlet />` 实现嵌套布局，`lazy` + `Suspense` 懒加载路由
- loader/action 可在渲染前取数据，小项目按需选用
- History 模式部署需 SPA fallback，权限边界在后端

下一篇讲数据获取与缓存。

想深入的话，从这几个地方入手：

- [Vue Router 与单页应用]({{ '/posts/vue-router/' | relative_url }})
- [数据获取与缓存]({{ '/posts/react-data-fetching/' | relative_url }})
