---
title: 文本、链接与列表
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 文本, 链接]
---

这是「HTML 教程系列」卷一第 3 篇。页面绝大多数内容是文本。选对文本元素、写好链接、用对列表，文档才既清晰又可读。

## 段落与强调

```html
<p>这是一段普通文本。</p>

<p>
  这段文字有<strong>重要强调</strong>、<em>语气强调</em>、
  <mark>高亮标记</mark>、<small>补充小字</small>，
  以及行内代码 <code>npm install</code>。
</p>
```

| 元素 | 含义 |
| --- | --- |
| `<p>` | 段落 |
| `<strong>` | 重要性强（读屏会加重语气） |
| `<em>` | 强调语气 |
| `<mark>` | 高亮相关片段 |
| `<small>` | 免责声明、脚注等小字 |
| `<code>` | 行内代码 |
| `<br>` | 强制换行（仅诗歌、地址等场景） |
| `<hr>` | 主题分隔线 |

**`<strong>` 与 `<em>` 表达语义，不是"加粗/斜体"**；视觉样式交给 CSS，想单纯加粗用 `<span>` + CSS 或直接 `<b>` / `<i>`（无语义强调，谨慎使用）。

## 引用

```html
<blockquote cite="https://example.com/article">
  <p>引文内容……</p>
  <footer>—— 作者，《来源》</footer>
</blockquote>

<p>他提到 <q>短引文</q>。</p>
```

`<blockquote>` 用于块级长引用，`<q>` 用于行内短引用（浏览器通常自动加引号）。`cite` 属性是可读的来源 URL，不会显示在页面上。

## 预格式文本与代码

```html
<pre><code>function hello() {
  return "world"
}</code></pre>
```

`<pre>` 保留空白与换行，`<code>` 表示代码；两者组合展示代码块。需要行号或高亮时配合 CSS 或语法高亮库（本站 Chirpy 用 Rouge 做代码高亮）。

## 超链接

```html
<a href="https://example.com">外部链接</a>
<a href="/posts/">站内绝对路径</a>
<a href="./next.html">相对路径</a>
<a href="#section-2">页内锚点</a>
<a href="mailto:hello@example.com">发邮件</a>
```

路径写法：

| 写法 | 含义 |
| --- | --- |
| `/posts/` | 从站点根开始 |
| `./a.html` | 相对当前目录 |
| `../a.html` | 上一级目录 |
| `#id` | 跳到当前页某元素 |
| `https://` | 外部绝对 URL |

### 打开新标签的安全写法

```html
<a href="https://example.com" target="_blank" rel="noopener noreferrer">外部站点</a>
```

`target="_blank"` 打开新标签时，新页面能通过 `window.opener` 访问原页面；加 `rel="noopener noreferrer"` 阻断这个通道，防反向标签劫持并隐藏 referrer。现代浏览器已默认隐式 noopener，但显式写更稳妥。

### 常用 rel 属性

| `rel` | 用途 |
| --- | --- |
| `noopener noreferrer` | 新标签外链安全 |
| `nofollow` | 告诉搜索引擎不传递权重（用户生成内容常用） |
| `canonical` | 声明规范页面（见[ head 与 SEO]({{ '/posts/html-head-seo/' | relative_url }})） |
| `external` | 标记为外部链接 |

### 链接文本要自解释

```html
<!-- ❌ 脱离上下文看不懂 -->
<p>更多信息请<a href="/docs">点击这里</a>。</p>

<!-- ✅ 读屏用户列出链接时能直接明白 -->
<p>查看<a href="/docs">安装文档</a>了解更多。</p>
```

屏幕阅读器常把页面所有链接单独列成清单，"点击这里"列表里毫无意义。

## 列表

### 无序、有序、描述列表

```html
<!-- 无序：顺序不重要 -->
<ul>
  <li>便签</li>
  <li>JSON 编辑器</li>
</ul>

<!-- 有序：顺序有意义 -->
<ol>
  <li>安装依赖</li>
  <li>本地构建</li>
  <li>推送部署</li>
</ol>

<!-- 描述列表：术语与解释 -->
<dl>
  <dt>HTTP</dt>
  <dd>超文本传输协议</dd>
  <dt>HTML</dt>
  <dd>超文本标记语言</dd>
</dl>
```

列表项 `<li>` 必须放在 `<ul>` / `<ol>` 内，不能直接裸放。有序列表可用 `start="3"` 改起始编号、`reversed` 倒序。

列表可以嵌套（`<li>` 里再放 `<ul>`），但别用空段落或 `<br>` 伪造列表——语义丢失且样式难控。

## 地址与时间

```html
<address>联系：<a href="mailto:hi@example.com">hi@example.com</a></address>
<time datetime="2026-12-24T15:11:00+08:00">2026 年 12 月 24 日</time>
```

`<address>` 表示**联系信息**（不是邮寄地址的通用标签）；`<time datetime="...">` 给机器提供标准 ISO 8601 时间，显示文本可以任意友好。本站文章日期就是这种用法。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [语义化 HTML]({{ '/posts/html-semantics/' | relative_url }}) |
| 卷一 · 本篇 | 文本、链接与列表 |
| 卷一 · 下一篇 | [图片、音视频与嵌入]({{ '/posts/html-media/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**链接文本写"点击这里"**。用自解释文字，利于读屏与 SEO。

**`target="_blank"` 不配 `rel="noopener"`**。安全与性能隐患。

**用 `<br>` 堆段落**。用 `<p>` 表达段落，间距交给 CSS。

**用 `<strong>` 只为加粗**。语义强调与视觉样式分开。

**列表项直接裸放 `<li>`**。必须在 `ul` / `ol` 内。

**用 `<b>`/`<i>` 表强调**。优先 `<strong>`/`<em>`。

## 小结

- 段落用 `<p>`，强调按语义选 `<strong>` / `<em>` / `<mark>`，代码用 `<code>`，引用用 `<blockquote>` / `<q>`
- 链接路径分清绝对、相对与锚点；新标签外链配 `rel="noopener noreferrer"`
- 链接文本要脱离上下文也能看懂
- 列表按语义选 `ul` / `ol` / `dl`，别用换行伪造
- 联系信息用 `<address>`，机器可读时间用 `<time datetime>`

下一篇处理非文本内容：图片、音视频与嵌入。

想深入的话，从这几个地方入手：

- [MDN：HTML 文本基础](https://developer.mozilla.org/zh-CN/docs/Learn/HTML/Introduction_to_HTML/HTML_text_fundamentals)
- [MDN：创建超链接](https://developer.mozilla.org/zh-CN/docs/Learn/HTML/Introduction_to_HTML/Creating_hyperlinks)
- [MDN：HTML 列表](https://developer.mozilla.org/zh-CN/docs/Learn/HTML/Introduction_to_HTML/HTML_lists)
