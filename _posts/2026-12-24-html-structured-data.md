---
title: 结构化数据与社交分享
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, SEO, Open Graph]
---

这是「HTML 教程系列」卷三第 2 篇。上一讲的 `title`/`description` 是给搜索结果和浏览器的基础信息；这一讲让搜索引擎理解内容的**类型与结构**，并让链接分享到社交平台时显示好看的卡片。

## 结构化数据：JSON-LD

JSON-LD 是把结构化数据放进 `<script type="application/ld+json">` 的标准格式，搜索引擎能据此展示富摘要（文章发布日期、作者、评分、菜谱时间等）：

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "GitHub Actions 入门与实战",
  "datePublished": "2026-12-20T10:50:00+08:00",
  "dateModified": "2026-12-20T10:50:00+08:00",
  "author": {
    "@type": "Person",
    "name": "gougou1993",
    "url": "https://gougou1993.github.io"
  },
  "mainEntityOfPage": "https://gougou1993.github.io/posts/github-actions-tutorial/",
  "description": "从核心概念到实战，讲清 GitHub Actions 的构建与部署。"
}
</script>
```

要点：

- `@context` 固定 `https://schema.org`，`@type` 声明内容类型（文章、产品、组织、FAQ 等）
- 用绝对 URL、ISO 8601 时间
- 数据必须与页面可见内容一致，**别往里塞页面上看不到的关键词**（违规）
- 写在 `head` 或 `body` 均可，不产生可见输出

用 [Google Rich Results Test](https://search.google.com/test/rich-results) 验证语法与可识别类型。

## Open Graph：社交分享卡片

把链接发到微信、飞书、Slack、Facebook 时，平台抓取这些 meta 生成标题、描述与配图：

```html
<meta property="og:type" content="article">
<meta property="og:title" content="GitHub Actions 入门与实战">
<meta property="og:description" content="从核心概念到实战，讲清构建与部署。">
<meta property="og:url" content="https://gougou1993.github.io/posts/github-actions-tutorial/">
<meta property="og:site_name" content="gougou1993">
<meta property="og:image" content="https://gougou1993.github.io/assets/img/social-preview.png">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:locale" content="zh_CN">
```

关键：

| 属性 | 说明 |
| --- | --- |
| `og:title` / `og:description` | 卡片标题与描述，可与 title 略有不同（更口语、更适合分享） |
| `og:url` | 页面规范绝对 URL |
| `og:image` | **必须绝对 URL**，建议 1200×630（1.91:1） |
| `og:type` | `website`、`article`、`product` 等 |

`og:image` 常见踩坑：写相对路径导致平台抓不到、图片需要登录才能访问、图片太小或尺寸比例不当。

## Twitter Card

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="GitHub Actions 入门与实战">
<meta name="twitter:description" content="从核心概念到实战，讲清构建与部署。">
<meta name="twitter:image" content="https://gougou1993.github.io/assets/img/social-preview.png">
```

`summary_large_image` 显示大图卡片；`summary` 是小图。X/Twitter 会优先读 Twitter Card，没有则回退到 Open Graph。

## 缓存问题：改了元数据没生效

社交平台会**缓存抓取结果**（可能几小时到几天）。修改 `og:image` 后分享仍是旧图，需要到对应平台的调试工具强制刷新：

- Facebook Sharing Debugger
- X Card Validator
- LinkedIn Post Inspector

改完先刷缓存再验证，别以为代码写错了。

## 本站怎么做的

Chirpy 主题的 `jekyll-seo-tag` 会根据 `_config.yml` 的 `url`、`title`、`description`、`social_preview_image` 自动生成 Open Graph、Twitter Card 与 JSON-LD（见[ Jekyll 教程]({{ '/posts/jekyll-tutorial/' | relative_url }})）。文章 front matter 里还能用 `image` 覆盖单篇的 `og:image`。

**站点级统一配置 + 单篇按需覆盖**，比每页手写几十行 meta 可靠得多。

## 要不要给每篇都配图

- 有配图的文章：用文章里的代表图作 `og:image`
- 没有配图：用站点统一的 1200×630 预览图，保持分享卡片一致
- 别留空——多数平台会随便抓页面第一张图（可能是 logo 或装饰图标），效果不可控

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [head 与 SEO 元数据]({{ '/posts/html-head-seo/' | relative_url }}) |
| 卷三 · 本篇 | 结构化数据与社交分享 |
| 卷三 · 后续 | [模板与 Web Components]({{ '/posts/html-web-components/' | relative_url }}) · [脚本与资源加载]({{ '/posts/html-resource-loading/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**`og:image` 用相对路径**。平台抓不到，必须绝对 URL。

**JSON-LD 内容与页面不符**。可能被判定为作弊，描述必须与可见内容一致。

**改完 meta 不刷平台缓存**。分享卡片长期显示旧内容。

**每张分享卡片用不同尺寸图片**。统一 1200×630 最稳。

**手抄一长串 meta 到每个页面**。用模板或插件自动生成。

## 小结

- JSON-LD 用 `<script type="application/ld+json">` 给搜索引擎结构化语义，支持富摘要
- Open Graph 管通用社交分享卡片，`og:image` 必须绝对 URL、建议 1200×630
- Twitter Card 管 X/Twitter 展示，可回退到 OG
- 平台会缓存抓取结果，改完用调试工具刷新
- 静态站点用插件统一生成，单篇按需覆盖

下一篇从"描述内容"转向"封装组件"：模板与 Web Components。

想深入的话，从这几个地方入手：

- [Schema.org 文档](https://schema.org/)
- [Open Graph 协议](https://ogp.me/)
- [Google Rich Results Test](https://search.google.com/test/rich-results)
