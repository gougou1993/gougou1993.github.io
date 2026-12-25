---
title: 数据获取与缓存
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, 数据获取, 缓存]
---

这是「React 教程系列」卷三第 2 篇。从 `useEffect` 里裸写 `fetch`，到用专用库管理缓存与失效，是 React 工程成熟的关键一步。

## 裸 fetch 的三个坑

```jsx
useEffect(() => {
  fetch(`/api/posts?q=${keyword}`)
    .then(r => r.json())
    .then(setPosts)
}, [keyword])
```

问题：

| 问题 | 后果 |
| --- | --- |
| 无取消 | 快速输入时旧请求覆盖新结果（竞态） |
| 无错误与 loading 态 | 界面卡在空白或旧数据 |
| 无缓存 | 返回上一页重新请求，重复滚动位置丢失 |

[Fetch 与 CORS]({{ '/posts/javascript-fetch-cors/' | relative_url }})和[并发重试]({{ '/posts/javascript-concurrency-tool/' | relative_url }})里讲过取消与重试，这里补上正确写法。

## 带取消与状态的 hook

```jsx
function usePosts(keyword) {
  const [state, setState] = useState({ data: [], loading: true, error: null })

  useEffect(() => {
    const controller = new AbortController()
    setState(s => ({ ...s, loading: true, error: null }))
    fetch(`/api/posts?q=${encodeURIComponent(keyword)}`, { signal: controller.signal })
      .then(r => { if (!r.ok) throw new Error(`HTTP ${r.status}`); return r.json() })
      .then(data => setState({ data, loading: false, error: null }))
      .catch(e => {
        if (e.name !== 'AbortError') setState(s => ({ ...s, loading: false, error: e }))
      })
    return () => controller.abort()
  }, [keyword])

  return state
}
```

适合简单场景；一旦涉及多页面缓存、失效、分页、后台刷新，就该用专用库。

## TanStack Query 思路

```bash
npm install @tanstack/react-query
```

```jsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'

function PostList({ keyword }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ['posts', keyword],
    queryFn: () => fetch(`/api/posts?q=${keyword}`).then(r => r.json()),
    staleTime: 60_000,
  })
  // ...
}

function useCreatePost() {
  const qc = useQueryClient()
  return useMutation({
    mutationFn: body => fetch('/api/posts', { method: 'POST', body: JSON.stringify(body) }).then(r => r.json()),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['posts'] }),
  })
}
```

核心概念：

| 概念 | 作用 |
| --- | --- |
| `queryKey` | 缓存键，参数变化自动重新取 |
| `staleTime` | 数据多久算"过期" |
| `invalidateQueries` | 写操作后让相关缓存失效并刷新 |
| 窗口聚焦重取 | 用户切回页面自动同步最新数据 |
| 去重与重试 | 同 key 请求合并，瞬时失败退避重试 |

**服务端数据交给缓存库，客户端 UI 状态留给 state/Zustand**（见[状态组织]({{ '/posts/react-state-architecture/' | relative_url }})）。

## 错误与加载态的体验

```jsx
if (isLoading) return <Skeleton />
if (error) return <ErrorBox message={error.message} onRetry={refetch} />
return <List items={data} />
```

- 加载态用骨架屏或明确提示，别空白
- 错误给**可操作提示 + 重试按钮**，别只 console.error
- 列表分页与无限滚动用 `useInfiniteQuery`，避免手写游标状态

## 缓存失效与乐观更新

```text
写操作成功 → invalidateQueries(相关 key) → 自动重取
或：乐观更新（先改 UI，失败回滚）——适合点赞等低风险操作
```

与[错误恢复]({{ '/posts/tool-errors/' | relative_url }})和[幂等]({{ '/posts/tool-safety/' | relative_url }})一致：写操作要可重试、可回滚。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [React Router]({{ '/posts/react-router/' | relative_url }}) |
| 卷三 · 本篇 | 数据获取与缓存 |
| 卷三 · 下一篇 | [TypeScript、测试与工程化]({{ '/posts/react-testing/' | relative_url }}) |
| 相关 | [Fetch 与 CORS]({{ '/posts/javascript-fetch-cors/' | relative_url }}) · [并发与重试]({{ '/posts/javascript-concurrency-tool/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

## 踩坑与最佳实践

**Effect 里裸 fetch 不取消**。旧请求覆盖新结果，加 `AbortController`。

**把服务端数据手抄进全局 Store**。缓存与失效交给 TanStack Query。

**`queryKey` 漏参数**。不同筛选条件共用同一缓存，把参数放进 key。

**写操作后不 invalidate**。界面显示旧数据。

**错误只打日志**。给提示与重试入口。

## 小结

- 裸 fetch 需处理取消、错误、loading 与缓存
- `AbortController` 解决竞态，适合简单场景
- TanStack Query 用 `queryKey` + `staleTime` + `invalidateQueries` 系统性管理服务端数据
- 服务端数据归缓存库，UI 状态归 state/Zustand，职责分离

下一篇讲 TypeScript、测试与工程化门禁。

想深入的话，从这几个地方入手：

- [Fetch、CORS 与网络请求]({{ '/posts/javascript-fetch-cors/' | relative_url }})
- [TypeScript、测试与工程化]({{ '/posts/react-testing/' | relative_url }})
