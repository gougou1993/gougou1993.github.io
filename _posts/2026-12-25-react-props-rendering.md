---
title: props、条件与列表渲染
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, 组件]
---

这是「React 教程系列」卷一第 2 篇。React 里条件、列表、子节点全靠 JavaScript 表达式完成，没有模板指令。props 是组件间传递数据的唯一向下通道。

## props：只读输入

```jsx
function UserCard({ name, role, children }) {
  return (
    <section>
      <h2>{name}</h2>
      <p>{role}</p>
      {children}
    </section>
  )
}

// 使用
<UserCard name="Ada" role="Engineer">
  <button>关注</button>
</UserCard>
```

| Vue | React |
| --- | --- |
| `defineProps` + `props.title` | 函数参数解构 `{ title }` |
| `<slot />` | `children` |
| 可变对象默认工厂 | JS 默认参数 `role = '访客'` |

**props 是只读的**：子组件不能修改它，要通知父级通过回调 prop（见[组件通信]({{ '/posts/vue-components/' | relative_url }})对照与[状态上提]({{ '/posts/react-state-architecture/' | relative_url }})）。

```jsx
// 父传回调
<LikeButton liked={liked} onToggle={next => setLiked(next)} />
```

## 条件渲染

```jsx
{score >= 90 ? <Badge>优秀</Badge> : null}
{isOpen && <Panel />}
{loading ? <Spinner /> : error ? <Error /> : <List />}
```

注意 `&&` 的陷阱：

```jsx
// ❌ count 为 0 时会渲染出 "0"
{count && <List />}

// ✅ 显式布尔
{count > 0 && <List />}
```

与[ Vue `v-if`]({{ '/posts/vue-templates/' | relative_url }})相比，React 没有指令，直接用 JS 的 `&&` / 三元 / `if` 提前返回。

## 列表渲染与 key

```jsx
<ul>
  {posts.map(post => (
    <li key={post.id}>{post.title}</li>
  ))}
</ul>
```

| Vue | React |
| --- | --- |
| `wx:for` / `v-for` | `array.map(...)` |
| `:key` / `wx:key` | `key` |

**`key` 必须是稳定唯一的业务 id**，不要用数组下标：列表插入、排序、删除时，下标 key 会让 React 复用错组件实例，导致内部状态错位（与[ Vue/Template key]({{ '/posts/vue-templates/' | relative_url }})同理）。

## 片段与条件包裹

```jsx
return (
  <>
    <dt>{term}</dt>
    <dd>{desc}</dd>
  </>
)
```

`<>...</>` 是 Fragment，避免为了单根而多加一层无意义的 `<div>`（见[语义化 HTML]({{ '/posts/html-semantics/' | relative_url }})：别为布局乱加 div）。

## 展开 props 与命名约定

```jsx
const inputProps = { type: 'email', placeholder: '邮箱', required: true }
<input {...inputProps} />
```

事件回调 prop 统一用 `onXxx`（`onClick`、`onChange`、`onSubmit`），内部处理函数常用 `handleXxx`——与[ DOM 事件]({{ '/posts/javascript-dom-events/' | relative_url }})命名一致，便于协作。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [React 入门：JSX]({{ '/posts/react-getting-started/' | relative_url }}) |
| 卷一 · 本篇 | props、条件与列表渲染 |
| 卷一 · 下一篇 | [事件与表单：受控组件]({{ '/posts/react-forms/' | relative_url }}) |
| 对照 | [Vue 模板语法]({{ '/posts/vue-templates/' | relative_url }}) · [组件通信]({{ '/posts/vue-components/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

## 踩坑与最佳实践

**`key` 用数组下标**。列表变动时状态错位，用稳定 id。

**`{count && <List />}` 冒出个 0**。改成 `{count > 0 && ...}`。

**子组件直接改 prop**。通过回调 prop 通知父级。

**用 `v-if` 等模板指令思路套 JSX**。JSX 里就是 JS 表达式。

**为单根包一层多余 `<div>`**。用 Fragment `<>...</>`。

## 小结

- props 是只读输入，通过参数解构，`children` 承担内容分发，回调 prop 向上通知
- 条件渲染用 `&&`、三元或提前 return，留意 `0` 被渲染的陷阱
- 列表用 `map` + 稳定 `key`，Fragment 避免多余包裹层

下一篇看事件与受控表单。

想深入的话，从这几个地方入手：

- [Vue 组件通信]({{ '/posts/vue-components/' | relative_url }})
- [事件与表单：受控组件]({{ '/posts/react-forms/' | relative_url }})
