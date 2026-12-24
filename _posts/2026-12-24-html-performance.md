---
title: HTML 性能与资源优化
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 性能, 优化]
---

这是「HTML 教程系列」卷四第 2 篇。把[脚本加载]({{ '/posts/html-resource-loading/' | relative_url }})与[响应式图片]({{ '/posts/html-responsive-images/' | relative_url }})合起来，从整页视角看 HTML 怎么影响加载速度。

## 先量，再优化

别凭感觉优化。先看 Core Web Vitals 与浏览器 Performance 面板：

| 指标 | 关注什么 | HTML 侧常见原因 |
| --- | --- | --- |
| LCP（最大内容绘制） | 首屏主内容多快出现 | 主图未优先、关键 CSS/JS 阻塞、服务器慢 |
| CLS（累积布局偏移） | 页面是否跳动 | 图片/字体/广告未预留空间 |
| INP（交互响应） | 点击后多快响应 | 主线程被长任务占用 |
| TTFB（首字节时间） | 服务器多快响应 | 托管与缓存策略（见[ GitHub Pages]({{ '/posts/github-pages-tutorial/' | relative_url }})） |

**先定位瓶颈再动手**，否则容易优化了半天，最慢的环节没碰。

## 关键渲染路径

```text
HTML → DOM
CSS → CSSOM
DOM + CSSOM → 渲染树 → 布局 → 绘制
JS 可能修改 DOM/CSSOM，造成重复计算
```

HTML 侧的优化目标：**让首屏所需的关键资源尽早到达，非关键资源不挡路**。

| 资源 | 策略 |
| --- | --- |
| 关键 CSS | 内联或尽早加载，且尽量小 |
| 主脚本 | `defer` 或 `type="module"`，不阻塞解析 |
| 首屏主图 | `fetchpriority="high"`，不懒加载 |
| 字体 | `font-display: swap` + `preconnect` + 子集化 |
| 下方图片 | `loading="lazy"` + 响应式尺寸 |
| 第三方脚本 | `async`，延迟或按需加载 |

## 减小 HTML 体积

- **压缩**：静态托管通常自动 gzip/brotli；构建时也可压缩 HTML
- **少内联大块数据**：别把整份 JSON 或 Base64 图片塞进 HTML（Base64 比原图大约 33%，且无法缓存复用）
- **删冗余 DOM**：无意义的包裹层会增加解析、布局与内存成本
- **避免过度注释与内嵌样式**：生产构建可以清理（见[ CSS 性能]({{ '/posts/css-performance/' | relative_url }})）

> 对现代设备，几千个 DOM 节点以内通常不是瓶颈；真正吵闹的往往是图片、字体与第三方脚本。

## 预留空间，消除 CLS

```html
<img src="/img/cover.webp" width="1200" height="630" alt="封面">
<iframe src="..." width="640" height="360" title="嵌入内容" loading="lazy"></iframe>
<div style="min-height: 300px"><!-- 动态广告位 --></div>
```

任何异步填入内容的区域都应预留尺寸：图片、iframe、广告、动态加载的评论框。本站 giscus 评论框在页面底部异步加载，主题给容器留了最小高度，避免加载时把页脚顶下去。

字体加载导致的 CLS 可通过 `font-display: swap` 与 `size-adjust` 缓解（见[排版与字体]({{ '/posts/css-typography/' | relative_url }})）。

## 减少主线程阻塞

- 大 JS 用代码分割，首屏只加载必要模块（见[ Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }})）
- 长计算交给 Web Worker 或拆块让出主线程（见[事件循环]({{ '/posts/javascript-event-loop/' | relative_url }})）
- 第三方脚本最容易出现长任务，逐个排查它们的耗时

## 缓存与静态托管

本站由 GitHub Pages 托管，天然具备 CDN 分发与 HTTPS。构建时给静态资源加内容哈希（如 `main.a1b2c3.css`），就能设置长缓存：内容不变直接用缓存，内容变了文件名也变，不会用到旧版。

**HTML 本身不宜长缓存**（否则用户拿不到新版本），带哈希的静态资源则可以放心长缓存。

## 一份 HTML 性能清单

```markdown
- [ ] 测量 LCP / CLS / INP，定位真实瓶颈
- [ ] 主脚本 defer / type=module，第三方 async
- [ ] 关键 CSS 精简，非关键样式延后
- [ ] 首屏主图优先加载，其余懒加载 + 响应式尺寸
- [ ] 所有图片/iframe/动态区域预留宽高
- [ ] 字体 preconnect + font-display: swap + 子集化
- [ ] 无大块 Base64 或内联 JSON
- [ ] 静态资源带内容哈希，HTML 不设长缓存
- [ ] 定期清理无用第三方脚本
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [响应式图片]({{ '/posts/html-responsive-images/' | relative_url }}) |
| 卷四 · 本篇 | HTML 性能与资源优化 |
| 卷四 · 后续 | [验证、检查与调试]({{ '/posts/html-validation-tools/' | relative_url }}) · [HTML 与静态站点实践]({{ '/posts/html-static-sites/' | relative_url }}) |
| 相关 | [CSS 性能与调试实践]({{ '/posts/css-performance/' | relative_url }}) · [软件工程可观测性]({{ '/posts/se-observability/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**不测量就优化**。先找瓶颈，别凭感觉。

**所有图都 `loading="lazy"`**。首屏主图会被延迟，LCP 变差。

**图片/iframe 不设尺寸**。布局跳动，CLS 升高。

**大块 Base64 内联进 HTML**。体积涨、不能缓存，改用独立文件。

**第三方脚本长期堆积**。定期审计与清理。

**缓存策略一刀切**。HTML 短缓存，带哈希资源长缓存。

## 小结

HTML 性能优化的主线：**关键资源尽早到，非关键资源不挡路，异步内容预留空间**。

- 用 LCP / CLS / INP 定位真实瓶颈
- 脚本 `defer` / `async`、CSS 精简、图片响应式与懒加载、字体优化
- 图片、iframe、动态区域预留尺寸消除 CLS
- HTML 短缓存，带哈希的静态资源长缓存
- 定期清理第三方脚本与内联冗余

下一篇讲怎么验证 HTML 写得对：校验器、DevTools 与自动化检查。

想深入的话，从这几个地方入手：

- [web.dev: Core Web Vitals](https://web.dev/articles/vitals)
- [MDN：性能指南](https://developer.mozilla.org/zh-CN/docs/Web/Performance/Guides)
- [PageSpeed Insights](https://pagespeed.web.dev/)
