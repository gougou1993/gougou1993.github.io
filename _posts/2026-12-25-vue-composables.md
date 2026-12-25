---
title: 插槽与组合式函数
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, 组合式函数]
---

这是「Vue.js 教程系列」卷二第 2 篇。Vue 的复用分两条线：**插槽复用视图结构**，**组合式函数（Composables）复用有状态的逻辑**。

## 插槽：把内容交给组件摆放

```vue
<!-- Card.vue -->
<template>
  <div class="card">
    <header><slot name="header">默认标题</slot></header>
    <main><slot /></main>
    <footer><slot name="footer" /></footer>
  </div>
</template>
```

```vue
<Card>
  <template #header><h2>文章标题</h2></template>
  <p>正文内容……</p>
  <template #footer><button>阅读</button></template>
</Card>
```

| 类型 | 用途 |
| --- | --- |
| 默认插槽 | 主要内容占位 |
| 具名插槽 | 多个明确区域（header/footer） |
| 作用域插槽 | 子组件把数据回传给父级模板 |

### 作用域插槽

```vue
<!-- List.vue -->
<template>
  <ul><li v-for="item in items" :key="item.id"><slot :item="item" /></li></ul>
</template>
```

```vue
<List :items="posts">
  <template #default="{ item }">
    <strong>{{ item.title }}</strong> — {{ item.author }}
  </template>
</List>
```

**子组件管列表逻辑，父组件管每项怎么渲染**，职责干净分离。

## 组合式函数：复用有状态逻辑

```js
// composables/useFetch.js
import { ref, watchEffect } from 'vue'

export function useFetch(url) {
  const data = ref(null)
  const error = ref(null)
  const loading = ref(false)

  watchEffect(onCleanup => {
    const controller = new AbortController()
    loading.value = true
    error.value = null
    fetch(url.value, { signal: controller.signal })
      .then(r => r.json())
      .then(json => { data.value = json })
      .catch(e => { if (e.name !== 'AbortError') error.value = e })
      .finally(() => { loading.value = false })
    onCleanup(() => controller.abort())
  })

  return { data, error, loading }
}
```

在组件里用：

```vue
<script setup>
import { ref } from 'vue'
import { useFetch } from './composables/useFetch'

const url = ref('/api/posts')
const { data, error, loading } = useFetch(url)
</script>
```

命名约定 `useXxx`，返回一组 `ref`，与 React Hooks 思路相似但**只在 `setup` 顶层调用、无需依赖数组**。

## 插槽 vs Composables vs 组件

| 需求 | 选 |
| --- | --- |
| 同一套外壳、不同内容排布 | 插槽 |
| 多组件共用请求、计时、表单等逻辑 | Composable |
| 同一套结构与逻辑，只换数据 | 普通组件 + props |

别把"复用逻辑"硬做成高阶组件或 mixin；Vue 3 里 **Composable 是逻辑复用的首选**（[设计原则]({{ '/posts/se-design-principles/' | relative_url }})里的单一职责）。

## 写 Composable 的注意点

- **副作用必清理**：`onCleanup` / `onUnmounted` 取消请求与监听（见[侦听与生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }})）
- **返回 ref 而非 reactive**：调用方解构不丢响应性
- **副作用放组件作用域内**：不要在模块顶层直接调 `watchEffect`，否则跨实例共享
- **可测性**：纯逻辑部分尽量与 Vue 解耦（见[可测性设计]({{ '/posts/se-testability/' | relative_url }})）

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [组件通信]({{ '/posts/vue-components/' | relative_url }}) |
| 卷二 · 本篇 | 插槽与组合式函数 |
| 卷二 · 下一篇 | [Pinia 状态管理]({{ '/posts/vue-pinia/' | relative_url }}) |
| 相关 | [侦听与生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }}) · [可测性设计]({{ '/posts/se-testability/' | relative_url }}) |
| 总览 | [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }}) |
| 导航页 | [Vue.js 系列]({{ '/vue/' | relative_url }}) |

## 踩坑与最佳实践

**用插槽传数据而不是展示逻辑**。数据用 props，结构定制用插槽。

**Composable 返回 `reactive` 对象**。调用方一解构就丢响应性，返回 `ref`。

**Composable 里不清理副作用**。请求竞态与内存泄漏。

**在模块顶层调用 `watchEffect`**。跨组件实例共享状态。

**继续用 Vue 2 mixin**。命名冲突、来源不清，改用 Composable。

## 小结

- 插槽复用视图结构：默认、具名、作用域插槽分别解决不同层次的内容分发
- 组合式函数（`useXxx`）复用有状态逻辑，返回 `ref`，副作用在组件作用域内注册并清理
- 逻辑复用优先 Composable，结构复用优先插槽与组件
- 命名清晰、返回 ref、必清理副作用

下一篇讲跨组件共享状态：Pinia。

想深入的话，从这几个地方入手：

- [组件通信]({{ '/posts/vue-components/' | relative_url }})
- [Pinia 状态管理]({{ '/posts/vue-pinia/' | relative_url }})
