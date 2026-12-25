---
title: 实战：用 Vue 3 + Vite 做一个内容管理界面
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, 实战]
---

这是「Vue.js 教程系列」卷三收官篇，也是整个系列的收官。做一个贴近本站场景的小项目：**文章管理界面**——列表、搜索、分类筛选、新增与持久化，把前面十一篇的知识串成一条线。

## 功能与结构

```text
src/
├── main.js
├── App.vue                 # 布局 + RouterView
├── router/index.js         # /posts、/posts/:slug、/about
├── stores/posts.js         # Pinia：文章列表与操作
├── composables/useFetch.js # 通用请求逻辑
└── views/
    ├── PostList.vue        # 搜索 + 筛选 + 列表
    └── PostDetail.vue      # 详情
```

## Step 1：Store 作为单一数据源

```js
// stores/posts.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const usePostsStore = defineStore('posts', () => {
  const posts = ref([])
  const keyword = ref('')
  const category = ref('全部')

  const categories = computed(() =>
    ['全部', ...new Set(posts.value.map(p => p.category))]
  )
  const filtered = computed(() => posts.value.filter(p => {
    const hit = p.title.toLowerCase().includes(keyword.value.toLowerCase())
    const cat = category.value === '全部' || p.category === category.value
    return hit && cat
  }))

  function load(list) { posts.value = list }
  function add(post) { posts.value.unshift({ id: crypto.randomUUID(), ...post }) }

  return { posts, keyword, category, categories, filtered, load, add }
})
```

派生状态（分类、筛选结果）全部用 `computed`，不存冗余字段（[响应式基础]({{ '/posts/vue-reactivity/' | relative_url }})）。

## Step 2：列表页组合各能力

```vue
<!-- views/PostList.vue -->
<script setup>
import { storeToRefs } from 'pinia'
import { usePostsStore } from '../stores/posts'

const store = usePostsStore()
const { keyword, category, categories, filtered } = storeToRefs(store)
const { add } = store

function onCreate() {
  add({ title: '新文章', category: '技术教程' })
}
</script>

<template>
  <input v-model="keyword" placeholder="搜索标题">
  <select v-model="category">
    <option v-for="c in categories" :key="c" :value="c">{{ c }}</option>
  </select>
  <button @click="onCreate">新增</button>

  <ul>
    <li v-for="p in filtered" :key="p.id">
      <RouterLink :to="{ name: 'post', params: { slug: p.id } }">{{ p.title }}</RouterLink>
      <span>{{ p.category }}</span>
    </li>
  </ul>
  <p v-if="!filtered.length">没有匹配的文章</p>
</template>
```

这里用到了：`v-model`、计算属性、`v-for` + 稳定 `:key`、`storeToRefs`、`RouterLink`（[模板]({{ '/posts/vue-templates/' | relative_url }})、[组件]({{ '/posts/vue-components/' | relative_url }})、[Pinia]({{ '/posts/vue-pinia/' | relative_url }})、[Router]({{ '/posts/vue-router/' | relative_url }})）。

## Step 3：详情与参数监听

```vue
<!-- views/PostDetail.vue -->
<script setup>
import { ref, watch } from 'vue'
import { useRoute } from 'vue-router'
import { usePostsStore } from '../stores/posts'

const route = useRoute()
const store = usePostsStore()
const post = ref(null)

watch(() => route.params.slug, slug => {
  post.value = store.posts.find(p => p.id === slug) ?? null
}, { immediate: true })
</script>

<template>
  <article v-if="post"><h1>{{ post.title }}</h1><p>{{ post.category }}</p></article>
  <p v-else>未找到该文章</p>
</template>
```

**用 `watch` 监听路由参数**：同一组件复用时参数变化但实例不重建（[Vue Router 踩坑]({{ '/posts/vue-router/' | relative_url }})）。

## Step 4：测试关键行为

```js
import { mount } from '@vue/test-utils'
import { createPinia, setActivePinia } from 'pinia'
import { describe, it, expect, beforeEach } from 'vitest'
import PostList from './PostList.vue'

beforeEach(() => setActivePinia(createPinia()))

describe('PostList', () => {
  it('搜索标题过滤列表', async () => {
    const wrapper = mount(PostList, { global: { plugins: [createPinia()] } })
    await wrapper.get('input').setValue('Vue')
    expect(wrapper.text()).not.toContain('Python')
  })
})
```

依赖隔离 + 行为断言（[测试与工程化]({{ '/posts/vue-testing/' | relative_url }})）。

## Step 5：工程收尾

```bash
npm run lint && npx vue-tsc --noEmit && npm test -- --run && npm run build
```

产物 `dist/` 部署到静态托管；若启用 History 模式，配置 fallback 到 `index.html`（[CI/CD 流水线]({{ '/posts/se-cicd-pipeline/' | relative_url }})）。

## 可以怎么扩展

| 需求 | 接哪一篇 |
| --- | --- |
| 后端真实 API | [组合式函数]({{ '/posts/vue-composables/' | relative_url }})里的 `useFetch` + `onCleanup` |
| 编辑表单与校验 | [v-model]({{ '/posts/vue-components/' | relative_url }}) + [原生表单约束]({{ '/posts/html-validation/' | relative_url }}) |
| 登录与权限 | [导航守卫]({{ '/posts/vue-router/' | relative_url }}) + 后端鉴权 |
| 轻量状态改为 provide/inject | [依赖注入]({{ '/posts/vue-patterns/' | relative_url }}) |
| 类型全面加固 | [TypeScript 与 Vue]({{ '/posts/vue-typescript/' | relative_url }}) |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [测试与工程化]({{ '/posts/vue-testing/' | relative_url }}) |
| 卷三 · 本篇 | 实战：用 Vue 3 + Vite 做一个内容管理界面 |
| 总览 | [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }}) |
| 导航页 | [Vue.js 系列]({{ '/vue/' | relative_url }}) |

> 本篇是「Vue.js 教程系列」最后一期。三卷 12 篇从响应式、组件化到路由工程与实战，完整闭环。

## 小结

这个实战把全系列串成一条闭环：

1. **响应式**：单一数据源 + `computed` 派生
2. **组件**：`v-model` / `v-for` / `storeToRefs` 各司其职
3. **路由**：`RouterLink` + 参数监听
4. **测试**：独立 Pinia + 行为断言
5. **工程**：lint + `vue-tsc` + test + build 接进 CI

配合已完成的 [HTML]({{ '/html/' | relative_url }})、[CSS]({{ '/css/' | relative_url }})、[JavaScript]({{ '/js/' | relative_url }})、[软件工程]({{ '/se/' | relative_url }}) 系列，博客已形成从原生三件套到现代前端框架与工程交付的完整路径。

想深入的话，从这几个地方入手：

- [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }})
- [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }})
- [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }})
