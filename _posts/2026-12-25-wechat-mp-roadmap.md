---
title: 微信小程序开发学习路线总览
date: 2026-12-25 19:48:00 +0800
categories: [技术教程]
tags: [微信小程序, 学习路线]
---

这是「微信小程序开发教程系列」的总入口。博客之前完成了 [HTML]({{ '/html/' | relative_url }})、[CSS]({{ '/css/' | relative_url }})、[JavaScript]({{ '/js/' | relative_url }}) 与 [Vue.js]({{ '/vue/' | relative_url }})，这套系列补上**移动端原生平台**这一层，以原生小程序开发为主线（不绑定跨端框架）。

## 小程序和 Web 到底差在哪

| 维度 | Web 页面 | 微信小程序 |
| --- | --- | --- |
| 运行环境 | 浏览器单线程 + DOM | 逻辑层与渲染层**双线程** |
| 模板 | HTML | WXML（子集，无完整 DOM） |
| 样式 | CSS | WXSS（含 `rpx` 自适应单位） |
| 数据更新 | 直接操作 DOM 或框架接管 | `setData` 跨线程传数据 |
| 路由 | History / Hash | 栈式页面栈（`navigateTo` 等） |
| 网络 | Fetch，CORS 限制 | `wx.request`，**域名白名单** |
| 分发 | URL 访问 | 微信审核、体验版/正式版 |

和 [Vue]({{ '/posts/vue-reactivity/' | relative_url }})相似的是"数据驱动视图"；不同的是**逻辑层与渲染层分离，数据要靠 `setData` 序列化传输**，这也是小程序性能优化的核心切入点。

## 与已有系列的关系

| 已有文章 | 本系列怎么用 |
| --- | --- |
| [HTML 基础]({{ '/posts/html-basics/' | relative_url }}) · [表单]({{ '/posts/html-forms/' | relative_url }}) | WXML 与表单组件的对照基础 |
| [CSS 盒模型]({{ '/posts/css-box-model/' | relative_url }}) · [响应式]({{ '/posts/css-responsive/' | relative_url }}) | WXSS 与 rpx 的参照 |
| [JavaScript 基础]({{ '/posts/javascript-basics/' | relative_url }}) · [Fetch]({{ '/posts/javascript-fetch-cors/' | relative_url }}) | 逻辑层语法与网络对照 |
| [Vue 响应式]({{ '/posts/vue-reactivity/' | relative_url }}) | 数据驱动心智模型 |

## 学习路线

```text
卷一 · 基础与页面：项目结构 → WXML/WXSS → 生命周期与路由 → setData
        ↓
卷二 · 组件、状态与网络：自定义组件 → 存储与全局状态 → 网络与登录 → 表单反馈
        ↓
卷三 · 能力、性能与发布：设备能力 → 性能与分包 → 调试测试 → 审核发布
```

## 篇目导航

侧栏 [微信小程序系列]({{ '/wechat-miniprogram/' | relative_url }}) 有完整目录。

### 卷一 · 基础与页面

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [微信小程序入门：注册、DevTools 与项目结构]({{ '/posts/wmp-getting-started/' | relative_url }}) | 已发布 |
| 2 | [WXML 与 WXSS：模板与样式差异]({{ '/posts/wmp-wxml-wxss/' | relative_url }}) | 已发布 |
| 3 | [页面生命周期与路由]({{ '/posts/wmp-lifecycle-routing/' | relative_url }}) | 已发布 |
| 4 | [数据驱动与 setData]({{ '/posts/wmp-setdata/' | relative_url }}) | 已发布 |

### 卷二 · 组件、状态与网络

5. [自定义组件与通信]({{ '/posts/wmp-components/' | relative_url }})
6. [本地存储与全局状态]({{ '/posts/wmp-state/' | relative_url }})
7. [网络请求与登录体系]({{ '/posts/wmp-network/' | relative_url }})
8. [表单、校验与交互反馈]({{ '/posts/wmp-forms/' | relative_url }})

### 卷三 · 能力、性能与发布

9. [设备与平台能力]({{ '/posts/wmp-capabilities/' | relative_url }})
10. [性能优化与分包]({{ '/posts/wmp-performance/' | relative_url }})
11. [测试、调试与质量门禁]({{ '/posts/wmp-testing/' | relative_url }})
12. [审核、发布与版本运营]({{ '/posts/wmp-release/' | relative_url }})

## 怎么读

- **按顺序读卷一**：先建立"双线程 + setData"的小程序心智模型
- **做业务读卷二**：组件、状态、网络与登录
- **要上线读卷三**：能力权限、性能与审核

## 小结

小程序开发的核心不是把 Web 代码搬过来，而是**理解双线程模型、遵守平台约束、把 setData 与包体积当一等公民**。

想马上开始，从[第一篇]({{ '/posts/wmp-getting-started/' | relative_url }})读起。

> 一句提醒：小程序没有完整 DOM，也没有随意外发的网络请求——平台边界比 Web 硬，但换来了一致的移动端体验与分发能力。
