---
title: 组件通信：props、emits 与 v-model
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, 组件]
---

这是「Vue.js 教程系列」卷二第 1 篇。组件拆开之后，怎么传递数据、怎么通知父级、怎么做双向绑定？Vue 的答案建立在**单向数据流**之上。

## 单向数据流

```text
父组件 ── props ──→ 子组件
父组件 ←── emits ── 子组件
```

- 父级通过 `props` 向下传数据
- 子组件通过 `emits` 向上发事件
- **子组件不直接修改 prop**（Vue 会警告，且破坏可追溯性）

这与[软件工程：单一职责]({{ '/posts/se-design-principles/' | relative_url }})一致：数据归属清晰，问题好定位。

## props

```vue
<!-- Child.vue -->
<script setup>
const props = defineProps({
  title: { type: String, required: true },
  count: { type: Number, default: 0 },
  tags: { type: Array, default: () => [] }
})
</script>

<template><h2>{{ title }} ({{ count }})</h2></template>
```

要点：

- `defineProps` 是编译期宏，`<script setup>` 里无需 import
- 对象/数组默认值必须是**工厂函数**，避免多个实例共享同一份数组
- 模板里直接用 `title`，脚本里用 `props.title`
- 类型校验只开发期报警，不替代运行时输入校验

## emits

```vue
<!-- Child.vue -->
<script setup>
const emit = defineEmits(['increment', 'submit'])
</script>

<template>
  <button @click="emit('increment', 1)">+1</button>
</template>
```

```vue
<!-- Parent.vue -->
<script setup>
import { ref } from 'vue'
import Child from './Child.vue'
const count = ref(0)
</script>

<template>
  <Child :count="count" @increment="n => count += n" />
</template>
```

事件名用 kebab-case（`@update:title`），符合 HTML 属性大小写不敏感的规则。

## v-model：双向绑定的语法糖

```vue
<!-- 子组件 -->
<script setup>
defineProps({ modelValue: String })
const emit = defineEmits(['update:modelValue'])
</script>

<template>
  <input :value="modelValue" @input="emit('update:modelValue', $event.target.value)">
</template>
```

```vue
<!-- 父组件 -->
<MyInput v-model="keyword" />
```

`v-model` 等价于 `:modelValue="keyword" @update:modelValue="keyword = $event"`。

### 多个 v-model 与修饰符

```vue
<UserForm v-model:name="name" v-model:email="email" />
```

```js
defineProps({ name: String, email: String, nameModifiers: Object })
const emit = defineEmits(['update:name', 'update:email'])
```

适合表单组件，和[原生表单]({{ '/posts/html-forms/' | relative_url }})的双向绑定体验一致，但由组件自己控制呈现。

## 何时不用 props/emits

| 场景 | 更合适的做法 |
| --- | --- |
| 深层嵌套、多组件共享 | Pinia 或 provide/inject（卷二第 7、8 篇） |
| 兄弟组件频繁通信 | 状态上提到共同父级或 Pinia |
| 纯展示无需自身状态 | 保持无状态组件，只收 props |

**别为了"省一层 props"就上全局状态**：先试状态上提，复用面变大再引入 Pinia。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [侦听与生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }}) |
| 卷二 · 本篇 | 组件通信：props、emits 与 v-model |
| 卷二 · 下一篇 | [插槽与组合式函数]({{ '/posts/vue-composables/' | relative_url }}) |
| 相关 | [HTML 表单]({{ '/posts/html-forms/' | relative_url }}) · [设计原则]({{ '/posts/se-design-principles/' | relative_url }}) |
| 总览 | [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }}) |
| 导航页 | [Vue.js 系列]({{ '/vue/' | relative_url }}) |

## 踩坑与最佳实践

**子组件直接改 prop**。发 `emits` 让父级改，或复制到本地 ref。

**对象/数组默认值写成 `() => []` 以外**（如直接 `[]`）。多实例共享同一引用，互相污染。

**props 层层透传三四层**。考虑 provide/inject 或 Pinia。

**`v-model` 子组件不 emit `update:modelValue`**。绑定不会生效。

**用 props 传所有东西**。只传组件真正需要的数据，避免接口过宽（见[工具 Schema]({{ '/posts/tool-schema/' | relative_url }})里"少参数"的同类思路）。

## 小结

- 单向数据流：父传 `props`，子发 `emits`，子组件不直接改 prop
- `defineProps` 支持类型、必填与工厂默认值；`defineEmits` 声明事件
- `v-model` 是 `modelValue` + `update:modelValue` 的语法糖，支持多个绑定
- 通信方式按距离选：props/emits → 状态上提 → provide/inject → Pinia

下一篇讲内容分发与逻辑复用：插槽与组合式函数。

想深入的话，从这几个地方入手：

- [插槽与组合式函数]({{ '/posts/vue-composables/' | relative_url }})
- [Pinia 状态管理]({{ '/posts/vue-pinia/' | relative_url }})
