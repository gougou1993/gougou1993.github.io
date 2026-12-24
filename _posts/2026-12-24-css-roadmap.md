---
title: CSS 学习路线总览
date: 2026-12-24 14:19:00 +0800
categories: [技术教程]
tags: [CSS, 学习路线]
---

这是「CSS 教程系列」的总入口。博客之前完成了 [JavaScript 教程系列]({{ '/js/' | relative_url }})，覆盖了 DOM、事件、异步与工程化，但负责页面表现的 CSS 还没系统讲过。这篇把学习路径铺开，方便按顺序读或按需查。

## 为什么系统学 CSS

CSS 看起来简单——写几条声明，页面就变样了。但真正遇到"为什么这个样式不生效""为什么居中写不对""为什么动画掉帧"时，往往要回到底层机制：

- **层叠与优先级**：多条规则同时命中时谁赢
- **盒模型**：元素尺寸到底怎么算，margin 为什么会折叠
- **布局系统**：文档流、Flexbox、Grid 各自的适用场景
- **层叠上下文**：`z-index` 为什么有时怎么调都没用
- **合成与重排**：哪些属性动画流畅，哪些会卡

零散抄样式能解决一时问题，理解机制才能自己推导出答案。

## 学习路线

```text
卷一 · 基础机制：层叠 → 选择器 → 盒模型 → 颜色与单位 → 排版
        ↓
卷二 · 布局（重点）：文档流 → Flexbox → Grid → 定位 → 响应式
        ↓
卷三 · 视觉与动效：背景渐变 → 阴影圆角 → 过渡动画 → transform
        ↓
卷四 · 现代与工程：容器查询 → CSS 架构 → Sass/Tailwind → 性能调试
```

卷一和卷二是地基，卷三做表现，卷四进入工程化。建议按顺序读卷一、卷二，其余按需查。

## 篇目导航

侧栏 [CSS 系列]({{ '/css/' | relative_url }}) 有完整目录。

### 卷一 · 基础与核心概念

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [CSS 入门：层叠、继承与样式来源]({{ '/posts/css-cascade/' | relative_url }}) | 已发布 |
| 2 | [选择器与优先级]({{ '/posts/css-selectors/' | relative_url }}) | 已发布 |
| 3 | [盒模型与尺寸]({{ '/posts/css-box-model/' | relative_url }}) | 已发布 |
| 4 | [颜色、单位与自定义属性]({{ '/posts/css-colors-units/' | relative_url }}) | 已发布 |
| 5 | [排版与字体]({{ '/posts/css-typography/' | relative_url }}) | 已发布 |

### 卷二 · 布局

6. [文档流与 display]({{ '/posts/css-document-flow/' | relative_url }})
7. [Flexbox 布局]({{ '/posts/css-flexbox/' | relative_url }})
8. [Grid 布局]({{ '/posts/css-grid/' | relative_url }})
9. [定位与层叠上下文]({{ '/posts/css-positioning/' | relative_url }})
10. [响应式设计与媒体查询]({{ '/posts/css-responsive/' | relative_url }})

### 卷三 · 视觉与动效

11. [背景、渐变与遮罩]({{ '/posts/css-backgrounds/' | relative_url }})
12. [圆角、阴影与边框]({{ '/posts/css-shadows/' | relative_url }})
13. [过渡与关键帧动画]({{ '/posts/css-transitions/' | relative_url }})
14. [transform 与合成层]({{ '/posts/css-transform/' | relative_url }})

### 卷四 · 现代 CSS 与工程

15. [现代选择器与容器查询]({{ '/posts/css-modern/' | relative_url }})
16. [CSS 架构与命名]({{ '/posts/css-architecture/' | relative_url }})
17. [预处理器与 Tailwind]({{ '/posts/css-preprocessors/' | relative_url }})
18. [CSS 性能与调试实践]({{ '/posts/css-performance/' | relative_url }})

## 怎么学这套教程

- **每篇都能直接跑**：示例是完整 HTML + CSS，存成 `.html` 用浏览器打开即可
- **边改边看**：CSS 的反馈是即时的，改一个值刷新一次，比死记属性有用
- **打开 DevTools**：看计算样式、盒模型、布局高亮（卷四会系统讲调试）
- **配合 JS 系列**：[浏览器运行环境与事件机制]({{ '/posts/javascript-dom-events/' | relative_url }})讲了 DOM 树，DOM 是 CSS 选择器的作用对象

## 和其他系列的关系

| 已有系列 | 关联 |
| --- | --- |
| [JavaScript 系列]({{ '/js/' | relative_url }}) | DOM 是 CSS 的目标，JS 可动态改样式；[Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }})处理 CSS |
| [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) | 主题样式与 Client UI 槽位的基础 |
| [GitHub Pages]({{ '/posts/github-pages-tutorial/' | relative_url }}) | 站点样式最终部署到 Pages |

本站用的 Chirpy 主题本身就是一份真实案例：Sass 源码、CSS 变量、响应式断点、深浅色切换，卷二与卷四会拿它对照。

## 小结

CSS 的核心不是背属性，而是理解**浏览器如何把规则应用到 DOM、如何计算尺寸与布局、如何把像素画到屏幕上**。

想马上动手，从[第一篇]({{ '/posts/css-cascade/' | relative_url }})开始；想先解决布局问题，直接跳到卷二。

> 最好的学习方式是拿一个真实页面，打开 DevTools 逐个看元素的盒模型、计算样式和匹配规则。看十次，比抄一百条样式更有体感。
