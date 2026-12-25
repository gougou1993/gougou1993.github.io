---
title: WXML 与 WXSS：模板与样式差异
date: 2026-12-25 19:48:00 +0800
categories: [技术教程]
tags: [微信小程序, WXML, WXSS]
---

这是「微信小程序开发教程系列」卷一第 2 篇。WXML 像 HTML 但不是 HTML，WXSS 像 CSS 但不是完整 CSS。把差异一次理清，能少踩很多"照 Web 写却不生效"的坑。

## WXML：数据绑定的模板语言

```xml
{% raw %}
<!-- 文本插值 -->
<view>{{title}}</view>
<view>{{count + 1}}</view>

<!-- 属性绑定 -->
<image src="{{avatarUrl}}" mode="aspectFill"></image>

<!-- 条件渲染 -->
<view wx:if="{{score >= 90}}">优秀</view>
<view wx:elif="{{score >= 60}}">及格</view>
<view wx:else>待提高</view>

<!-- 隐藏（等价 CSS display:none） -->
<view hidden="{{!isOpen}}">展开内容</view>

<!-- 列表渲染 -->
<view wx:for="{{items}}" wx:key="id">{{item.name}}</view>
{% endraw %}
```

| Vue | WXML |
| --- | --- |
| 双花括号插值 | 双花括号插值（语法一致） |
| `:src` | `src="{{url}}"`（属性里也用双花括号） |
| `v-if` / `v-else-if` / `v-else` | `wx:if` / `wx:elif` / `wx:else` |
| `v-show` | `hidden` |
| `v-for` + `:key` | `wx:for` + `wx:key` |

参照[模板语法与指令]({{ '/posts/vue-templates/' | relative_url }})对照记忆会很快。

### 列表渲染的细节

```xml
{% raw %}
<view wx:for="{{posts}}" wx:for-item="post" wx:for-index="idx" wx:key="_id">
  {{idx}}: {{post.title}}
</view>
{% endraw %}
```

- 默认变量名 `item`、下标 `index`，可用 `wx:for-item` / `wx:for-index` 改名
- **`wx:key` 应填稳定唯一字段**（如业务 id），不要省，也不要用下标；和 Vue 的 `:key` 同理
- 直接遍历字符串/数字时，`wx:key="*this"` 表示用元素自身

### 事件绑定

```xml
<view bindtap="onTap">点击</view>
<view catchtap="onInnerTap">阻止冒泡</view>
<input bindinput="onInput" data-field="title" />
```

| 写法 | 含义 |
| --- | --- |
| `bindtap` | 绑定点击，事件冒泡 |
| `catchtap` | 绑定点击并阻止冒泡 |
| `bindinput` | 输入变化 |
| `data-*` | 通过 `event.currentTarget.dataset` 读取 |

[HTML 事件机制]({{ '/posts/javascript-dom-events/' | relative_url }})里冒泡的概念在这里同样成立，只是属性名换成了 `bind` / `catch`。

### 没有完整 HTML 标签

WXML 只支持小程序组件标签：`<view>`（块级容器）、`<text>`（文本）、`<image>`、`<input>`、`<scroll-view>`、`<button>` 等。**不能写 `<div>`、`<span>`、`<a>`、`<table>`**，也没有 `innerHTML`。

## WXSS：带 rpx 的样式表

```css
.container {
  padding: 32rpx;
  background: #f8fafc;
}
.title {
  font-size: 36rpx;
  font-weight: 600;
}
```

基于[ CSS 盒模型]({{ '/posts/css-box-model/' | relative_url }})与[响应式]({{ '/posts/css-responsive/' | relative_url }})，WXSS 与之主要差异：

| 差异 | 说明 |
| --- | --- |
| `rpx` 单位 | 以 750rpx 为设计基准宽度，按屏幕宽度自适应；iPhone 6 上 1rpx ≈ 0.5px |
| 选择器 | 支持类、id、元素、后代、伪类，**不支持部分复杂 CSS 选择器** |
| `@import` | 支持导入其他 wxss，便于拆分公共样式 |
| 全局/局部 | `app.wxss` 全局，页面 `.wxss` 只作用于本页面 |
| 无 `window`/`document` 样式 | 不支持 CSS 变量的部分高级用法需确认基础库版本 |

### rpx 怎么选

```text
设计稿 750px 宽 → 1px 设计稿 = 1rpx
需要固定不随屏幕缩放的细边框 → 仍可用 px（如 1px solid）
字号建议用 rpx 或 px 按可读性定，别一味缩放
```

大屏平板上 rpx 会放大，必要时用[媒体查询]({{ '/posts/css-responsive/' | relative_url }})或 `px` 限制。

## 模板与样式的组织建议

```text
styles/
├── variables.wxss   # 公共色值与间距（若基础库支持 CSS 变量）
└── common.wxss      # 通用布局类
```

- 公共样式放 `app.wxss` 或 `@import` 引入
- 页面独有样式写页面 `.wxss`，避免全局污染
- 组件样式默认隔离（见[自定义组件]({{ '/posts/wmp-components/' | relative_url }})）

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [微信小程序入门]({{ '/posts/wmp-getting-started/' | relative_url }}) |
| 卷一 · 本篇 | WXML 与 WXSS：模板与样式差异 |
| 卷一 · 下一篇 | [页面生命周期与路由]({{ '/posts/wmp-lifecycle-routing/' | relative_url }}) |
| 相关 | [Vue 模板语法]({{ '/posts/vue-templates/' | relative_url }}) · [CSS 响应式]({{ '/posts/css-responsive/' | relative_url }}) |
| 总览 | [微信小程序开发学习路线总览]({{ '/posts/wechat-mp-roadmap/' | relative_url }}) |
| 导航页 | [微信小程序系列]({{ '/wechat-miniprogram/' | relative_url }}) |

## 踩坑与最佳实践

**照搬 HTML 标签**（`<div>` / `<a>`）。用 `<view>` / `<text>` / `<navigator>`。

**`wx:for` 不写 `wx:key`**。列表更新时状态错位，用稳定 id。

**用 `bindtap` 却想阻止冒泡**。用 `catchtap`。

**所有尺寸都用 rpx**。细边框、需固定尺寸的元素可用 px。

**`wx:if` 与 `hidden` 混用**。频繁切换用 `hidden`，条件很少成立用 `wx:if`。

## 小结

- WXML 用双花括号插值、`wx:if`/`wx:for`、`bindtap`/`catchtap`，只有小程序组件标签
- `wx:key` 必填且用稳定 id；`bind` 冒泡、`catch` 阻断
- WXSS 基于 CSS，新增 `rpx` 自适应单位（750rpx 基准），选择器支持有限
- 公共样式放 `app.wxss`，页面样式局部生效

下一篇讲页面生命周期与栈式路由。

想深入的话，从这几个地方入手：

- [Vue 模板语法与指令]({{ '/posts/vue-templates/' | relative_url }})
- [页面生命周期与路由]({{ '/posts/wmp-lifecycle-routing/' | relative_url }})
