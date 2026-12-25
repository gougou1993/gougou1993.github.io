---
title: 页面生命周期与路由
date: 2026-12-25 19:48:00 +0800
categories: [技术教程]
tags: [微信小程序, 生命周期, 路由]
---

这是「微信小程序开发教程系列」卷一第 3 篇。小程序是**栈式页面导航**，页面有明确的创建、显示、隐藏与卸载时机。理解生命周期，才能把初始化、刷新与清理放对地方。

## 页面生命周期

```js
Page({
  data: {},
  onLoad(options) {
    // 页面创建时一次，options 含路由参数
  },
  onShow() {
    // 每次显示（首次 + 从后台/其他页返回）
  },
  onReady() {
    // 首次渲染完成，一次
  },
  onHide() {
    // 页面隐藏（跳转其他页、切后台）
  },
  onUnload() {
    // 页面被销毁（redirectTo / navigateBack）
  },
  onPullDownRefresh() {
    // 下拉刷新（需在 json 开启 enablePullDownRefresh）
  },
  onReachBottom() {
    // 触底，适合加载更多
  }
})
```

| 钩子 | 触发时机 | 典型用途 |
| --- | --- | --- |
| `onLoad` | 创建，一次 | 解析参数、拉初始数据 |
| `onShow` | 每次显示 | 刷新实时数据（如返回列表页） |
| `onReady` | 首次渲染完 | 操作节点/画布 |
| `onHide` | 隐藏 | 暂停计时器、音视频 |
| `onUnload` | 销毁 | 清理监听、取消请求 |

对比[ Vue 生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }})：`onLoad` 近似 `onMounted`，但小程序的 `onShow` 会在**每次返回时再次触发**，这是最容易忽略的差异。

### 应用级生命周期

```js
// app.js
App({
  onLaunch() { /* 小程序启动，一次 */ },
  onShow() { /* 进入前台 */ },
  onHide() { /* 退到后台 */ },
  globalData: { userInfo: null }
})
```

## 栈式路由

小程序维护一个**页面栈**（最多 10 层）：

| API | 行为 | 栈变化 |
| --- | --- | --- |
| `wx.navigateTo` | 保留当前页，跳新页 | 入栈 |
| `wx.redirectTo` | 关闭当前页，跳新页 | 替换 |
| `wx.navigateBack` | 返回上一页（可 `delta`） | 出栈 |
| `wx.switchTab` | 跳 tabBar 页，清非 tab 栈 | 清空 |
| `wx.reLaunch` | 关闭所有页，重开 | 重置 |

```js
wx.navigateTo({
  url: '/pages/detail/detail?id=42&from=list'
})
```

```js
// pages/detail/detail.js
onLoad(options) {
  console.log(options.id, options.from)   // '42', 'list'
}
```

和[ Vue Router]({{ '/posts/vue-router/' | relative_url }})的 `push`/`replace` 对照，但小程序有明确的"页面栈"概念：

- 详情页用 `navigateTo`，返回时列表状态仍在
- 登录页、支付结果页用 `redirectTo`，避免用户返回重复操作
- `tabBar` 页面**只能用 `switchTab` 跳转**，`navigateTo` 会失败

## 页面传参的三种方式

```text
1. URL query：适合少量简单值（id、来源）
2. App.globalData / 全局 Store：适合跨页共享状态（卷二第 6 篇）
3. 事件通道 / 页面实例：适合返回时回传数据
```

返回时回传数据常用 `getCurrentPages()`：

```js
// 详情页
const pages = getCurrentPages()
const prev = pages[pages.length - 2]
prev.setData({ refreshed: true })
wx.navigateBack()
```

更规范的跨页通信放到全局状态（见[本地存储与全局状态]({{ '/posts/wmp-state/' | relative_url }})）。

## 页面配置

```json
// pages/index/index.json
{
  "navigationBarTitleText": "首页",
  "enablePullDownRefresh": true,
  "usingComponents": {}
}
```

页面 `.json` 覆盖 `app.json` 的 `window` 配置，并声明本页使用的自定义组件。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [WXML 与 WXSS]({{ '/posts/wmp-wxml-wxss/' | relative_url }}) |
| 卷一 · 本篇 | 页面生命周期与路由 |
| 卷一 · 下一篇 | [数据驱动与 setData]({{ '/posts/wmp-setdata/' | relative_url }}) |
| 相关 | [Vue 生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }}) · [Vue Router]({{ '/posts/vue-router/' | relative_url }}) |
| 总览 | [微信小程序开发学习路线总览]({{ '/posts/wechat-mp-roadmap/' | relative_url }}) |
| 导航页 | [微信小程序系列]({{ '/wechat-miniprogram/' | relative_url }}) |

## 踩坑与最佳实践

**初始化写在 `onShow`**。每次返回都重跑，重复拉数据；初始化放 `onLoad`，需实时刷新的放 `onShow`。

**`onHide` 里不清计时器**。切后台或跳转后仍在跑，放 `onHide` / `onUnload` 清理。

**用 `navigateTo` 跳 tabBar 页**。会失败，用 `switchTab`。

**页面栈超过 10 层**。深层跳转用 `redirectTo` 或 `reLaunch`。

**URL 传大对象或敏感信息**。URL 长度有限且会留痕，复杂数据放全局状态。

## 小结

- 页面生命周期：`onLoad`（一次初始化）→ `onShow`（每次显示）→ `onReady` → `onHide` → `onUnload`
- 路由是栈式：`navigateTo` 入栈、`redirectTo` 替换、`navigateBack` 出栈、`switchTab` 切 tab、`reLaunch` 重置
- 传参按场景选 URL query、`globalData` 或返回回传
- `onShow` 重复触发与 tabBar 只能用 `switchTab` 是最常见的两个坑

下一篇讲 `setData`——数据怎么高效跨线程更新。

想深入的话，从这几个地方入手：

- [Vue 侦听与生命周期]({{ '/posts/vue-watch-lifecycle/' | relative_url }})
- [数据驱动与 setData]({{ '/posts/wmp-setdata/' | relative_url }})
