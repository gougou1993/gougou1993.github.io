---
title: 事件与表单：受控组件
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, 表单]
---

这是「React 教程系列」卷一第 3 篇。React 没有 `v-model`：表单值由 state 持有，通过 `value` + `onChange` 同步，这就是**受控组件**。

## 事件处理

```jsx
function Button() {
  const handleClick = e => {
    e.preventDefault()   // 阻止默认行为
    console.log(e.target)
  }
  return <button onClick={handleClick}>提交</button>
}
```

| Vue | React |
| --- | --- |
| `@click` | `onClick` |
| `@submit.prevent` | `onSubmit={e => { e.preventDefault(); ... }}` |
| 事件修饰符 | 在 JS 里显式调用 `preventDefault` / `stopPropagation` |

React 事件是**合成事件（SyntheticEvent）**，统一封装了浏览器差异（见[ DOM 事件机制]({{ '/posts/javascript-dom-events/' | relative_url }})）。

## 受控组件

```jsx
import { useState } from 'react'

function SearchForm() {
  const [keyword, setKeyword] = useState('')

  return (
    <form onSubmit={e => {
      e.preventDefault()
      console.log('搜索：', keyword)
    }}>
      <input
        value={keyword}
        onChange={e => setKeyword(e.target.value)}
        placeholder="搜索文章"
      />
      <button type="submit" disabled={!keyword.trim()}>搜索</button>
    </form>
  )
}
```

**单一数据源**：`keyword` 状态是唯一真相，输入框只是它的映射。和[ Vue `v-model`]({{ '/posts/vue-components/' | relative_url }})效果相同，但显式写出数据流，更容易加校验与联动。

### 其他控件

```jsx
<textarea value={bio} onChange={e => setBio(e.target.value)} />
<select value={category} onChange={e => setCategory(e.target.value)}>
  <option value="tech">技术</option>
</select>
<input type="checkbox" checked={agreed} onChange={e => setAgreed(e.target.checked)} />
```

注意复选框用 `checked` 而非 `value`。

## 非受控组件与 ref

```jsx
import { useRef } from 'react'

function Upload() {
  const fileRef = useRef(null)
  return (
    <>
      <input type="file" ref={fileRef} />
      <button onClick={() => console.log(fileRef.current.files[0])}>读取</button>
    </>
  )
}
```

| | 受控 | 非受控 |
| --- | --- | --- |
| 数据源 | React state | DOM 自身 |
| 适合 | 需要校验/联动/条件禁用 | 文件上传、简单一次性输入 |
| 复杂度 | 略高 | 低 |

**大多数表单用受控组件**，只有真正需要直接读 DOM 时才用 ref（见[ useRef]({{ '/posts/react-performance-hooks/' | relative_url }})）。

## 表单校验与提交锁

```jsx
const [submitting, setSubmitting] = useState(false)

async function handleSubmit(e) {
  e.preventDefault()
  if (submitting || !title.trim()) return
  setSubmitting(true)
  try {
    await save({ title })
  } finally {
    setSubmitting(false)
  }
}
```

与[表单验证]({{ '/posts/html-validation/' | relative_url }})和[小程序表单]({{ '/posts/wmp-forms/' | relative_url }})一致：**前端校验改善体验，服务端独立校验才是安全边界；提交加锁防重复**。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [props 与列表渲染]({{ '/posts/react-props-rendering/' | relative_url }}) |
| 卷一 · 本篇 | 事件与表单：受控组件 |
| 卷一 · 下一篇 | [组件结构与组合模式]({{ '/posts/react-composition/' | relative_url }}) |
| 相关 | [HTML 表单]({{ '/posts/html-forms/' | relative_url }}) · [Vue v-model]({{ '/posts/vue-components/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

## 踩坑与最佳实践

**只写 `value` 不写 `onChange`**。输入框变只读，React 会警告。

**checkbox 用 `value`**。用 `checked` + `onChange`。

**`e.preventDefault()` 忘了写**。表单提交刷新页面。

**把表单草稿放全局状态**。局部 state 足够，提交后再同步。

**不防重复提交**。用 `submitting` 锁住。

## 小结

- React 事件用 `onClick` / `onSubmit` 等合成事件，`preventDefault` 显式调用
- 受控组件 = `value` + `onChange` + state 单一数据源
- 文件上传等场景可用 `useRef` 做非受控读取
- 校验与提交锁是表单必备，服务端独立校验兜底

下一篇讲组件拆分与组合模式。

想深入的话，从这几个地方入手：

- [HTML 表单与验证]({{ '/posts/html-validation/' | relative_url }})
- [组件结构与组合模式]({{ '/posts/react-composition/' | relative_url }})
