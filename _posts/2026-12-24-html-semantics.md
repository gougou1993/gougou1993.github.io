---
title: 语义化 HTML
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 语义化]
---

这是「HTML 教程系列」卷一第 2 篇。语义化是 HTML 最核心的观念：**选标签时问"这块内容是什么"，而不是"它长什么样"**。

```html
<!-- ❌ 全是 div，只有机器（和半年后的你）看不出结构 -->
<div class="header">
  <div class="nav">...</div>
</div>
<div class="main">
  <div class="post">...</div>
</div>
<div class="footer">...</div>

<!-- ✅ 标签自带含义 -->
<header>
  <nav>...</nav>
</header>
<main>
  <article>...</article>
</main>
<footer>...</footer>
```

两段代码用 CSS 可以渲染得一模一样，但对浏览器、搜索引擎、屏幕阅读器来说，后者清晰得多。

## 语义化为什么重要

| 受益方 | 得到什么 |
| --- | --- |
| 屏幕阅读器 | 能直接跳到导航、主内容、文章；知道哪些是标题、哪些是按钮 |
| 搜索引擎 | 更准确理解主次内容、标题层级与文章边界 |
| 浏览器 | 支持阅读模式、查找、摘要、键盘导航等原生能力 |
| 开发者 | 看标签就知道结构，CSS 选择器更稳定，维护成本低 |

语义化**不等于**不能用 `div` / `span`：没有更合适语义的通用容器就用 `div`，行内包裹就用 `span`。问题是"明明有语义标签却全用 div"。

## 常用语义元素

| 元素 | 含义 |
| --- | --- |
| `<header>` | 页面或区块的页眉（可多个） |
| `<nav>` | 导航链接区 |
| `<main>` | 页面**唯一**的主内容区 |
| `<article>` | 独立可分发的内容（文章、帖子、卡片） |
| `<section>` | 有独立主题的内容分区，通常带标题 |
| `<aside>` | 与主内容相关但可独立的内容（侧栏、注释） |
| `<footer>` | 页脚（页面或区块） |
| `<figure>` / `<figcaption>` | 配图与图注 |
| `<time>` | 机器可读的时间（`datetime` 属性） |
| `<mark>` | 高亮引用中的相关片段 |
| `<blockquote>` | 块级引用 |
| `<details>` / `<summary>` | 可展开的详情（卷二第 7 篇） |

一个典型页面骨架：

```html
<body>
  <header>
    <a href="/">站点名</a>
    <nav aria-label="主导航">
      <a href="/posts/">文章</a>
      <a href="/about/">关于</a>
    </nav>
  </header>

  <main>
    <article>
      <header>
        <h1>文章标题</h1>
        <p>发表于 <time datetime="2026-12-24">2026-12-24</time></p>
      </header>
      <p>正文……</p>
      <footer>标签与分类</footer>
    </article>

    <aside>侧栏目录</aside>
  </main>

  <footer>© 2026</footer>
</body>
```

注意 `<header>` 和 `<footer>` 不只属于页面，也可以出现在 `<article>` 内部表示文章的头尾。`<main>` 每页只应有一个，且不要放在 `<header>`、`<nav>`、`<aside>`、`<footer>` 里。

## 标题层级

```html
<h1>页面主标题</h1>
<h2>一级章节</h2>
<h3>章节下的小节</h3>
```

规则：

- **每页通常只有一个 `<h1>`**，概括整页主题
- 层级按顺序递增，别为了字号跳级（`<h1>` 直接到 `<h4>`）
- 字号由 CSS 控制，别用标题标签"让字变大"，也别用 `<p class="big">` 冒充标题

标题层级是屏幕阅读器用户的"目录"，跳级会让他们迷路。

## article 与 section 怎么分

| 元素 | 判断标准 |
| --- | --- |
| `<article>` | 抽出来单独发布仍成立：一篇博客、一条评论、一张产品卡 |
| `<section>` | 围绕一个主题的一组内容，通常有标题；不独立分发 |

一篇文章里可以有多个 `<section>` 分节；一个博客列表页里可以有多篇 `<article>`，每篇里又可以有 `<section>`。

## 语义化与可访问性

语义标签自带**隐式 ARIA 角色**：

```html
<nav>        <!-- 等价于 role="navigation" -->
<main>       <!-- role="main" -->
<button>     <!-- role="button"，天然支持键盘与焦点 -->
<a href="">  <!-- role="link" -->
```

这也是为什么**能用原生元素就别用 div 模拟按钮**：

```html
<!-- ❌ 需要自己补 tabindex、键盘事件、焦点样式、role -->
<div class="btn" onclick="submit()">提交</div>

<!-- ✅ 原生支持 Enter/Space、焦点、读屏角色 -->
<button type="submit">提交</button>
```

卷二第 8 篇会系统讲可访问性与 ARIA。

## 本站的真实结构

本站由 Jekyll + Chirpy 生成，页面里就是这套语义骨架：`<aside id="sidebar">` 侧栏、`<main>` 主内容、`<article>` 文章、`<nav id="breadcrumb">` 面包屑、`<footer>` 页脚、`<time>` 日期，配合 `<h1>`–`<h3>` 层级。你可以打开任意一篇文章的页面源码对照（见[ HTML 与静态站点实践]({{ '/posts/html-static-sites/' | relative_url }})）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [HTML 入门：文档骨架与语法]({{ '/posts/html-basics/' | relative_url }}) |
| 卷一 · 本篇 | 语义化 HTML |
| 卷一 · 后续 | [文本、链接与列表]({{ '/posts/html-text-links/' | relative_url }}) · [图片、音视频与嵌入]({{ '/posts/html-media/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**全站 div 堆结构**。优先选语义标签，没有合适语义再用 `div`。

**用标题标签控制字号**。字号交给 CSS，标题只表达层级。

**多个 `<main>` 或跳级标题**。每页一个 `main`，标题按序递增。

**用 `div` 模拟按钮/链接**。原生元素自带键盘与读屏支持，成本低得多。

**`<section>` 里没有标题**。多数 section 应该有清晰的主题标题。

**给非导航链接包 `<nav>`**。`nav` 留给主要导航区块，别滥用。

## 小结

语义化的核心是**让标签表达含义**：

- 用 `header` / `nav` / `main` / `article` / `section` / `aside` / `footer` 搭页面骨架
- 标题按层级递增，每页一个 `h1`
- `article` 能独立分发，`section` 是主题分区
- 语义标签自带 ARIA 角色，原生元素优于 `div` 模拟交互
- 外观交给 CSS，语义交给 HTML

下一篇看具体内容元素：文本、链接与列表。

想深入的话，从这几个地方入手：

- [MDN：HTML 语义元素](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element)
- [HTML5 语义化结构](https://developer.mozilla.org/zh-CN/docs/Learn/HTML/Introduction_to_HTML/Document_and_website_structure)
- [WebAIM: Semantic Structure](https://webaim.org/articles/semantichtml/)
