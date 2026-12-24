---
title: 响应式设计与媒体查询
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 响应式, 媒体查询]
---

这是「CSS 教程系列」卷二收官篇。页面要在手机、平板、桌面都好用，靠的是响应式设计。核心手段有三样：流式布局、媒体查询、以及现代 CSS 的 `clamp()` 与容器查询（后者卷四细讲）。

## 响应式的基本思路

```text
小屏：单列纵向堆叠，内容优先
中屏：适度分栏
大屏：多列展开，利用空间
```

优先让布局**自然适应**（Flex 换行、Grid `auto-fit`、`max-width: 100%`），只在结构确实需要改变时才用媒体查询。这样断点少、维护轻。

## 视口与 meta

移动端必须加 viewport 声明，否则浏览器会按桌面宽度（约 980px）缩放页面：

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

`width=device-width` 让布局视口等于设备宽度，`initial-scale=1` 禁止初始缩放。

## 媒体查询语法

```css
/* 屏幕宽度不超过 640px 时生效 */
@media (max-width: 640px) {
  .layout { grid-template-columns: 1fr; }
}

/* 屏幕宽度至少 768px 时生效 */
@media (min-width: 768px) {
  .cards { grid-template-columns: repeat(3, 1fr); }
}

/* 区间 */
@media (min-width: 768px) and (max-width: 1024px) {
  .sidebar { width: 200px; }
}
```

### 移动优先（推荐）

**先写小屏基础样式，再用 `min-width` 逐级增强**：

```css
/* 默认：手机单列 */
.cards { display: grid; gap: 16px; grid-template-columns: 1fr; }

/* 平板起两列 */
@media (min-width: 640px) {
  .cards { grid-template-columns: repeat(2, 1fr); }
}

/* 桌面起三列 */
@media (min-width: 1024px) {
  .cards { grid-template-columns: repeat(3, 1fr); }
}
```

相比 `max-width` 一路做减法，`min-width` 做加法更符合渐进增强，代码也更短、覆盖更少。

### 断点怎么定

别按具体设备型号列一堆断点（iPhone 375、iPad 768……），而按**内容何时撑不住**来定：拖动窗口，看布局在哪一宽度开始别扭，就在那里设断点。常用起点 640 / 768 / 1024 / 1280px。

## 其他媒体特性

```css
/* 深浅色偏好 */
@media (prefers-color-scheme: dark) {
  :root { --bg: #111; --text: #eee; }
}

/* 减少动效（可访问性） */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}

/* 打印样式 */
@media print {
  .nav, .sidebar, .footer { display: none; }
  body { color: #000; background: #fff; }
}

/* 横竖屏 */
@media (orientation: landscape) { ... }
```

`prefers-reduced-motion` 尤其重要：部分用户对动画敏感，尊重这个设置是好习惯（卷三第 13 篇会再提）。

## 减少媒体查询的现代写法

很多"响应式"其实不需要断点：

```css
/* 卡片自动适配，零媒体查询 */
.cards {
  display: grid;
  gap: 16px;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
}

/* 字号随视口平滑缩放 */
h1 { font-size: clamp(1.5rem, 4vw, 3rem); }

/* 容器宽度自适应 */
img, video { max-width: 100%; height: auto; }
```

把这三招用上，大部分页面只需少数几个断点处理结构性变化（如侧栏挪位置、导航折叠）。

## 流式间距与排版

```css
:root {
  --space: clamp(1rem, 3vw, 2rem);
}
.section { padding: var(--space); }
```

间距随视口平滑变化，不必每个断点重设一堆数值。

## 移动端交互细节

- **点击目标至少 44×44px**（触摸友好）
- 表单输入框字号至少 `16px`，否则 iOS Safari 会自动放大页面
- 避免依赖 `:hover` 暴露关键操作（触屏没有 hover）
- 长表格用 `overflow-x: auto` 包裹，别让整页横向滚动

```css
.table-scroll { overflow-x: auto; }
input, textarea, select { font-size: 1rem; }
```

## 测试响应式

1. 浏览器 DevTools 的设备工具栏切换宽度与 DPR
2. 拖窗口到极窄（320px）和极宽（1920px）看是否溢出
3. 用 `document.documentElement.scrollWidth > window.innerWidth` 查横向溢出
4. 真机测试触摸、键盘弹出、竖横屏切换

## 实战：完整响应式页面骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>响应式示例</title>
  <style>
    * { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, sans-serif; }
    .page {
      display: grid;
      gap: 16px;
      padding: clamp(12px, 3vw, 32px);
      grid-template-columns: 1fr;
      grid-template-areas: "header" "main" "sidebar" "footer";
    }
    header { grid-area: header; background: #1e293b; color: #fff; padding: 16px; border-radius: 8px; }
    main { grid-area: main; }
    aside { grid-area: sidebar; background: #f1f5f9; padding: 16px; border-radius: 8px; }
    footer { grid-area: footer; text-align: center; color: #666; }
    .cards { display: grid; gap: 16px;
             grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); }
    .card { padding: 16px; border: 1px solid #e2e8f0; border-radius: 8px; }
    h1 { font-size: clamp(1.5rem, 4vw, 2.5rem); margin: 0; }

    @media (min-width: 768px) {
      .page {
        grid-template-columns: 220px 1fr;
        grid-template-areas:
          "header header"
          "sidebar main"
          "footer footer";
      }
    }
  </style>
</head>
<body>
  <div class="page">
    <header><h1>响应式博客</h1></header>
    <main>
      <div class="cards">
        <div class="card">文章卡片 1</div>
        <div class="card">文章卡片 2</div>
        <div class="card">文章卡片 3</div>
      </div>
    </main>
    <aside>小屏时排到主内容下方，大屏回到左侧</aside>
    <footer>© 2026</footer>
  </div>
</body>
</html>
```

存成 `responsive.html`，拖动窗口看断点切换与卡片自动列数。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [定位与层叠上下文]({{ '/posts/css-positioning/' | relative_url }}) |
| 卷二 · 本篇 | 响应式设计与媒体查询 |
| 卷三 · 下一篇 | 背景、渐变与遮罩（待发布） |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

> 卷二「布局」五篇到此完成：文档流 → Flexbox → Grid → 定位 → 响应式。

## 踩坑与最佳实践

**忘加 viewport meta**。移动端按 980px 缩放，媒体查询全部错位。

**按设备型号堆断点**。按内容何时撑不住定断点。

**移动端输入框小于 16px**。iOS 聚焦时自动放大页面。

**关键操作只靠 `:hover`**。触屏设备没有 hover。

**大段横向溢出**。图片加 `max-width: 100%`，表格包 `overflow-x: auto`。

**所有尺寸都写死 px**。用 `clamp()`、`rem`、`auto-fit` 让布局自然流动。

## 小结

响应式设计 = 流式布局打底 + 少量媒体查询处理结构变化：

- 必加 `<meta name="viewport">`
- 移动优先：默认小屏，`min-width` 逐级增强
- 断点按内容定，不按设备定
- `auto-fit + minmax`、`clamp()`、`max-width: 100%` 能省掉大量媒体查询
- 尊重 `prefers-reduced-motion` 与触摸交互细节

卷二布局讲完，卷三进入视觉与动效：渐变、阴影、过渡、动画与 transform。

想深入的话，从这几个地方入手：

- [MDN：响应式设计](https://developer.mozilla.org/zh-CN/docs/Learn/CSS/CSS_layout/Responsive_Design)
- [MDN：媒体查询](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_media_queries)
- [web.dev: Responsive Design](https://web.dev/articles/responsive-web-design)
