---
title: HTML 学习路线总览
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 学习路线]
---

这是「HTML 教程系列」的总入口。博客之前完成了 [CSS 教程系列]({{ '/css/' | relative_url }})（18 篇）与 [JavaScript 教程系列]({{ '/js/' | relative_url }})（17 篇），前端三件套里只差 HTML 这一块。

HTML 常被当成"最简单的语言"草草带过，但它决定了页面的**结构与语义**——样式可以换、脚本可以重构，结构乱了，可访问性、SEO、可维护性全都受影响。

## HTML 在前端里的位置

| 层 | 语言 | 职责 |
| --- | --- | --- |
| 结构 | HTML | 有哪些内容、各自是什么含义 |
| 表现 | CSS | 内容长什么样、怎么排 |
| 行为 | JavaScript | 用户操作时发生什么 |

```text
HTML 骨架 → CSS 美化 → JS 交互 → DOM 把三者连起来
```

三者各司其职。**HTML 里不写样式和逻辑，CSS 里不塞内容，JS 不硬编码结构**——这条分层是前端可维护的基础。

## 学习路线

```text
卷一 · 基础与结构：文档骨架 → 语义化 → 文本链接 → 图片媒体
        ↓
卷二 · 表单与交互：控件 → 原生验证 → 原生交互元素 → 可访问性
        ↓
卷三 · 元数据与组件：head/SEO → 结构化数据 → Web Components → 资源加载
        ↓
卷四 · 现代与工程：响应式图片 → 性能优化 → 验证调试 → 静态站点实践
```

## 篇目导航

侧栏 [HTML 系列]({{ '/html/' | relative_url }}) 有完整目录。

### 卷一 · 基础与文档结构

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [HTML 入门：文档骨架与语法]({{ '/posts/html-basics/' | relative_url }}) | 已发布 |
| 2 | [语义化 HTML]({{ '/posts/html-semantics/' | relative_url }}) | 已发布 |
| 3 | [文本、链接与列表]({{ '/posts/html-text-links/' | relative_url }}) | 已发布 |
| 4 | [图片、音视频与嵌入]({{ '/posts/html-media/' | relative_url }}) | 已发布 |

### 卷二 · 表单与原生交互

5. [表单基础与控件]({{ '/posts/html-forms/' | relative_url }})
6. [表单验证与原生约束]({{ '/posts/html-validation/' | relative_url }})
7. [原生交互元素]({{ '/posts/html-native-interactive/' | relative_url }})
8. [可访问性与 ARIA 基础]({{ '/posts/html-a11y/' | relative_url }})

### 卷三 · 元数据与组件化

9. [head 与 SEO 元数据]({{ '/posts/html-head-seo/' | relative_url }})
10. [结构化数据与社交分享]({{ '/posts/html-structured-data/' | relative_url }})
11. [模板与 Web Components 入门]({{ '/posts/html-web-components/' | relative_url }})
12. [脚本与资源加载]({{ '/posts/html-resource-loading/' | relative_url }})

### 卷四 · 现代 HTML 与工程

13. [响应式图片]({{ '/posts/html-responsive-images/' | relative_url }})
14. [HTML 性能与资源优化]({{ '/posts/html-performance/' | relative_url }})
15. [验证、检查与调试]({{ '/posts/html-validation-tools/' | relative_url }})
16. [HTML 与静态站点实践]({{ '/posts/html-static-sites/' | relative_url }})

## 与已有系列的关系

本系列**不重复 CSS 属性与 JS API**，遇到时链接到已有教程：

| HTML 系列讲 | 已有教程 |
| --- | --- |
| 结构与样式分层 | [CSS 层叠与继承]({{ '/posts/css-cascade/' | relative_url }})、[盒模型]({{ '/posts/css-box-model/' | relative_url }}) |
| DOM 与事件 | [浏览器运行环境与事件机制]({{ '/posts/javascript-dom-events/' | relative_url }}) |
| 表单提交与网络 | [Fetch、CORS 与网络请求]({{ '/posts/javascript-fetch-cors/' | relative_url }}) |
| 校验与死链检查 | [软件工程质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})、[GitHub Actions 教程]({{ '/posts/github-actions-tutorial/' | relative_url }}) |
| 静态站点生成 | [Jekyll 入门与实战]({{ '/posts/jekyll-tutorial/' | relative_url }})、[GitHub Pages 教程]({{ '/posts/github-pages-tutorial/' | relative_url }}) |

本站本身就是一个真实案例：Jekyll 把 Markdown 与 Liquid 模板渲染成 HTML，Actions 用 htmlproofer 检查链接，Chirpy 主题提供完整的语义化结构、SEO 元数据与响应式图片。

## 怎么学

- **每篇示例都能直接跑**：存成 `.html` 用浏览器打开
- **打开 DevTools 的 Elements 面板**：对照 DOM 树看标签的语义与结构
- **按卷读**：卷一、卷二是地基；卷三、卷四面向工程实践

## 小结

HTML 的核心不是记住多少标签，而是**用正确的元素表达内容的含义**：让浏览器、搜索引擎、屏幕阅读器和未来的维护者都能读懂页面。

想马上动手，从[第一篇]({{ '/posts/html-basics/' | relative_url }})开始。

> 写 HTML 时多问一句："这个元素**是什么**，而不是它**长什么样**。" 前者交给 HTML，后者交给 CSS。
