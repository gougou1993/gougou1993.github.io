---
title: 实战：用 React + Vite 做一个内容管理界面
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, 实战]
---

这是「React 教程系列」卷三收官篇，也是整个系列的收官。与[ Vue 实战]({{ '/posts/vue-journey/' | relative_url }})做**同题对照**：文章列表、搜索、分类筛选、新增与持久化，直观看到两种框架的组织差异。

## 功能与结构

```text
src/
├── main.jsx
├── App.jsx
├── stores/usePostStore.js    # Zustand：文章列表与筛选条件
├── components/
│   ├── PostList.jsx
│   └── SearchBar.jsx
└── pages/
    ├── PostListPage.jsx
    └── PostDetailPage.jsx
```

## Step 1：Zustand Store 作为单一数据源

```js
// stores/usePostStore.js
import { create } from 'zustand'

export const usePostStore = create(set => ({
  posts: [],
  keyword: '',
  category: '全部',
  setKeyword: keyword => set({ keyword }),
  setCategory: category => set({ category }),
  load: list => set({ posts: list }),
  add: post => set(s => ({ posts: [{ id: crypto.randomUUID(), ...post }, ...s.posts] }))
}))
```

对照[ Vue + Pinia 实战]({{ '/posts/vue-journey/' | relative_url }})：Pinia 用 `computed` 派生，React 这里在组件里按 state 直接派生（或 `useMemo`），**派生逻辑不进 Store**（见[状态与不可变性]({{ '/posts/react-state/' | relative_url }})）。

## Step 2：筛选在渲染时派生

```jsx
function PostListPage() {
  const posts = usePostStore(s => s.posts)
  const keyword = usePostStore(s => s.keyword)
  const category = usePostStore(s => s.category)
  const add = usePostStore(s => s.add)

  const categories = ['全部', ...new Set(posts.map(p => p.category))]
  const filtered = posts.filter(p =>
    p.title.toLowerCase().includes(keyword.toLowerCase()) &&
    (category === '全部' || p.category === category)
  )

  return (
    <>
      <SearchBar />
      <select value={category} onChange={e => usePostStore.getState().setCategory(e.target.value)}>
        {categories.map(c => <option key={c} value={c}>{c}</option>)}
      </select>
      <button onClick={() => add({ title: '新文章', category: '技术教程' })}>新增</button>
      <ul>
        {filtered.map(p => <li key={p.id}>{p.title} · {p.category}</li>)}
      </ul>
      {!filtered.length && <p>没有匹配的文章</p>}
    </>
  )
}
```

对照 Vue 实战：`v-for`/`wx:for` 换成 `map` + `key`，`computed` 换成渲染时直接算，两类数据流都清晰。

## Step 3：受控搜索框与路由

```jsx
function SearchBar() {
  const keyword = usePostStore(s => s.keyword)
  const setKeyword = usePostStore(s => s.setKeyword)
  return <input value={keyword} onChange={e => setKeyword(e.target.value)} placeholder="搜索标题" />
}
```

详情路由用 `react-router-dom`：

```jsx
<Route path="/posts/:slug" element={<PostDetailPage />} />
```

```jsx
const { slug } = useParams()
const post = usePostStore(s => s.posts.find(p => p.id === slug))
```

## Step 4：组件测试

```jsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { usePostStore } from '../stores/usePostStore'
import PostListPage from './PostListPage'

it('按标题筛选', async () => {
  usePostStore.setState({ posts: [{ id: '1', title: 'Vue 入门', category: '前端' }], keyword: '', category: '全部' })
  render(<PostListPage />)
  await userEvent.type(screen.getByPlaceholderText('搜索标题'), 'React')
  expect(screen.queryByText('Vue 入门')).toBeNull()
})
```

独立重置 Store 状态，保证用例隔离（[测试与工程化]({{ '/posts/react-testing/' | relative_url }})）。

## Step 5：工程收尾

```bash
npm run lint && npm run typecheck && npm test && npm run build
```

接进 CI，History 路由部署配 SPA fallback（[React Router]({{ '/posts/react-router/' | relative_url }})）。

## React 与 Vue 同题对照

| 维度 | Vue 实战 | React 实战 |
| --- | --- | --- |
| 状态 | Pinia Store + `storeToRefs` | Zustand 选择器订阅 |
| 派生 | `computed` 自动缓存 | 渲染时计算 / `useMemo` |
| 模板 | `v-model` / `v-for` | `value`+`onChange` / `map` |
| 更新 | 改响应式对象 | 不可变 `set` 新状态 |
| 测试 | `@vue/test-utils` | Testing Library |

**没有绝对优劣**：Vue 的响应式更省心，React 的数据流更显式、生态选择更自由。理解两者，按项目与团队选型即可。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [TypeScript、测试与工程化]({{ '/posts/react-testing/' | relative_url }}) |
| 卷三 · 本篇 | 实战：用 React + Vite 做一个内容管理界面 |
| 对照实战 | [Vue 3 + Vite 同题实战]({{ '/posts/vue-journey/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

> 本篇是「React 教程系列」最后一期。三卷 12 篇从 JSX、组件、Hooks 到路由、数据、测试与实战，完整闭环。

## 小结

这个实战把全系列串成闭环：

1. **不可变状态**：Zustand `set` 提交新值，触发选择器重渲染
2. **渲染派生**：筛选结果在渲染时算，不存冗余状态
3. **受控表单与路由**：`value` + `onChange`、`<Link>` + `useParams`
4. **行为测试**：Testing Library + 独立 Store 状态
5. **工程门禁**：lint → typecheck → test → build

至此，[HTML]({{ '/html/' | relative_url }})、[CSS]({{ '/css/' | relative_url }})、[JavaScript]({{ '/js/' | relative_url }})、[Vue.js]({{ '/vue/' | relative_url }})、[React]({{ '/react/' | relative_url }})、[微信小程序]({{ '/wechat-miniprogram/' | relative_url }}) 与 [软件工程]({{ '/se/' | relative_url }}) 系列一起，构成从原生基础到多框架、多平台与工程交付的完整前端体系。

想深入的话，从这几个地方入手：

- [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }})
- [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }})
- [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }})
