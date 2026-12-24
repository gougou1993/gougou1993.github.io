---
title: head 与 SEO 元数据
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, SEO, 元数据]
---

这是「HTML 教程系列」卷三第 1 篇。`head` 里的内容不显示在页面上，却决定了浏览器怎么解析、搜索引擎怎么收录、社交平台怎么展示链接卡片。

## head 里该放什么

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>页面标题 | 站点名</title>
  <meta name="description" content="一句话描述本页内容，约 150 字以内">
  <link rel="canonical" href="https://example.com/posts/my-post/">
  <link rel="icon" href="/favicon.ico" sizes="any">
  <link rel="stylesheet" href="/assets/css/main.css">
</head>
```

| 元素 | 作用 |
| --- | --- |
| `charset` | 字符编码，应放在 `<head>` 最前 |
| `viewport` | 移动端视口，响应式必备 |
| `<title>` | 标签页标题、搜索结果标题，**最重要的单页 SEO 元素** |
| `description` | 搜索结果摘要候选（不一定被采用，但值得写好） |
| `canonical` | 声明规范 URL，合并重复页面权重 |
| `icon` | 站点图标 |
| `stylesheet` | 外部样式 |

## title 怎么写

```html
<title>GitHub Actions 入门与实战 | gougou1993</title>
```

- 每页唯一，具体描述内容，别全站一个标题
- 常见格式：`页面标题 | 站点名`
- 长度控制在约 60 字符内，避免搜索结果截断
- 放核心关键词在前，但别堆砌

## canonical：处理重复 URL

同一个页面可能有多个访问地址：

```text
https://example.com/posts/hello/
https://example.com/posts/hello/?utm_source=feed
https://example.com/posts/hello/index.html
```

用 `<link rel="canonical" href="https://example.com/posts/hello/">` 告诉搜索引擎"以这个为准"，避免权重分散。

带参数的追踪链接、打印版、 AMP 版都该指向规范地址。**canonical 必须是绝对 URL**。

## robots 与 noindex

```html
<meta name="robots" content="index, follow">
<meta name="robots" content="noindex, nofollow">
```

- `noindex`：不收录该页（后台页面、测试页、搜索结果页常用）
- `nofollow`：不追踪页面上的链接
- 注意：**`noindex` 要生效，页面不能被 `robots.txt` 禁止抓取**——搜索引擎得先能抓到这行 meta 才知道不收录

## 语言与国际SEO

```html
<html lang="zh-CN">
<link rel="alternate" hreflang="en" href="https://example.com/en/posts/hello/">
<link rel="alternate" hreflang="zh-CN" href="https://example.com/posts/hello/">
```

多语言站点用 `hreflang` 告诉搜索引擎不同语言/地区版本，避免把英文用户导向中文页。

## 站点图标

```html
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="icon" type="image/svg+xml" href="/favicon.svg">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

现代浏览器优先用 SVG 图标，矢量清晰；PNG 用于 Apple 主屏幕图标。

## 本站的真实 head

本站由 Jekyll + Chirpy 生成，`jekyll-seo-tag` 插件自动输出 title、description、canonical、Open Graph、Twitter Card、JSON-LD 等元数据（见[ Jekyll 教程]({{ '/posts/jekyll-tutorial/' | relative_url }})）。打开任意文章页的源码，能看到类似：

```html
<title>GitHub Actions 入门与实战 | gougou1993</title>
<meta name="description" content="...">
<link rel="canonical" href="https://gougou1993.github.io/posts/github-actions-tutorial/">
<meta property="og:title" content="GitHub Actions 入门与实战">
```

**不用手写这些重复标签**——主题与插件按 `_config.yml` 的 `title`、`tagline`、`description`、`url` 统一生成，保证全站一致（见[ GitHub Pages 教程]({{ '/posts/github-pages-tutorial/' | relative_url }})里 `url` / `baseurl` 的说明）。

## 别把 head 塞满无用标签

- `<meta name="keywords">` 早已被主流搜索引擎忽略
- 别复制粘贴模板里的作者、生成器信息而不改
- 第三方验证标签、统计脚本按需添加，别堆一堆没在用的

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 本篇 | head 与 SEO 元数据 |
| 卷三 · 后续 | [结构化数据与社交分享]({{ '/posts/html-structured-data/' | relative_url }}) · [模板与 Web Components]({{ '/posts/html-web-components/' | relative_url }}) |
| 卷二 · 前篇 | [可访问性与 ARIA 基础]({{ '/posts/html-a11y/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**全站共用一个 title**。每页唯一且有描述性。

**canonical 用相对路径**。写绝对 URL。

**`baseurl` 配错导致 canonical 与静态资源全错**。用户主页仓库留空，项目仓库填 `/repo/`。

**用 `noindex` 却同时被 robots.txt 禁止抓取**。搜索引擎读不到 meta，可能仍收录 URL。

**堆 `keywords` meta**。无用噪音。

## 小结

- `head` 管编码、视口、标题、描述、canonical、图标与样式链接
- `<title>` 每页唯一、具体、带站点名，关键词靠前
- `canonical` 用绝对 URL 合并重复页面权重
- `noindex` 需要页面可被抓取才能生效
- 静态站点用 SEO 插件统一生成元数据，别每页手写

下一篇讲让搜索结果与社交分享更好看的进阶元数据：结构化数据与 Open Graph。

想深入的话，从这几个地方入手：

- [MDN：HTML head 元素](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/head)
- [Google：SEO 入门指南](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Jekyll SEO Tag](https://github.com/jekyll/jekyll-seo-tag)
