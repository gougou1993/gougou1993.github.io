---
title: 依赖注入与组件复用模式
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, 组件]
---

这是「Vue.js 教程系列」卷二收官篇。除了 props 与 Pinia，Vue 还提供 `provide`/`inject`、动态组件、异步组件与 `<KeepAlive>`，用来处理更深层的组件协作。

## provide / inject：跨层级传值

```vue
<!-- 祖先组件 -->
<script setup>
import { ref, provide, readonly } from 'vue'
const theme = ref('light')
provide('theme', readonly(theme))
</script>
```

```vue
<!-- 任意深层后代 -->
<script setup>
import { inject } from 'vue'
const theme = inject('theme', 'light')   // 第二个参数是默认值
</script>
```

| 场景 | 推荐 |
| --- | --- |
| 父子一两层 | `props` / `emits` |
| 跨多层、少量稳定依赖（主题、语言、表单上下文） | `provide` / `inject` |
| 多组件频繁读写、跨路由 | Pinia |

**`provide` 默认不是响应式的吗？** 传 `ref` 就是响应的；用 `readonly()` 包一层，防止后代随意改祖先状态（保持单向约束）。

## 动态组件

```vue
<script setup>
import { ref } from 'vue'
import TabA from './TabA.vue'
import TabB from './TabB.vue'

const tabs = { a: TabA, b: TabB }
const current = ref('a')
</script>

<template>
  <component :is="tabs[current]" />
</template>
```

适合标签页、步骤条等"同一位置切换不同组件"的场景。

## 异步组件与代码分割

```vue
<script setup>
import { defineAsyncComponent } from 'vue'
const HeavyChart = defineAsyncComponent(() => import('./HeavyChart.vue'))
</script>
```

配合[动态导入]({{ '/posts/html-resource-loading/' | relative_url }})与 Vite 分包：**首屏不加载重组件，用到时再下载**（见[构建优化]({{ '/posts/se-cicd-pipeline/' | relative_url }})）。

可配 `loadingComponent`、`errorComponent` 与 `delay` 优化体验。

## KeepAlive：缓存组件状态

```vue
<KeepAlive include="TabA">
  <component :is="tabs[current]" />
</KeepAlive>
```

- 切走时不销毁组件实例，保留输入与滚动位置
- 配合生命周期 `onActivated` / `onDeactivated`（见[侦听与生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }})）
- **别滥用**：缓存过多实例占内存，只用于确实需要保留状态的页签

## 组件设计清单

```markdown
- [ ] 职责单一，能用一句话说清（见[设计原则]({{ '/posts/se-design-principles/' | relative_url }})）
- [ ] props 只收必要数据，复杂派生用 computed
- [ ] 状态尽量就近管理，共享再上提
- [ ] 事件命名清晰，不直接改 prop
- [ ] 副作用在 onUnmounted 清理
- [ ] 重组件按需异步加载
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [Pinia 状态管理]({{ '/posts/vue-pinia/' | relative_url }}) |
| 卷二 · 本篇 | 依赖注入与组件复用模式 |
| 卷三 · 下一篇 | [Vue Router 与单页应用]({{ '/posts/vue-router/' | relative_url }}) |
| 相关 | [插槽与组合式函数]({{ '/posts/vue-composables/' | relative_url }}) · [软件工程：设计原则]({{ '/posts/se-design-principles/' | relative_url }}) |
| 总览 | [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }}) |
| 导航页 | [Vue.js 系列]({{ '/vue/' | relative_url }}) |

## 踩坑与最佳实践

**用 provide/inject 传所有共享状态**。频繁读写用 Pinia，provide 适合稳定的上下文依赖。

**inject 不改默认值就直接用可变对象**。多实例可能共享，必要时用工厂函数。

**所有组件都 KeepAlive**。占内存，只缓存需要保留状态的。

**重组件首屏全加载**。用 `defineAsyncComponent` 按需加载。

**provide 暴露可写 ref 给后代随意改**。用 `readonly()` 约束。

## 小结

- `provide`/`inject` 解决跨层级稳定依赖传值，传 `ref` 保持响应并配 `readonly`
- 动态组件处理同位置切换，异步组件配合代码分割降首屏成本
- `<KeepAlive>` 缓存实例状态，按需使用
- 组件设计遵循单一职责、状态就近、副作用必清理

卷二把组件与状态讲完，卷三进入路由、TypeScript、测试与实战。

想深入的话，从这几个地方入手：

- [Pinia 状态管理]({{ '/posts/vue-pinia/' | relative_url }})
- [Vue Router 与单页应用]({{ '/posts/vue-router/' | relative_url }})
