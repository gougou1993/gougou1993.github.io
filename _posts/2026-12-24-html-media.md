---
title: 图片、音视频与嵌入
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 图片, 媒体]
---

这是「HTML 教程系列」卷一收官篇。非文本内容——图片、音频、视频、矢量图与外部嵌入——让页面更丰富，但也最容易带来可访问性、性能与安全问题。

## img：图片的基本功

```html
<img src="/assets/img/avatar.png"
     alt="站点作者头像"
     width="112" height="112"
     loading="lazy">
```

必做与常做的几件事：

| 属性 | 作用 |
| --- | --- |
| `src` | 图片地址 |
| `alt` | **替代文本**，图片加载失败或读屏用户依赖它 |
| `width` / `height` | 声明固有尺寸，让浏览器预留空间、避免布局跳动（CLS） |
| `loading="lazy"` | 视口外图片懒加载（首屏主图别用） |
| `decoding="async"` | 允许异步解码，减少渲染阻塞 |
| `fetchpriority="high"` | 首屏关键图片优先加载 |

### alt 怎么写

| 图片类型 | alt 写法 |
| --- | --- |
|  传达信息的内容图 | 简要描述传达的信息，如"2026 年站点访问量趋势图" |
| 纯装饰图 | `alt=""`（空字符串，读屏跳过），**不要省略 alt 属性** |
| 链接里的图片 | 描述链接目标，如"返回首页" |
| 已有图注的图 | 简短说明即可，避免与 `figcaption` 重复 |

**省略 `alt` 与 `alt=""` 含义不同**：省略时读屏可能念出文件名，纯装饰应显式 `alt=""`。

### figure 与 figcaption

```html
<figure>
  <img src="/assets/img/chart.png" alt="各月访问量柱状图" width="800" height="400">
  <figcaption>图 1：2026 年各月访问量</figcaption>
</figure>
```

`<figure>` 把图片与图注绑定成独立单元，语义比 `div` + `p` 清晰。

## 响应式图片（先认识，卷四细讲）

```html
<img src="/img/photo-800.jpg"
     srcset="/img/photo-400.jpg 400w, /img/photo-800.jpg 800w, /img/photo-1200.jpg 1200w"
     sizes="(max-width: 600px) 100vw, 800px"
     alt="示例照片">
```

浏览器根据屏幕宽度与 DPR 自动挑最合适的资源，省流量又清晰。卷四第 13 篇会展开 `srcset`、`<picture>` 与现代格式。

## 音频与视频

```html
<audio controls preload="metadata">
  <source src="/media/intro.ogg" type="audio/ogg">
  <source src="/media/intro.mp3" type="audio/mpeg">
  您的浏览器不支持音频播放。
</audio>

<video controls width="640" poster="/media/poster.jpg" preload="metadata">
  <source src="/media/demo.webm" type="video/webm">
  <source src="/media/demo.mp4" type="video/mp4">
  您的浏览器不支持视频播放。
</video>
```

几个要点：

- 多个 `<source>` 按浏览器支持顺序选第一个可用的；末尾的兜底文本给不支持的浏览器
- `controls` 显示原生控件；不要为了"好看"去掉它而不提供替代控制
- `preload="metadata"` 只预载元信息，避免页面打开就下载整个大文件
- `poster` 是视频播放前的封面图
- 视频加 `<track kind="captions" src="captions.zh.vtt" srclang="zh" label="中文字幕">` 提供字幕（既是可访问性，也利于无声环境观看）

## 内联 SVG

```html
<svg viewBox="0 0 24 24" width="24" height="24" role="img" aria-label="搜索图标">
  <circle cx="11" cy="11" r="7" fill="none" stroke="currentColor" stroke-width="2"/>
  <line x1="16" y1="16" x2="21" y2="21" stroke="currentColor" stroke-width="2"/>
</svg>
```

内联 SVG 的优点：矢量清晰、可用 CSS 控制（`currentColor` 跟随文字色）、无需额外请求。图标场景常用；复杂插画仍可用 `<img src="logo.svg">` 保持 HTML 简洁。

装饰性 SVG 加 `aria-hidden="true"`，有含义的加 `role="img"` + `aria-label`。

## iframe：嵌入外部内容

```html
<iframe src="https://example.com/embed"
        title="示例嵌入内容"
        loading="lazy"
        width="640" height="360"
        allowfullscreen></iframe>
```

`title` 是必需的——读屏用户靠它知道这个框里是什么。

安全要点：

- 只嵌入可信来源，iframe 里的内容运行在独立文档，但仍可能通过权限、弹窗、导航影响用户
- 必要时用 `sandbox` 限制能力：`sandbox="allow-scripts allow-same-origin"`（别同时给这两项除非完全信任）
- 用 `referrerpolicy="no-referrer"` 减少信息泄露
- 别用 iframe 套自己的页面来"布局"，那是过时做法

## 图片格式怎么选

| 格式 | 特点 | 适合 |
| --- | --- | --- |
| JPEG | 有损、小 | 照片 |
| PNG | 无损、支持透明 | 图标、截图、需透明 |
| WebP | 现代压缩，兼顾透明 | 通用替代 |
| AVIF | 更高压缩率 | 新浏览器优先 |
| SVG | 矢量 | 图标、Logo、图表 |

卷四第 13 篇会讲如何用 `<picture>` 按浏览器能力提供 WebP/AVIF 并保留兜底。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [文本、链接与列表]({{ '/posts/html-text-links/' | relative_url }}) |
| 卷一 · 本篇 | 图片、音视频与嵌入 |
| 卷二 · 下一篇 | [表单基础与控件]({{ '/posts/html-forms/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

> 卷一「基础与文档结构」四篇到此完成。卷二进入表单与原生交互。

## 踩坑与最佳实践

**省略 `alt`**。装饰图写 `alt=""`，内容图写描述，别不写。

**不设 `width`/`height`**。图片加载时把页面撑动，影响布局稳定性。

**首屏主图用 `loading="lazy"`**。会延迟关键图片显示，首屏图应优先加载。

**`<video>` 没字幕**。影响听障用户与无声场景。

**`iframe` 没 `title`**。读屏用户无法理解嵌入内容。

**直接嵌入不可信 iframe 且不设 sandbox**。安全风险。

## 小结

- `img` 必写 `alt`，声明 `width`/`height` 防布局跳动；装饰图用 `alt=""`
- `figure` + `figcaption` 绑定图片与图注
- `audio` / `video` 用多个 `<source>` 做兼容，配 `preload="metadata"`、封面与字幕
- 内联 SVG 适合图标，可用 `currentColor` 跟随主题色
- `iframe` 必写 `title`，只嵌可信来源，必要时加 `sandbox`

卷一打好了结构基础。卷二进入 HTML 最复杂的部分：表单与原生交互。

想深入的话，从这几个地方入手：

- [MDN：HTML 图片](https://developer.mozilla.org/zh-CN/docs/Learn/HTML/Multimedia_and_embedding/Images_in_HTML)
- [MDN：音视频内容](https://developer.mozilla.org/zh-CN/docs/Learn/HTML/Multimedia_and_embedding/Video_and_audio_content)
- [MDN：iframe 安全](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/iframe)
