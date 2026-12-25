---
title: 侦听与生命周期
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, 生命周期]
---

这是「Vue.js 教程系列」卷一收官篇。当状态变化需要触发**副作用**（发请求、写缓存、绑事件），就要用 `watch` / `watchEffect`；而挂载与清理则交给生命周期钩子。

## watch：显式指定依赖

```js
import { ref, watch } from 'vue'

const keyword = ref('')
watch(keyword, (newVal, oldVal) => {
  console.log(`从 ${oldVal} 变为 ${newVal}`)
  fetchResults(newVal)
})
```

选项：

| 选项 | 作用 |
| --- | --- |
| `immediate: true` | 创建时立即执行一次 |
| `deep: true` | 深层监听对象/数组变化 |
| `flush: 'post'` | 在 DOM 更新后执行（默认 `'pre'`） |

```js
watch(() => user.value.name, name => { /* 只监听一个字段 */ })
```

**尽量监听具体字段**，别无脑 `deep: true`（遍历成本与意外触发）。

## watchEffect：自动追踪依赖

```js
import { ref, watchEffect } from 'vue'

const id = ref(1)
watchEffect(() => {
  fetchUser(id.value)   // 用到谁就追踪谁
})
```

| | `watch` | `watchEffect` |
| --- | --- | --- |
| 依赖 | 显式指定 | 自动追踪回调中读取的响应式值 |
| 执行时机 | 默认变化时才执行 | 立即执行一次，再随依赖变化 |
| 适合 | 需要旧值、精确控制 | 依赖随逻辑变化的副作用 |

## 停止侦听与清理副作用

```js
const stop = watchEffect(onCleanup => {
  const controller = new AbortController()
  fetch(url, { signal: controller.signal })
  onCleanup(() => controller.abort())   // 依赖变化或组件卸载时取消旧请求
})

// 手动停止
stop()
```

**`onCleanup` 是防竞态的关键**：快速输入搜索关键词时，旧请求被取消，不会覆盖新结果（呼应[异步取消]({{ '/posts/python-asyncio/' | relative_url }})与[并发工具]({{ '/posts/javascript-concurrency-tool/' | relative_url }})里的取消思路）。

## 生命周期钩子

```text
setup
  ↓
onBeforeMount → onMounted        （DOM 挂载）
  ↓
onBeforeUpdate → onUpdated       （响应式更新）
  ↓
onBeforeUnmount → onUnmounted    （卸载清理）
```

```vue
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const width = ref(0)
function onResize() { width.value = window.innerWidth }

onMounted(() => {
  window.addEventListener('resize', onResize)
  onResize()
})
onUnmounted(() => window.removeEventListener('resize', onResize))
</script>
```

**谁注册、谁清理**：在 `onMounted` 加的事件监听、定时器、订阅，必须在 `onUnmounted` 移除，否则内存泄漏（见[软件工程：错误处理]({{ '/posts/javascript-errors/' | relative_url }})）。

| 钩子 | 典型用途 |
| --- | --- |
| `onMounted` | 访问 DOM、发初始请求、绑全局事件 |
| `onUpdated` | DOM 更新后操作（少用，容易死循环） |
| `onUnmounted` | 清理监听器、定时器、取消请求 |
| `onActivated` / `onDeactivated` | 配合 `<KeepAlive>` 的缓存组件 |

## 什么时候不需要 watch

很多场景用 `computed` 就够了：

```js
// ❌ 用 watch 同步派生状态
watch(items, v => { total.value = v.length })

// ✅ computed 自动派生
const total = computed(() => items.value.length)
```

**`computed` 描述"值是什么"，`watch` 描述"变化时要做什么"**。先问自己要不要副作用。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [响应式基础]({{ '/posts/vue-reactivity/' | relative_url }}) |
| 卷一 · 本篇 | 侦听与生命周期 |
| 卷二 · 下一篇 | [组件通信：props、emits 与 v-model]({{ '/posts/vue-components/' | relative_url }}) |
| 相关 | [JavaScript 事件机制]({{ '/posts/javascript-dom-events/' | relative_url }}) · [并发与取消]({{ '/posts/javascript-concurrency-tool/' | relative_url }}) |
| 总览 | [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }}) |
| 导航页 | [Vue.js 系列]({{ '/vue/' | relative_url }}) |

> 卷一「基础与响应式」四篇到此完成。卷二进入组件与状态。

## 踩坑与最佳实践

**用 `watch` 同步派生值**。用 `computed`。

**无脑 `deep: true`**。监听具体路径，减少意外触发。

**`watchEffect` 里不发异步请求却不清理**。用 `onCleanup` 取消旧请求。

**`onMounted` 绑事件、`onUnmounted` 不摘**。必配清理，防泄漏。

**`onUpdated` 里改响应式状态**。容易造成无限更新循环。

## 小结

- `watch` 显式指定依赖、可拿旧值；`watchEffect` 自动追踪、立即执行
- `onCleanup` 在依赖变化或卸载时取消旧副作用，防请求竞态
- 生命周期用 `onMounted` 初始化、`onUnmounted` 清理，谁注册谁移除
- 派生值用 `computed`，只有真正需要副作用才用侦听器

卷一立住了响应式心智模型。卷二讲组件怎么拆、状态怎么共享。

想深入的话，从这几个地方入手：

- [响应式基础]({{ '/posts/vue-reactivity/' | relative_url }})
- [组件通信]({{ '/posts/vue-components/' | relative_url }})
