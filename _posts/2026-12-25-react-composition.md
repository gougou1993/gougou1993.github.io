---
title: 组件结构与组合模式
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, 组件]
---

这是「React 教程系列」卷一收官篇。JSX 让组合变得极其自然，但"怎么拆组件、状态放哪层、何时用 children 而不是配置 prop"仍需要判断。

## 拆组件的尺度

| 信号 | 动作 |
| --- | --- |
| 一段 JSX 反复出现 | 抽成展示组件 |
| 组件超过一两屏、职责混杂 | 按职责拆分 |
| 状态只影响子树 | 状态下放到最近公共父级 |
| 只为复用几行布局 | 别急着抽，先保持可读 |

和[设计原则]({{ '/posts/se-design-principles/' | relative_url }})一致：**一个组件能用一句话说清职责，且不含"并且"**。

## 容器与展示分离

```jsx
// 容器：管数据与逻辑
function PostListContainer() {
  const [posts, setPosts] = useState([])
  useEffect(() => { loadPosts().then(setPosts) }, [])
  return <PostList posts={posts} />
}

// 展示：只收 props，纯渲染，易测易复用
function PostList({ posts }) {
  return <ul>{posts.map(p => <li key={p.id}>{p.title}</li>)}</ul>
}
```

好处：展示组件纯函数，测试无需 mock 数据获取；容器变更不影响视图。

## children 与组合优于配置

```jsx
// ❌ 配置项越加越多
<Card title="A" subtitle="..." headerAction={<Button/>} footer={<.../>} showBorder />

// ✅ 用组合表达结构
<Card>
  <Card.Header><h2>A</h2></Card.Header>
  <Card.Body>内容</Card.Body>
  <Card.Footer><Button>确定</Button></Card.Footer>
</Card>
```

React 的 `children` 让调用方决定结构，**比堆布尔 prop 更灵活**，也呼应[插槽]({{ '/posts/vue-composables/' | relative_url }})的思路。

### Compound Components

```jsx
{% raw %}
function Tabs({ children }) {
  const [active, setActive] = useState(0)
  return (
    <TabsContext.Provider value={{ active, setActive }}>
      {children}
    </TabsContext.Provider>
  )
}
{% endraw %}
Tabs.List = TabsList
Tabs.Panel = TabsPanel
```

用 `<Tabs><Tabs.List/><Tabs.Panel/></Tabs>` 组合，内部通过 Context 共享状态（Context 见[状态组织]({{ '/posts/react-state-architecture/' | relative_url }})）。适合组件库，业务代码不必强上。

## 受控与非受控的取舍

```jsx
// 受控：父级持有状态
<DatePicker value={date} onChange={setDate} />

// 非受控：组件内部自管，父级用 ref 或回调取结果
<DatePicker defaultValue={today} onChange={console.log} />
```

组件库常同时支持两种；业务组件优先受控，数据源唯一更可预测。

## 不要过度抽象

```text
出现一次  → 不抽
出现两次  → 先复制，观察差异
出现三次且差异稳定 → 再抽公共组件
```

[ YAGNI]({{ '/posts/se-design-principles/' | relative_url }})在 React 里尤其重要：过早抽象常导致 prop 列表膨胀、配置项互相打架。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [事件与表单]({{ '/posts/react-forms/' | relative_url }}) |
| 卷一 · 本篇 | 组件结构与组合模式 |
| 卷二 · 下一篇 | [useState 与不可变性]({{ '/posts/react-state/' | relative_url }}) |
| 相关 | [软件工程设计原则]({{ '/posts/se-design-principles/' | relative_url }}) · [Vue 组合式函数]({{ '/posts/vue-composables/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

> 卷一「基础与渲染」四篇到此完成。卷二进入 Hooks 与状态。

## 踩坑与最佳实践

**为了复用三行 JSX 建一个带十个 prop 的组件**。配置地狱，先复制观察。

**容器里塞满视图细节**。展示与逻辑分离，测试更轻松。

**用布尔 prop 控制所有变体**。改用 children 组合。

**在深层组件层层透传回调**。考虑 Context 或状态上提（卷二第 8 篇）。

**每个小状态都提到全局**。就近管理（见[ Vue Pinia 的适用边界]({{ '/posts/vue-pinia/' | relative_url }})）。

## 小结

- 按职责拆组件，单一职责、状态就近
- 容器/展示分离让视图纯函数化、易测
- `children` 组合优于配置 prop，Compound Components 适合组件库
- 三次重复且差异稳定再抽象，避免过度设计

卷一立住了渲染基础。卷二进入 React 的核心：Hooks 与状态。

想深入的话，从这几个地方入手：

- [useState 与不可变性]({{ '/posts/react-state/' | relative_url }})
- [软件工程：设计原则]({{ '/posts/se-design-principles/' | relative_url }})
