---
title: 状态组织：上提、Context 与 Zustand
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, 状态管理]
---

这是「React 教程系列」卷二收官篇。React 没有官方状态管理库，状态怎么放、什么时候上全局，是工程里最常做的取舍。

## 状态放置的优先级

```text
1. 只在单个组件用        → 本地 useState
2. 兄弟组件共享          → 状态上提到最近公共父级
3. 跨多层、低频共享      → Context
4. 跨路由、频繁更新、需缓存/持久化 → 外部 Store（如 Zustand）
```

**能就近就别上提，能上提就别上全局**（对应[软件工程：设计原则]({{ '/posts/se-design-principles/' | relative_url }})的 KISS 与单一职责）。

## 状态上提

```jsx
function FilterableList() {
  const [keyword, setKeyword] = useState('')
  return (
    <>
      <SearchBox value={keyword} onChange={setKeyword} />
      <List keyword={keyword} />
    </>
  )
}
```

父级持有共享状态，两个子组件通过 props 与回调同步。大多数场景到这一步就够了，与[ Vue 组件通信]({{ '/posts/vue-components/' | relative_url }})一致。

## Context：跨层共享，但别滥用

```jsx
{% raw %}
const ThemeContext = createContext('light')

function App() {
  const [theme, setTheme] = useState('light')
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Page />
    </ThemeContext.Provider>
  )
}
{% endraw %}

function Button() {
  const { theme } = useContext(ThemeContext)
  return <button className={theme}>按钮</button>
}
```

适合：主题、语言、当前用户、稳定的配置项。

**注意性能**：Provider 的 `value` 变化会让所有 `useContext` 的消费者重渲染。高频变化的状态（如每次输入）不适合直接塞进一个大 Context；可拆分 Context 或用外部 Store（见[性能 Hooks]({{ '/posts/react-performance-hooks/' | relative_url }})）。

## Zustand：轻量外部 Store

```bash
npm install zustand
```

```js
// stores/usePostStore.js
import { create } from 'zustand'

export const usePostStore = create(set => ({
  posts: [],
  keyword: '',
  setKeyword: keyword => set({ keyword }),
  load: async () => {
    const posts = await fetch('/api/posts').then(r => r.json())
    set({ posts })
  }
}))
```

```jsx
function SearchBox() {
  const keyword = usePostStore(s => s.keyword)
  const setKeyword = usePostStore(s => s.setKeyword)
  return <input value={keyword} onChange={e => setKeyword(e.target.value)} />
}
```

特点：

- **选择器订阅**：只重渲染用到该切片的组件，避免 Context 的全量传播
- 无需 Provider 包裹；动作里可直接改状态
- 可选 persist 中间件做持久化（注意不落敏感信息，见[浏览器存储]({{ '/posts/javascript-storage/' | relative_url }})）

与[ Pinia]({{ '/posts/vue-pinia/' | relative_url }})对照：都是轻量单一数据源，Zustand 的选择器订阅更贴近 React 的渲染模型。

## 服务端数据 ≠ 客户端状态

| 数据 | 放哪 |
| --- | --- |
| 文章列表、用户信息（服务端拥有） | 数据缓存库（[卷三第 10 篇]({{ '/posts/react-data-fetching/' | relative_url }})）或局部 state |
| UI 状态（主题、弹窗开关、筛选条件） | 本地 state / Zustand |
| 会话态（token） | 安全存储 + 内存 |

**别把服务端数据全量复制进全局 Store**：缓存、失效、重新验证交给专用库更可靠（见[状态分层]({{ '/posts/wmp-state/' | relative_url }})）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [useMemo/useCallback/useRef]({{ '/posts/react-performance-hooks/' | relative_url }}) |
| 卷二 · 本篇 | 状态组织：上提、Context 与 Zustand |
| 卷三 · 下一篇 | [React Router 与单页应用]({{ '/posts/react-router/' | relative_url }}) |
| 相关 | [Vue Pinia]({{ '/posts/vue-pinia/' | relative_url }}) · [浏览器存储]({{ '/posts/javascript-storage/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

> 卷二「Hooks 与状态」四篇到此完成。卷三进入路由、数据与工程落地。

## 踩坑与最佳实践

**所有状态都塞 Context**。高频变化触发大面积重渲染，改用 Zustand 或上提。

**把服务端数据手抄进全局 Store**。缓存与失效交给数据获取库。

**三个组件共享就上全局 Store**。先试状态上提。

**Context value 每次渲染是新对象**。用 `useMemo` 稳定或拆分 Context。

**Zustand persist 存 token 明文**。敏感信息不落 localStorage。

## 小结

- 状态放置按"本地 → 上提 → Context → 外部 Store"逐级升级
- Context 适合低频、稳定的跨层共享，注意 value 变化的范围
- Zustand 用选择器订阅，轻量且贴近 React 渲染模型
- 服务端数据与 UI 状态分开管理，别把缓存全塞全局 Store

卷二讲完状态与渲染，卷三补齐路由、数据获取与工程化。

想深入的话，从这几个地方入手：

- [Vue Pinia 状态管理]({{ '/posts/vue-pinia/' | relative_url }})
- [数据获取与缓存]({{ '/posts/react-data-fetching/' | relative_url }})
