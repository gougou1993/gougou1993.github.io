---
title: TypeScript 与 Vue
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, TypeScript]
---

这是「Vue.js 教程系列」卷三第 2 篇。Vue 3 对 TypeScript 支持良好，`<script setup lang="ts">` 能为 props、emits、ref 与 Store 提供类型安全。TS 基础见[TypeScript 入门与实战]({{ '/posts/typescript-basics/' | relative_url }})。

## 开启 TS

创建项目时选 TypeScript，或给 SFC 加 `lang="ts"`：

```vue
<script setup lang="ts">
import { ref } from 'vue'
const count = ref(0)   // 推导为 Ref<number>
count.value = 'oops'   // 类型错误
</script>
```

配合 `vue-tsc` 做模板类型检查：

```bash
npx vue-tsc --noEmit
```

与[静态分析与质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})一致：**类型检查要进 CI，不靠自觉**。

## 类型化 props 与 emits

### 运行时声明（推荐给需要校验的组件）

```ts
const props = defineProps<{
  title: string
  count?: number
  tags: string[]
}>()

const emit = defineEmits<{
  (e: 'update:title', value: string): void
  (e: 'submit', payload: { id: number }): void
}>()
```

### 带默认值

```ts
interface Props {
  title: string
  count?: number
  tags?: string[]
}
const props = withDefaults(defineProps<Props>(), {
  count: 0,
  tags: () => [],
})
```

`withDefaults` 的数组/对象默认值仍需工厂函数。

## 类型化 ref 与 computed

```ts
import { ref, computed } from 'vue'

interface User { id: number; name: string }
const user = ref<User | null>(null)
const displayName = computed(() => user.value?.name ?? '未登录')
```

**别给 ref 标 `Ref<T>` 再初始化 `null` 却忘了联合类型**：`ref<User | null>(null)` 才准确。

## 组合式函数与 Store 的类型

```ts
// useFetch.ts
export function useFetch<T>(url: Ref<string>) {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  return { data, error }
}
```

泛型让调用方获得具体返回类型，呼应[泛型]({{ '/posts/python-typing/' | relative_url }})里"单一来源、类型传递"的思路。

Pinia Store 由 `defineStore` 自动推导类型，无需手工标注；`storeToRefs` 也保留类型。

## 模板里的类型检查

`vue-tsc` 能检查模板中的 props 名、事件名与部分表达式类型。常见坑：

| 问题 | 处理 |
| --- | --- |
| 组件报"找不到类型" | 确保 `vue-tsc` 而非仅 `tsc`，配 `env.d.ts` |
| 模板里事件参数隐式 any | 在 `defineEmits` 里声明 payload 类型 |
| `ref` 初始值 `null` 后续赋对象 | 显式 `ref<T \| null>(null)` |

## 渐进采用

```text
新项目：直接 TS + vue-tsc + CI 门禁
老项目：先给新组件加 lang="ts"，逐步迁移
小原型：JS 即可，不必上类型负担
```

与[类型注解与静态检查]({{ '/posts/python-typing/' | relative_url }})一致：**注解不是运行时校验**，外部 API 数据仍需运行时验证（见[工具 Schema 设计]({{ '/posts/agent-rag-tools/' | relative_url }})里的同类边界）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [Vue Router]({{ '/posts/vue-router/' | relative_url }}) |
| 卷三 · 本篇 | TypeScript 与 Vue |
| 卷三 · 下一篇 | [测试与工程化]({{ '/posts/vue-testing/' | relative_url }}) |
| 前置 | [TypeScript 入门与实战]({{ '/posts/typescript-basics/' | relative_url }}) |
| 总览 | [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }}) |
| 导航页 | [Vue.js 系列]({{ '/vue/' | relative_url }}) |

## 踩坑与最佳实践

**只跑 `tsc` 不跑 `vue-tsc`**。模板里的错误查不到。

**`ref<User>()` 初始化 `null`**。用 `ref<User \| null>(null)`。

**`withDefaults` 里数组默认值直接写 `[]`**。多实例共享，用 `() => []`。

**以为类型检查替代运行时校验**。API 响应仍需验证。

**老项目一口气全量迁 TS**。渐进迁移，先新组件。

## 小结

- `<script setup lang="ts">` + `vue-tsc` 提供组件与模板的类型检查
- `defineProps<T>()` / `withDefaults` / `defineEmits<T>()` 类型化组件契约
- 泛型 Composable 与自动推导的 Pinia Store 让类型沿调用链传递
- 类型是静态约束，不替代运行时输入校验；接入 CI 才有持续保障

下一篇讲组件测试与工程化交付。

想深入的话，从这几个地方入手：

- [TypeScript 入门与实战]({{ '/posts/typescript-basics/' | relative_url }})
- [测试与工程化]({{ '/posts/vue-testing/' | relative_url }})
