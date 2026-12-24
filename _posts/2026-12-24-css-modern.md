---
title: 现代选择器与容器查询
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 容器查询, 现代CSS]
---

这是「CSS 教程系列」卷四第 1 篇。近几年 CSS 补上了过去必须靠 JavaScript 才能做到的能力：父选择器 `:has()`、原生 CSS 嵌套、`@container` 容器查询、逻辑属性。这篇挑最实用的几个。

## :has()：父选择器

```css
/* 包含选中复选框的卡片高亮 */
.card:has(input:checked) {
  border-color: #2563eb;
  background: #eff6ff;
}

/* 有图片的卡片去掉底部留白 */
.card:has(img) { padding-bottom: 0; }

/* 后面紧跟报错输入框的提示显示 */
.field:has(input:invalid) .error { display: block; }
```

`:has()` 让 CSS 第一次能"根据后代状态选父元素"，过去这类需求只能写 JS 加类。

权重按括号内最重参数计算，也可以用 `:where(:has(...))` 压低权重（卷一第 2 篇）。

## CSS 嵌套

原生 CSS 现在支持类似 Sass 的嵌套：

```css
.card {
  padding: 16px;
  border: 1px solid #ddd;

  & h2 { margin: 0 0 8px; }
  &:hover { border-color: #2563eb; }
  & .meta { color: #666; font-size: .875rem; }
}
```

`&` 代表父选择器。注意：

- 不带 `&` 时默认隐含后代关系：`.card { h2 { ... } }` 等于 `.card h2`
- 嵌套别太深（建议两层以内），否则生成的选择器权重高、难覆盖
- 原生嵌套无需预处理器，现代浏览器已支持

## @container：容器查询

媒体查询看的是**视口宽度**，容器查询看的是**父容器宽度**——组件放到侧栏还是主区，能自己决定怎么排，真正实现组件级响应式。

```css
.card-wrapper {
  container-type: inline-size;   /* 声明为查询容器，监听行向尺寸 */
  container-name: card;          /* 可选命名 */
}

.card { display: grid; gap: 12px; }

@container card (min-width: 420px) {
  .card { grid-template-columns: 120px 1fr; }
}
```

同一张卡片：放在 300px 侧栏里是上下排，放到 600px 主区里自动变成左图右文，不用关心页面整体宽度。

容器查询单位：

| 单位 | 含义 |
| --- | --- |
| `cqw` | 查询容器宽度的 1% |
| `cqh` | 查询容器高度的 1% |
| `cqi` / `cqb` | 行向 / 块向尺寸百分比 |

```css
.card h2 { font-size: clamp(1rem, 4cqw, 1.5rem); }
```

标题字号随**卡片自身宽度**缩放，不随视口。

> 容器查询是组件化设计系统的关键拼图：组件自带响应式规则，放到任何位置都能自适应。

## 逻辑属性

传统 `margin-left` / `width` 基于物理方向，遇到 RTL（从右到左，如阿拉伯语）就要翻一遍。逻辑属性用「行向/块向」表达：

| 物理属性 | 逻辑属性 |
| --- | --- |
| `margin-left` / `margin-right` | `margin-inline-start` / `margin-inline-end` |
| `margin-top` / `margin-bottom` | `margin-block-start` / `margin-block-end` |
| `left` / `right` | `inset-inline-start` / `inset-inline-end` |
| `width` | `inline-size` |
| `height` | `block-size` |
| `border-top-left-radius` | `border-start-start-radius` |

```css
.card {
  margin-inline: auto;          /* 左右 auto，水平居中 */
  padding-block: 1rem;          /* 上下内边距 */
  padding-inline: 1.5rem;       /* 左右内边距 */
}
```

`margin-inline` / `padding-block` 这类简写已经在前面几篇用过，它们与书写模式无关，多语言项目尤其省心。

## 其他值得知道的现代特性

```css
/* 原生颜色混合与相对颜色 */
.btn:hover { background: color-mix(in oklch, var(--brand) 85%, black); }

/* 文本换行平衡 */
h1 { text-wrap: balance; }
p  { text-wrap: pretty; }

/* 滚动吸附 */
.gallery {
  scroll-snap-type: x mandatory;
  overflow-x: auto;
}
.gallery > * { scroll-snap-align: start; }
```

## 浏览器兼容性策略

现代特性大多已被主流浏览器支持，但项目若需兼容旧环境：

- 用 `@supports` 渐进增强：

```css
.card { display: flex; }              /* 兜底 */
@supports (display: grid) {
  .card { display: grid; }
}
```

- 用 [Can I Use](https://caniuse.com/) 查目标浏览器支持度
- 构建工具（如 Vite + Lightning CSS / PostCSS）可按 browserslist 自动加前缀或降级部分语法

## 实战：自带响应式的卡片组件

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>容器查询示例</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: system-ui, sans-serif; padding: 24px; background: #f8fafc; }
    .slot { container-type: inline-size; margin-bottom: 24px; resize: horizontal;
            overflow: auto; border: 2px dashed #cbd5e1; padding: 8px; }
    .card {
      display: grid; gap: 12px; padding: 16px;
      background: #fff; border: 1px solid #e2e8f0; border-radius: 10px;
    }
    .card img { width: 100%; border-radius: 6px; }
    .card h2 { margin: 0 0 6px; font-size: clamp(1rem, 5cqw, 1.4rem); }
    .card p { margin: 0; color: #555; line-height: 1.6; }

    @container (min-width: 420px) {
      .card { grid-template-columns: 140px 1fr; align-items: start; }
    }
    .card:has(img) { border-top: 3px solid #2563eb; }
  </style>
</head>
<body>
  <div class="slot">
    <div class="card">
      <img src="https://placehold.co/300x180" alt="示例图">
      <div><h2>容器自适应卡片</h2><p>拖动虚线框右下角改变宽度，卡片会在单列与双列间自动切换。</p></div>
    </div>
  </div>
</body>
</html>
```

存成 `container.html` 打开，拖动虚线框右下角，观察卡片随**容器**而非视口变化。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前篇 | [transform 与合成层]({{ '/posts/css-transform/' | relative_url }}) |
| 卷四 · 本篇 | 现代选择器与容器查询 |
| 卷四 · 后续 | [CSS 架构与命名]({{ '/posts/css-architecture/' | relative_url }}) · 预处理器与 Tailwind · 性能调试（待发布） |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**`container-type` 忘设**。没有它，`@container` 不会匹配任何容器。

**容器查询里选到了容器自身**。`@container` 只能影响查询容器的**后代**，不能改容器本身。

**CSS 嵌套过深**。权重累积、可读性下降，两层以内为宜。

**`:has()` 权重过高**。用 `:where(:has(...))` 压低，便于覆盖。

**盲目用最新特性**。用 `@supports` 提供兜底，查目标浏览器支持度。

## 小结

- `:has()` 实现父选择器，按后代状态选父元素
- 原生 CSS 嵌套用 `&` 指代父选择器，减少重复
- `@container` + `container-type: inline-size` 让组件按自身容器宽度响应，配合 `cqw` 等容器单位
- 逻辑属性（`margin-inline`、`padding-block`）让样式与书写方向解耦
- 用 `@supports` 渐进增强，兼顾兼容性

下一篇讨论 CSS 架构：项目变大后，怎么组织样式才不失控。

想深入的话，从这几个地方入手：

- [MDN：CSS 容器查询](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_containment/Container_queries)
- [MDN：:has()](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:has)
- [MDN：CSS 嵌套](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_nesting)
