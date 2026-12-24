---
title: HTML 与静态站点实践
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, Jekyll, 静态站点]
---

这是「HTML 教程系列」卷四收官篇，也是整个系列的收官。前面十六篇讲的标签、语义、表单、元数据、加载与性能，在静态站点里会全部用上。本站就是一份现成案例：Markdown + Liquid 模板 → HTML → 校验 → Pages 部署。

## 静态站点的 HTML 从哪来

```text
_posts/*.md（内容）
   + _layouts / _includes（模板，主题提供）
   + _data / _config.yml（数据与配置）
         ↓  Jekyll 构建
   _site/**/index.html（纯静态 HTML）
         ↓  htmlproofer 检查
   GitHub Actions → GitHub Pages
```

手写 HTML 与模板生成 HTML，产出是同一种东西——**最终浏览器拿到的仍是标准 HTML**，前面每一篇的原则完全适用。

## Markdown 到 HTML

文章用 Markdown 写：

```markdown
## 核心概念

**重点**与 `代码`，见 [Git 教程](/posts/git-tutorial/)。
```

Jekyll 用 Kramdown 转成：

```html
<h2 id="核心概念">核心概念</h2>
<p><strong>重点</strong>与 <code>代码</code>，见 <a href="/posts/git-tutorial/">Git 教程</a>。</p>
```

好处是写作时不用手打标签，语义由 Markdown 语法保证；主题再给 `h2`、`code`、`a` 套上统一样式。

注意两件事：

- Markdown 里可以嵌原始 HTML，但**别用 div 堆结构破坏语义**
- 链接路径用 `/posts/...` 绝对站点路径，用户主页仓库 `baseurl` 留空才不会错（见[ GitHub Pages 教程]({{ '/posts/github-pages-tutorial/' | relative_url }})）

## Liquid：模板里的动态部分

Jekyll 用 Liquid 在构建时组装 HTML（见[ Jekyll 教程]({{ '/posts/jekyll-tutorial/' | relative_url }})）：

```liquid
{% raw %}
<article>
  <h1>{{ page.title }}</h1>
  <time datetime="{{ page.date | date_to_xmlschema }}">
    {{ page.date | date: "%Y-%m-%d" }}
  </time>
  <div class="content">{{ content }}</div>
</article>
{% endraw %}
```

构建后 `{{ page.title }}` 被替换成实际标题，`{{ content }}` 变成文章正文 HTML，产出仍是纯静态文件。

**在文章里展示 Liquid 语法必须包 `raw`**——本站写教程时踩过这个坑，不包的话模板会被 Jekyll 提前解析掉（见[上下文工程]({{ '/posts/context-engineering-tutorial/' | relative_url }})里的类似说明）。

## 本站语义结构对照

打开任意一篇文章的页面源码，能看到前面各篇讲的元素：

| 本篇系列概念 | 本站实际 |
| --- | --- |
| 文档骨架 | `<!DOCTYPE html>` + `<html lang="zh-CN">` + `<head>` + `<body>` |
| 语义元素 | `<aside id="sidebar">`、`<main>`、`<article>`、`<nav id="breadcrumb">`、`<footer>` |
| 标题层级 | 文章 `<h1>`、章节 `<h2>`、小节 `<h3>` |
| 机器可读时间 | `<time data-ts="..." data-df="YYYY/MM/DD">` |
| head 元数据 | jekyll-seo-tag 生成 title、description、canonical、Open Graph、JSON-LD |
| 图片 | 头像 `width="112" height="112"`，`alt="avatar"` |
| 脚本加载 | `defer` / `async`，PWA `app.min.js` 与 GoatCounter |
| 深浅色 | CSS 变量 + `prefers-color-scheme` + 切换按钮 |

这不是刻意为了教学做的示例，而是一个真实站点自然应用 HTML 规范的结果。

## 静态站点的 HTML 检查流水线

本站每次 push 到 `main` 执行的检查（见 [pages-deploy.yml]({{ '/posts/github-actions-tutorial/' | relative_url }})）：

1. `bundle exec jekyll build` — 生成 `_site/`
2. `bundle exec htmlproofer _site --disable-external` — 检查内部链接、图片与锚点
3. `actions/upload-pages-artifact` + `deploy-pages` — 部署

加上本地 `JEKYLL_ENV=production bundle exec jekyll build` 验证，就形成了完整的"写完 → 构建 → 校验 → 上线"闭环。

## 手写一个静态页面与模板生成的取舍

| | 手写 HTML | 模板生成 |
| --- | --- | --- |
| 适合 | 单页、落地页、一次性页面 | 多篇文章、重复结构、需要统一导航 |
| 重复度 | 高（每个页面重复 head/导航） | 低（布局复用） |
| 上手 | 零构建 | 需学习模板引擎 |
| 一致性 | 靠自觉 | 框架保证 |

本站文章超过 120 篇，显然必须模板化；而一个独立活动页手写 HTML 反而更快。**按页面数量与复用程度选**。

## 把整套系列串起来

```text
HTML（结构语义）  ← 本系列
  ├── CSS（表现与布局）   → /css/
  ├── JavaScript（行为）  → /js/
  ├── 可访问性与 SEO      → 卷二、卷三
  ├── 性能与校验          → 卷四
  └── 工程化交付          → /se/ + GitHub Actions
```

前端三件套加上软件工程方法论，构成从写一行标签到把站点稳定交付上线的完整路径。

## 踩坑与最佳实践

**Markdown 里用 div 堆结构**。优先用 Markdown 原生语义（标题、列表、引用、表格）。

**模板里忘了 `raw` 导致 Liquid 语法被解析**。展示模板代码必须包 `raw`。

**绝对链接与 `baseurl` 不匹配**。用户主页留空、项目仓库填 `/repo/`。

**只在浏览器里看效果，不跑校验**。构建期用 htmlproofer 拦死链。

**每篇文章手写 head 元数据**。用插件统一生成，单篇按需覆盖。

## 小结

- 静态站点的产出仍是标准 HTML，前面十六篇的原则全部适用
- Markdown 负责内容语义，Liquid 模板负责复用结构，最终构建成纯静态文件
- 本站的语义骨架、head 元数据、图片尺寸与脚本加载，都是这套规范的真实落地
- 构建期用 htmlproofer 做链接与资源检查，push 即校验、即部署
- 单页手写、多页模板化，按规模选择

至此「HTML 教程系列」四卷 16 篇完整收官。配合 CSS、JavaScript、Python、软件工程、DeepSeek Harness 插件与 AI 工程系列，博客已形成覆盖完整技术栈的知识体系。

想深入的话，从这几个地方入手：

- [Jekyll 入门与实战]({{ '/posts/jekyll-tutorial/' | relative_url }})
- [GitHub Pages 入门与实战]({{ '/posts/github-pages-tutorial/' | relative_url }})
- [GitHub Actions 入门与实战]({{ '/posts/github-actions-tutorial/' | relative_url }})
