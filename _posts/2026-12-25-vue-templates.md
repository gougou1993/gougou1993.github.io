---
title: 模板语法与指令
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, 模板]
---

这是「Vue.js 教程系列」卷一第 2 篇。Vue 模板是带指令的 HTML：保留熟悉的结构，加上数据绑定与条件/列表渲染。

## 插值

{% raw %}
```vue
<p>{{ message }}</p>
<p>{{ count + 1 }}</p>
<p>{{ user.name.toUpperCase() }}</p>
```
{% endraw %}

双花括号是纯文本插值，**不会解析 HTML**。需要渲染富文本用 `v-html`，但只对可信内容使用，防 XSS（见[ HTML 安全]({{ '/posts/html-validation-tools/' | relative_url }})）。

## 常用指令

| 指令 | 作用 | 简写 |
| --- | --- | --- |
| `v-bind` | 绑定属性 | `:` |
| `v-on` | 绑定事件 | `@` |
| `v-if` / `v-else-if` / `v-else` | 条件渲染（增删节点） | — |
| `v-show` | 条件显示（切 CSS display） | — |
| `v-for` | 列表渲染 | — |
| `v-model` | 表单双向绑定 | — |

### 属性与事件

```vue
<img :src="avatarUrl" :alt="user.name">
<button :disabled="loading" @click="submit">提交</button>
```

与原生 [HTML 属性]({{ '/posts/html-basics/' | relative_url }})和[ DOM 事件]({{ '/posts/javascript-dom-events/' | relative_url }})对应，只是值来自响应式状态。

### 条件渲染

```vue
<p v-if="score >= 90">优秀</p>
<p v-else-if="score >= 60">及格</p>
<p v-else>待提高</p>

<div v-show="isOpen">展开内容</div>
```

| | `v-if` | `v-show` |
| --- | --- | --- |
| 行为 | 真正创建/销毁节点 | 只切 `display` |
| 开销 | 切换贵、初始便宜 | 切换便宜、初始渲染 |
| 适合 | 很少切换、含重子组件 | 频繁切换 |

### 列表渲染

```vue
{% raw %}
<li v-for="item in items" :key="item.id">
  {{ item.name }}
</li>
{% endraw %}
```

**`:key` 必须稳定且唯一**（用业务 id，不用数组下标）：Vue 靠 key 复用节点，用下标会在插入/排序时导致状态错位（经典 bug）。

遍历对象：

```vue
{% raw %}
<li v-for="(value, key) in profile" :key="key">{{ key }}: {{ value }}</li>
{% endraw %}
```

### 表单双向绑定

```vue
<input v-model="keyword" placeholder="搜索">
<textarea v-model="bio"></textarea>
<input type="checkbox" v-model="agreed">
<select v-model="category">
  <option value="tech">技术</option>
  <option value="life">生活</option>
</select>
```

`v-model` 自动同步值与输入事件，省去手写 `:value` + `@input`（对应原生[表单基础]({{ '/posts/html-forms/' | relative_url }})）。

## 事件修饰符

```vue
<form @submit.prevent="submit">…</form>
<button @click.stop="handle">…</button>
<input @keyup.enter="search">
<div @click.once="track">…</div>
```

| 修饰符 | 作用 |
| --- | --- |
| `.prevent` | 阻止默认行为（如表单提交刷新） |
| `.stop` | 阻止冒泡 |
| `.self` | 仅事件目标自身触发 |
| `.once` | 只触发一次 |
| `.enter` 等 | 指定按键 |

## 模板与 Computed 的分工

```vue
{% raw %}
<!-- ❌ 模板里塞复杂逻辑 -->
<p>{{ items.filter(i => i.active).sort(...).length }}</p>

<!-- ✅ 派生状态放 computed -->
<p>{{ activeCount }}</p>
{% endraw %}
```

模板保持声明式、易读；复杂派生交给 `computed`（下一篇）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [Vue 3 入门]({{ '/posts/vue-getting-started/' | relative_url }}) |
| 卷一 · 本篇 | 模板语法与指令 |
| 卷一 · 下一篇 | [响应式基础]({{ '/posts/vue-reactivity/' | relative_url }}) |
| 相关 | [HTML 基础]({{ '/posts/html-basics/' | relative_url }}) · [表单]({{ '/posts/html-forms/' | relative_url }}) |
| 总览 | [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }}) |
| 导航页 | [Vue.js 系列]({{ '/vue/' | relative_url }}) |

## 踩坑与最佳实践

**`v-for` 用数组下标当 key**。插入/排序时组件状态错位，用稳定 id。

**`v-if` 和 `v-for` 写在同一元素**。`v-for` 优先级更高，会每次循环判断条件；先过滤或用 `<template>` 分包。

**`v-html` 渲染用户输入**。XSS 风险，只用于可信内容。

**模板里堆复杂计算**。移到 `computed`。

**`v-show` 用于几乎不切换的重组件**。用 `v-if` 避免初始渲染开销。

## 小结

- 插值（双花括号）输出纯文本，属性用 `:`，事件用 `@`
- `v-if` 增删节点，`v-show` 切显示；`v-for` 必配稳定 `:key`
- `v-model` 简化表单双向绑定，事件修饰符处理 `.prevent` / `.stop` / 按键
- 模板只描述"是什么"，复杂派生逻辑放 `computed`

下一篇讲 Vue 的心脏：响应式系统。

想深入的话，从这几个地方入手：

- [Vue 3 入门]({{ '/posts/vue-getting-started/' | relative_url }})
- [响应式基础]({{ '/posts/vue-reactivity/' | relative_url }})
