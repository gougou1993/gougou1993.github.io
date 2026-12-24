---
title: 脚本与资源加载
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 性能, 资源加载]
---

这是「HTML 教程系列」卷三收官篇。`<script>`、`<link>` 放在哪、带什么属性，直接决定页面多久能显示、多久能交互。理解加载顺序，是前端性能优化的第一课。

## script 的三种加载方式

```html
<!-- 默认：阻塞 HTML 解析，下载并执行完才继续 -->
<script src="/app.js"></script>

<!-- defer：并行下载，HTML 解析完后按顺序执行 -->
<script src="/a.js" defer></script>
<script src="/b.js" defer></script>

<!-- async：并行下载，下载完立刻执行（顺序不保证） -->
<script src="/analytics.js" async></script>
```

| 方式 | 阻塞解析 | 执行时机 | 顺序 | 适合 |
| --- | --- | --- | --- | --- |
| 默认 | 是 | 下载完立即 | 按文档序 | 极少，几乎都该加 defer |
| `defer` | 否 | DOM 解析完、`DOMContentLoaded` 前 | 按文档序 | 依赖 DOM 或彼此有依赖的主脚本 |
| `async` | 否 | 下载完立即 | **不保证** | 独立第三方脚本（统计、广告） |

**主脚本默认用 `defer`**，放在 `<head>` 里即可：不阻塞渲染，且保证 DOM 已就绪、执行顺序稳定。

`type="module"` 的脚本**默认就是 defer**，且自带独立作用域与严格模式：

```html
<script type="module" src="/src/main.js"></script>
```

模块脚本内可直接用 `import` / `export`（见[ JS 模块系统]({{ '/posts/javascript-modules/' | relative_url }})）。

## 内联脚本与执行顺序

```html
<script defer src="/a.js"></script>
<script>
  // ❌ 内联脚本不带 defer，会在 a.js 之前执行
  console.log('可能早于 a.js')
</script>
```

`defer` 只对外链脚本生效，内联脚本会立刻执行。需要按顺序时，要么都放外链加 `defer`，要么监听 `DOMContentLoaded`。

## CSS 加载与阻塞

```html
<link rel="stylesheet" href="/assets/css/main.css">
```

CSS 是**渲染阻塞资源**：浏览器要等 CSS 下载解析完才绘制首屏（避免样式闪动）。所以：

- 关键 CSS 尽量小、尽早放在 `<head>`
- 非关键样式（打印、大组件）可按需加载：

```html
<link rel="stylesheet" href="/print.css" media="print">
```

`media="print"` 让浏览器不阻塞屏幕渲染，只在打印时加载。

## 资源提示（Resource Hints）

| 属性 | 作用 | 适合 |
| --- | --- | --- |
| `preconnect` | 提前建立 DNS/TCP/TLS 连接 | 确定要用的第三方域（字体、CDN） |
| `dns-prefetch` | 只提前解析 DNS | 更轻量的备选 |
| `preload` | 高优先级预取**当前页必需**资源 | 首屏字体、关键图片 |
| `prefetch` | 空闲时预取**下一页可能用**的资源 | 下一个页面的资源 |
| `modulepreload` | 预取 ES 模块及其依赖 | 模块应用 |

```html
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="preload" as="font" type="font/woff2" href="/fonts/main.woff2" crossorigin>
```

`preload` 必须带 `as`（和 `crossorigin` 用于字体），否则浏览器可能重复下载或优先级不对。**别把整站资源都 preload**——什么都高优先级等于没有优先级。

本站 Chirpy 主题就在 `<head>` 里用 `preconnect` 提前连接 Google Fonts 与 jsDelivr CDN。

## defer vs 动态导入

```js
// 首屏不需要的代码，用时再加载
button.addEventListener('click', async () => {
  const { renderChart } = await import('./chart.js')
  renderChart()
})
```

动态 `import()` 实现代码分割，配合打包工具（见[ Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }})）把非首屏逻辑拆出去，比页面一开始就加载全部 JS 更轻。

## 内容安全策略（CSP）

```html
<meta http-equiv="Content-Security-Policy"
      content="default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'">
```

CSP 限制页面能加载和执行哪些来源的资源，能显著缓解 XSS 与恶意注入。生产环境更推荐通过 HTTP 响应头设置（比 meta 更完整，支持 report-only）。

注意：严格 CSP 会挡住内联脚本与 `eval`，需要调整写法或用 nonce/hash 授权。

## 第三方脚本治理

统计、评论、广告脚本常常是性能杀手：

- 只加载真正用到的，定期清理遗留脚本
- 用 `async` 或 `defer`，别让它阻塞解析
- 用 `preconnect` 提前建连
- 评估隐私影响（GDPR/个人信息保护），必要时延迟到用户同意后加载

本站的 GoatCounter 与 giscus 脚本就用了 `async` 与 `data-loading="lazy"`（相关配置过程见[ GitHub Pages 入门与实战]({{ '/posts/github-pages-tutorial/' | relative_url }})）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [模板与 Web Components]({{ '/posts/html-web-components/' | relative_url }}) |
| 卷三 · 本篇 | 脚本与资源加载 |
| 卷四 · 下一篇 | [响应式图片]({{ '/posts/html-responsive-images/' | relative_url }}) |
| 相关 | [Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }}) · [CSS 性能与调试]({{ '/posts/css-performance/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**所有脚本不加 `defer`**。无一例外阻塞解析，主脚本几乎都该加。

**有依赖的脚本用 `async`**。下载顺序不定，执行顺序乱，用 `defer`。

**`preload` 不写 `as`**。浏览器无法正确排优先级，可能重复下载。

**preload 整站资源**。关键资源失去意义，只用于首屏必需。

**内联脚本以为受 `defer` 影响**。`defer` 只对外链生效。

**第三方脚本随便放阻塞位置**。用 `async` + `preconnect`，并定期清理。

## 小结

- 主脚本用 `defer`（并行下载、DOM 就绪后按序执行）；独立第三方脚本用 `async`
- `type="module"` 默认 defer，且自带作用域
- CSS 渲染阻塞，关键样式放 `<head>` 且尽量精简
- `preconnect` 提前建连、`preload` 首屏必需、`prefetch` 下一页资源，别滥用
- 动态 `import()` 做代码分割；CSP 与第三方脚本治理守住安全与性能

卷三收官，卷四进入现代 HTML 与工程实践。

想深入的话，从这几个地方入手：

- [MDN：script 元素](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/script)
- [web.dev: Preload, Prefetch and Priorities](https://web.dev/articles/preload-prefetch-priorities)
- [MDN：CSP](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/CSP)
