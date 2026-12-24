---
title: 响应式图片
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 响应式, 图片]
---

这是「HTML 教程系列」卷四第 1 篇。同一张图在手机上和 4K 屏上需要的分辨率完全不同。把所有用户都发给同一张 2MB 大图，既浪费流量又拖慢加载。HTML 提供了 `srcset`、`sizes` 与 `<picture>`，让浏览器自己挑最合适的资源。

## srcset 与 sizes

```html
<img src="/img/photo-800.webp"
     srcset="/img/photo-400.webp 400w,
             /img/photo-800.webp 800w,
             /img/photo-1200.webp 1200w,
             /img/photo-1600.webp 1600w"
     sizes="(max-width: 600px) 100vw, 800px"
     alt="示例照片"
     width="800" height="533"
     loading="lazy">
```

- `srcset` 列出候选资源及其**真实宽度**（`400w` 表示 400 像素宽）
- `sizes` 告诉浏览器**图片在页面里会显示多宽**：窄屏时占满视口 `100vw`，宽屏时 800px
- 浏览器结合视口宽度、DPR（设备像素比）与 `sizes` 自动选一张，并保留 `src` 作为兜底

例如 2 倍屏手机、`sizes` 算出 390px → 需要约 780w → 选 `800w` 那张，不必下载 1600w。

`sizes` 很容易写错或忘记写：没有 `sizes` 时浏览器默认按 `100vw` 估算，可能选过大的图。

## picture：按条件换图

`<picture>` 是更灵活的容器，可以基于**媒体查询、格式支持、屏幕方向**选择完全不同的 `<source>`：

### 按视口换构图（艺术指导）

```html
<picture>
  <source media="(max-width: 600px)" srcset="/img/banner-mobile.webp">
  <source media="(min-width: 601px)" srcset="/img/banner-desktop.webp">
  <img src="/img/banner-desktop.jpg" alt="站点横幅" width="1200" height="400">
</picture>
```

窄屏用竖版裁切、宽屏用横版构图——这是 `srcset` 做不到的（它只能在同构图的不同分辨率间选）。

### 按格式支持换编码

```html
<picture>
  <source type="image/avif" srcset="/img/photo.avif">
  <source type="image/webp" srcset="/img/photo.webp">
  <img src="/img/photo.jpg" alt="示例照片" width="800" height="533" loading="lazy">
</picture>
```

浏览器从上往下选第一个支持的 `type`，老浏览器回退到 JPEG。AVIF 通常比 WebP 更小，WebP 比 JPEG 更小。

## 哪些图该懒加载

```html
<img src="/img/below-fold.webp" loading="lazy" alt="页面下方配图">
```

- **首屏可见图（尤其 LCP 主图）**：不要 `loading="lazy"`，可加 `fetchpriority="high"`
- **首屏以下的图**：加 `loading="lazy"`，浏览器接近视口时才加载
- 别给所有图无脑加 lazy，否则首屏主图被延迟，反而变慢

## 避免布局跳动（CLS）

```html
<img src="/img/photo.webp" alt="标题配图"
     width="800" height="533"
     style="max-width: 100%; height: auto;">
```

声明 `width` / `height` 后，浏览器在图片加载前就能按宽高比预留空间，加载完成时不会把下面的内容挤下去。这直接影响 Core Web Vitals 里的 **CLS（累积布局偏移）**。

配合[ CSS `aspect-ratio`]({{ '/posts/css-box-model/' | relative_url }}) 或 `max-width: 100%; height: auto` 实现响应式缩放。

## 生成多尺寸图片

构建工具或图片 CDN 能自动生成不同宽度与格式：

| 方式 | 例子 |
| --- | --- |
| 构建插件 | Vite 插件、Jekyll 插件生成多尺寸 |
| 图片 CDN | Cloudinary、imgix、Cloudflare Images（URL 参数指定宽与格式） |
| 命令行 | `sharp`、`sips`、`cwebp` 批量导出 |
| 托管平台 | 部分静态托管自动做格式协商 |

本站的示例图片较少，直接手写有限几档或用单张合适尺寸；图片多的站点建议自动化，别手工维护十几个文件。

## 实战：一张完整的响应式图

```html
<picture>
  <source type="image/avif"
          srcset="/img/cover-480.avif 480w, /img/cover-960.avif 960w"
          sizes="(max-width: 600px) 100vw, 800px">
  <source type="image/webp"
          srcset="/img/cover-480.webp 480w, /img/cover-960.webp 960w"
          sizes="(max-width: 600px) 100vw, 800px">
  <img src="/img/cover-960.jpg"
       width="960" height="540"
       alt="文章封面：终端与代码"
       loading="lazy"
       decoding="async">
</picture>
```

格式、分辨率、尺寸预留、懒加载、替代文本一应俱全。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [脚本与资源加载]({{ '/posts/html-resource-loading/' | relative_url }}) |
| 卷四 · 本篇 | 响应式图片 |
| 卷四 · 后续 | [HTML 性能与资源优化]({{ '/posts/html-performance/' | relative_url }}) · [验证、检查与调试]({{ '/posts/html-validation-tools/' | relative_url }}) · [静态站点实践]({{ '/posts/html-static-sites/' | relative_url }}) |
| 卷一 · 相关 | [图片、音视频与嵌入]({{ '/posts/html-media/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**写了 `srcset` 忘写 `sizes`**。浏览器按 `100vw` 估算，可能选过大图片。

**`srcset` 里的宽度与实际图片不符**。浏览器选错档，模糊或浪费流量。

**首屏主图加 `loading="lazy"`**。延迟最关键图片，LCP 变差。

**不声明 `width`/`height`**。加载时页面跳动，CLS 升高。

**`alt` 缺失或写文件名**。可访问性受损。

**图片格式全用 PNG**。照片用 JPEG/WebP/AVIF，PNG 留给需透明或图标。

## 小结

- `srcset` + `sizes` 让浏览器按视口与 DPR 自动选分辨率
- `<picture>` 按媒体查询做艺术指导，或按 `type` 做 AVIF/WebP/JPEG 格式协商
- 首屏图不懒加载、优先加载；下方图 `loading="lazy"`
- 始终声明 `width`/`height` 预留空间，防布局跳动
- 配套 `alt` 保证可访问性

下一篇从图片扩展到整体 HTML 性能与资源优化。

想深入的话，从这几个地方入手：

- [MDN：响应式图片](https://developer.mozilla.org/zh-CN/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)
- [web.dev: Serve responsive images](https://web.dev/articles/serve-responsive-images)
- [web.dev: Core Web Vitals](https://web.dev/articles/vitals)
