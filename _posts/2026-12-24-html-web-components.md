---
title: 模板与 Web Components 入门
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, Web Components, 模板]
---

这是「HTML 教程系列」卷三第 3 篇。HTML 不只是静态文档，也提供了原生复用机制：`<template>`、`<slot>`、Custom Elements 与 Shadow DOM。它们构成 **Web Components**——浏览器原生、跨框架通用的组件标准。

## template：惰性模板

```html
<template id="card-tpl">
  <article class="card">
    <h2 class="card__title"></h2>
    <p class="card__body"></p>
  </article>
</template>
```

`<template>` 里的内容**不会被渲染**，也不加载里面的图片/脚本，直到 JS 克隆插入文档：

```js
const tpl = document.querySelector('#card-tpl')
const node = tpl.content.cloneNode(true)
node.querySelector('.card__title').textContent = '标题'
node.querySelector('.card__body').textContent = '内容'
document.querySelector('#list').append(node)
```

适合列表渲染、批量生成结构。对比直接拼 HTML 字符串：模板更安全（不拼用户输入，避免 XSS）、更好维护。

## Custom Elements：自定义标签

```js
class UserBadge extends HTMLElement {
  connectedCallback() {
    this.textContent = `👤 ${this.getAttribute('name') || '匿名'}`
  }
}
customElements.define('user-badge', UserBadge)
```

```html
<user-badge name="Ada"></user-badge>
```

规则：

- 标签名**必须含连字符**（`user-badge`），避免与标准元素冲突
- 类名通常用 PascalCase，注册用 kebab-case
- `connectedCallback` 在元素插入 DOM 时调用；还有 `disconnectedCallback`、`attributeChangedCallback`

## Shadow DOM：样式与结构隔离

```js
class BadgeBox extends HTMLElement {
  connectedCallback() {
    const shadow = this.attachShadow({ mode: 'open' })
    shadow.innerHTML = `
      <style> span { color: #2563eb; font-weight: 600; } </style>
      <span><slot></slot></span>
    `
  }
}
customElements.define('badge-box', BadgeBox)
```

```html
<badge-box>重要提示</badge-box>
```

Shadow DOM 让组件内部的 DOM 与 CSS **不泄漏到外部，也不被外部污染**：

| mode | 说明 |
| --- | --- |
| `open` | 外部可通过 `element.shadowRoot` 访问 |
| `closed` | 外部不可访问，封装更强 |

`<slot>` 是内容投射口：调用方写在 `<badge-box>...</badge-box>` 里的内容会插进 `<slot>` 位置。具名插槽 `<slot name="title">` 配合 `slot="title"` 可有多个出口。

## 完整最小示例

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head><meta charset="utf-8"><title>Web Components 示例</title></head>
<body>
  <template id="row-tpl">
    <li><strong></strong> — <span></span></li>
  </template>

  <user-badge name="Ada"></user-badge>
  <badge-box>组件化样式隔离</badge-box>

  <ul id="list"></ul>

  <script>
    class UserBadge extends HTMLElement {
      connectedCallback() {
        this.textContent = `👤 ${this.getAttribute('name') || '匿名'}`
      }
    }
    customElements.define('user-badge', UserBadge)

    class BadgeBox extends HTMLElement {
      connectedCallback() {
        const shadow = this.attachShadow({ mode: 'open' })
        shadow.innerHTML = `<style>span{color:#2563eb;font-weight:600}</style><span><slot></slot></span>`
      }
    }
    customElements.define('badge-box', BadgeBox)

    const tpl = document.querySelector('#row-tpl')
    const data = [['JavaScript', '行为层'], ['CSS', '表现层'], ['HTML', '结构层']]
    for (const [name, role] of data) {
      const node = tpl.content.cloneNode(true)
      node.querySelector('strong').textContent = name
      node.querySelector('span').textContent = role
      document.querySelector('#list').append(node)
    }
  </script>
</body>
</html>
```

存成 `web-components.html` 打开，看自定义标签、slot 与模板克隆的效果。

## 与框架组件的关系

| | Web Components | React / Vue 组件 |
| --- | --- | --- |
| 标准 | 浏览器原生 | 框架专有 |
| 跨框架复用 | 直接可用 | 需适配 |
| 样式隔离 | Shadow DOM 原生 | CSS Modules / Scoped CSS |
| 开发体验 | 原生 API 较底层 | 生态成熟、工具丰富 |

**Web Components 特别适合"跨技术栈共享组件"**（如设计系统、嵌入小部件）；单框架应用里用框架组件通常开发效率更高。两者不是替代关系，很多框架也支持输出 Web Components。

## 什么时候不用

- 只是复用一段静态结构：用 `<template>` 或服务端模板（如 Jekyll include）就够
- 简单交互：原生 `details`/`dialog` 更省事（见[原生交互元素]({{ '/posts/html-native-interactive/' | relative_url }})）
- 单框架项目且不需要跨栈共享：直接用框架的组件模型

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [结构化数据与社交分享]({{ '/posts/html-structured-data/' | relative_url }}) |
| 卷三 · 本篇 | 模板与 Web Components 入门 |
| 卷三 · 下一篇 | [脚本与资源加载]({{ '/posts/html-resource-loading/' | relative_url }}) |
| 相关 | [浏览器运行环境与事件机制]({{ '/posts/javascript-dom-events/' | relative_url }}) · [CSS Modules]({{ '/posts/css-architecture/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**自定义标签名不含连字符**。`customElements.define` 会抛错。

**用 innerHTML 拼用户输入**。XSS 风险，用 `textContent` 或模板克隆后赋值。

**重复 `customElements.define` 同名标签**。抛错，注册前检查或确保脚本只执行一次。

**以为 Shadow DOM 样式完全隔绝全局**。字体、颜色继承仍会穿透；用 `:host` 定义组件自身样式。

**简单需求就上 Web Components**。`details`、`<template>` 或框架组件可能更合适。

## 小结

- `<template>` 惰性保存结构，JS 通过 `cloneNode(true)` 实例化
- Custom Elements 用 `customElements.define()` 注册含连字符的自定义标签
- Shadow DOM 提供原生样式与结构隔离，`<slot>` 投射调用方内容
- 适合跨框架复用组件；单框架项目优先用框架组件模型
- 渲染用户数据用 `textContent`，别拼 `innerHTML`

下一篇讲 `<script>` 与资源加载：怎么让页面又快又安全地跑起来。

想深入的话，从这几个地方入手：

- [MDN：Web Components](https://developer.mozilla.org/zh-CN/docs/Web/API/Web_components)
- [MDN：template 元素](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/template)
- [webcomponents.org](https://www.webcomponents.org/introduction)
