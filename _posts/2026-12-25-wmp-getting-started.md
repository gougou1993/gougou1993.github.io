---
title: 微信小程序入门：注册、DevTools 与项目结构
date: 2026-12-25 19:48:00 +0800
categories: [技术教程]
tags: [微信小程序, 入门]
---

这是「微信小程序开发教程系列」卷一第 1 篇。从注册账号、安装开发者工具到跑起第一个页面，顺便把"小程序和 Web 差在哪"说清楚。

## 准备工作

```text
1. 在微信公众平台注册小程序账号，拿到 AppID
   （个人可注册，部分能力如支付需要企业主体）
2. 下载安装「微信开发者工具」
3. 新建项目：填入 AppID，选择「不使用云服务」或 JavaScript 基础模板
```

AppID 在对话和代码里用 `your-appid` 占位，不写真实凭据。

## 项目结构

```text
my-miniprogram/
├── app.js           # 全局逻辑（App 实例）
├── app.json         # 全局配置：页面注册、窗口、tabBar
├── app.wxss         # 全局样式
├── pages/
│   └── index/
│       ├── index.js     # 页面逻辑（Page）
│       ├── index.json   # 页面配置（可选）
│       ├── index.wxml   # 页面模板
│       └── index.wxss   # 页面样式
└── project.config.json  # 开发者工具项目配置
```

**页面四件套**（`.js` / `.json` / `.wxml` / `.wxss`）是小程序的基本组织单位，和 Vue 的 SFC 把三块收在一个文件里不同（见[ Vue 3 入门]({{ '/posts/vue-getting-started/' | relative_url }})）。

## 全局配置 app.json

```json
{
  "pages": ["pages/index/index", "pages/about/about"],
  "window": {
    "navigationBarTitleText": "我的小程序",
    "navigationBarBackgroundColor": "#ffffff"
  },
  "tabBar": {
    "list": [
      { "pagePath": "pages/index/index", "text": "首页" },
      { "pagePath": "pages/about/about", "text": "关于" }
    ]
  }
}
```

**所有页面必须在 `pages` 中注册**，新增页面不写进 `app.json` 就无法访问。tabBar 的页面也必须在 `pages` 里。

## 第一个页面

```js
// pages/index/index.js
Page({
  data: { greeting: '你好，小程序' },
  onTap() {
    this.setData({ greeting: '点击生效了' })
  }
})
```

```xml
<!-- pages/index/index.wxml -->
<view class="container" bindtap="onTap">
  <text>{{greeting}}</text>
</view>
```

```css
/* pages/index/index.wxss */
.container { padding: 32rpx; }
```

对比[ Vue 模板]({{ '/posts/vue-templates/' | relative_url }})：都是声明式数据绑定，但小程序用 `bindtap` 而非 `@click`，用 `this.setData` 而非直接改响应式变量。

## 双线程模型：最该先懂的机制

```text
逻辑层（AppService / JS）  ←→  渲染层（WebView / WXML+WXSS）
         ↑ setData 序列化传输 ↓
```

- 逻辑层跑 JS，不能直接操作 DOM
- 渲染层负责界面，通过 `setData` 接收数据变化
- 因此**没有 `document`、没有 `window` 的完整浏览器环境**，[ DOM 事件]({{ '/posts/javascript-dom-events/' | relative_url }})那套原生 API 不适用

理解这一点，后面 `setData` 性能、页面生命周期、组件通信都顺理成章。

## 与 Web 开发对照

| Web | 小程序 |
| --- | --- |
| `index.html` + `main.js` | `app.json` + `app.js` + 页面四件套 |
| `document.querySelector` | 数据绑定 + `selectComponent` |
| `addEventListener('click')` | `bindtap` / `catchtap` |
| `fetch()` | `wx.request()`（域名白名单） |
| localStorage | `wx.setStorageSync` 等 |

## 检查清单

```markdown
- [ ] DevTools 导入项目，模拟器能看到「你好，小程序」
- [ ] 点击文本变成「点击生效了」
- [ ] 在 app.json 新增一个页面并成功跳转
- [ ] 理解逻辑层/渲染层分离，知道为何不能直接操作 DOM
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 本篇 | 微信小程序入门：注册、DevTools 与项目结构 |
| 卷一 · 后续 | [WXML 与 WXSS]({{ '/posts/wmp-wxml-wxss/' | relative_url }}) · [生命周期与路由]({{ '/posts/wmp-lifecycle-routing/' | relative_url }}) |
| 总览 | [微信小程序开发学习路线总览]({{ '/posts/wechat-mp-roadmap/' | relative_url }}) |
| 导航页 | [微信小程序系列]({{ '/wechat-miniprogram/' | relative_url }}) |

## 踩坑与最佳实践

**新建页面忘了在 `app.json` 注册**。页面无法访问。

**在小程序里用 `document` / `window`**。双线程环境没有完整 DOM。

**直接改 `this.data.x` 就指望视图更新**。必须 `this.setData`。

**把真实 AppID 或密钥写进代码**。用占位符与环境变量管理。

**tabBar 页面路径写错**。必须与 `pages` 中的路径完全一致。

## 小结

- 注册拿 AppID，用微信开发者工具创建项目
- `app.json` 注册全局配置与所有页面，页面由 `.js/.json/.wxml/.wxss` 四件套组成
- **逻辑层与渲染层双线程分离**是小程序最核心的机制，数据靠 `setData` 传递
- 与 Web 的 DOM、事件、网络、存储 API 都有对应关系，但不能直接照搬

下一篇细看 WXML 与 WXSS 的模板和样式差异。

想深入的话，从这几个地方入手：

- [微信小程序开发学习路线总览]({{ '/posts/wechat-mp-roadmap/' | relative_url }})
- [Vue 3 入门]({{ '/posts/vue-getting-started/' | relative_url }})
