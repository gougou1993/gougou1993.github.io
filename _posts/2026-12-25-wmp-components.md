---
title: 自定义组件与通信
date: 2026-12-25 19:48:00 +0800
categories: [技术教程]
tags: [微信小程序, 组件]
---

这是「微信小程序开发教程系列」卷二第 1 篇。页面复杂之后要拆组件。小程序组件与 Vue 组件思路相近，但通信 API 各有名字。

## 创建组件

```text
components/
└── like-button/
    ├── index.js
    ├── index.json    # { "component": true }
    ├── index.wxml
    └── index.wxss
```

```json
{ "component": true, "usingComponents": {} }
```

```js
// components/like-button/index.js
Component({
  properties: {
    liked: { type: Boolean, value: false },
    count: { type: Number, value: 0 }
  },
  data: { pressed: false },
  methods: {
    onTap() {
      this.triggerEvent('toggle', { liked: !this.data.liked })
    }
  }
})
```

```xml
<!-- components/like-button/index.wxml -->
{% raw %}
<button bindtap="onTap">{{liked ? '已赞' : '点赞'}} · {{count}}</button>
{% endraw %}
```

在页面 `.json` 中声明使用：

```json
{ "usingComponents": { "like-button": "/components/like-button/index" } }
```

```xml
<like-button liked="{{isLiked}}" count="{{likes}}" bind:toggle="onToggle" />
```

## 通信方式对照

| 方向 | Vue | 小程序 |
| --- | --- | --- |
| 父 → 子 | `props` | `properties` |
| 子 → 父 | `emits` | `this.triggerEvent('name', detail)` |
| 监听子事件 | `@name` | `bind:name` / `catch:name` |
| 内容分发 | `<slot>` | `<slot>` |
| 跨层共享 | provide/inject 或 Pinia | 全局状态或 behaviors |

对比[组件通信]({{ '/posts/vue-components/' | relative_url }})与[插槽]({{ '/posts/vue-composables/' | relative_url }})，概念迁移成本很低。

### triggerEvent 细节

```js
this.triggerEvent('change', { value: 42 }, { bubbles: true, composed: true })
```

| 参数 | 含义 |
| --- | --- |
| 事件名 | 父级用 `bind:change` 监听 |
| `detail` | `event.detail` 拿到的数据 |
| `options` | `bubbles`（冒泡）、`composed`（跨组件边界）、`capturePhase` |

## 插槽

```xml
<!-- 组件内 -->
<view class="card">
  <slot name="header"></slot>
  <slot></slot>
</view>
```

```xml
<!-- 页面使用 -->
<my-card>
  <view slot="header">标题</view>
  <text>正文</text>
</my-card>
```

小程序**不支持 Vue 作用域插槽**（子组件把数据回传给父级插槽模板）；需要定制渲染时改用 `properties` 传入配置或拆更细的组件。

## behaviors：逻辑复用

```js
// behaviors/analytics.js
module.exports = Behavior({
  methods: {
    track(event) {
      // 统一埋点逻辑
    }
  }
})

// 组件里
Component({
  behaviors: [require('../../behaviors/analytics')],
  methods: {
    onTap() { this.track('like_tap') }
  }
})
```

类似[ Vue 组合式函数]({{ '/posts/vue-composables/' | relative_url }})的定位，但 behavior 是**混入式**的，命名冲突与来源不如 Composable 清晰；复杂逻辑可结合外部 JS 模块（纯函数）组织。

## 组件样式隔离

```json
{ "component": true, "styleIsolation": "isolated" }
```

| 取值 | 说明 |
| --- | --- |
| `isolated`（默认） | 组件内外样式互不影响 |
| `apply-shared` | 页面样式可影响组件，组件不影响页面 |
| `shared` | 双向影响 |

**默认隔离**与[ Vue scoped 样式]({{ '/posts/vue-getting-started/' | relative_url }})思路一致，避免样式泄漏。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [数据驱动与 setData]({{ '/posts/wmp-setdata/' | relative_url }}) |
| 卷二 · 本篇 | 自定义组件与通信 |
| 卷二 · 下一篇 | [本地存储与全局状态]({{ '/posts/wmp-state/' | relative_url }}) |
| 相关 | [Vue 组件通信]({{ '/posts/vue-components/' | relative_url }}) · [插槽与 Composables]({{ '/posts/vue-composables/' | relative_url }}) |
| 总览 | [微信小程序开发学习路线总览]({{ '/posts/wechat-mp-roadmap/' | relative_url }}) |
| 导航页 | [微信小程序系列]({{ '/wechat-miniprogram/' | relative_url }}) |

## 踩坑与最佳实践

**组件 `.json` 忘写 `"component": true`**。组件无法正常渲染。

**页面 `.json` 忘声明 `usingComponents`**。标签被当原生组件处理。

**子组件直接改 `properties`**。用 `triggerEvent` 通知父级修改。

**指望作用域插槽**。小程序不支持，改传配置或拆组件。

**所有样式都设 `shared`**。破坏隔离，按需调整。

## 小结

- 组件四件套 + `"component": true` + 页面 `usingComponents` 注册
- `properties` 向下传、`triggerEvent` 向上发、`bind:` 监听，与 Vue props/emits 对应
- 支持默认与具名插槽，无作用域插槽；`behaviors` 复用逻辑
- 样式默认 `isolated` 隔离

下一篇讲本地存储与跨页全局状态。

想深入的话，从这几个地方入手：

- [Vue 组件通信]({{ '/posts/vue-components/' | relative_url }})
- [本地存储与全局状态]({{ '/posts/wmp-state/' | relative_url }})
