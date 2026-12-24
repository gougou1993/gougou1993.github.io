---
title: 文档流与 display
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 文档流, display]
---

这是「CSS 教程系列」卷二第 1 篇。开始学布局时，最容易困惑的是"为什么两个元素并排/换行了"。答案要先从浏览器的**默认排布规则**说起——文档流。Flexbox 和 Grid 都是在这个基础上更可控的布局系统。

## 什么是文档流

浏览器按 HTML 源码顺序，从上到下、从左到右排元素，这就是**正常文档流（Normal Flow）**。在不加任何布局 CSS 时，所有元素都按默认规则落位：

- 块级元素独占一行，从上往下堆
- 行内元素在一行里从左到右排，排不下才换行

```html
<h1>块级：独占一行</h1>
<p>块级段落，也独占一行</p>
<span>行内 A</span><span>行内 B</span>
```

## display 的三个基础值

| 值 | 行为 | 典型元素 | 能否设宽高 |
| --- | --- | --- | --- |
| `block` | 独占一行，从新行开始 | `div`、`p`、`h1`、`ul`、`section` | 能 |
| `inline` | 与相邻行内元素同排 | `span`、`a`、`em`、`strong` | **不能** |
| `inline-block` | 同行排列但可设宽高 | `img`、`button`、`input` | 能 |

```css
.tag {
  display: inline-block;
  width: 80px;
  height: 24px;
}
```

`inline` 元素设 `width`/`height` 无效，上下 `margin` 也不影响行高；想让行内元素可设尺寸，改成 `inline-block` 或直接用 Flex。

### display: none 与 visibility: hidden

```css
.a { display: none; }          /* 从布局中完全移除，不占空间 */
.b { visibility: hidden; }     /* 看不见，但仍占空间 */
```

`display: none` 的元素及其子元素都不会渲染；`visibility: hidden` 的子元素可用 `visibility: visible` 重新显示。

## 块级元素的自动宽度

块级元素不设 `width` 时默认占满父容器内容区宽度（不是 100% 加 margin，而是自动填充剩余空间）：

```css
.box { margin: 0 20px; }   /* 宽度自动 = 父宽 - 40px，不会溢出 */
```

这也是为什么块级元素配合 `margin: 0 auto` 能水平居中。

## 行内布局的细节

行内元素按行排列，行高由 `line-height` 决定。几件事容易忽略：

- 源码里的换行和空格会被折叠成一个空格，所以 `<span>A</span> <span>B</span>` 之间有间距
- `vertical-align` 控制行内元素与基线的对齐（默认 `baseline`）
- `img` 默认是 `inline`，底部常出现几像素神秘空隙——因为基线对齐，改成 `display: block` 或 `vertical-align: middle` 即可消除

```css
img { display: block; }   /* 消除图片底部空隙，响应式布局常见 */
```

## BFC：块级格式化上下文

**BFC（Block Formatting Context）** 是一块独立的渲染区域，内部布局不影响外部。理解它主要为了两个经典现象：

**1. 子元素 float 导致父元素高度塌陷**

```css
.parent { border: 1px solid; }
.child { float: left; width: 100px; height: 100px; }
```

浮动元素脱离文档流，父元素算不出高度，边框塌成一条线。让父元素建立 BFC 就能包住它：

```css
.parent { display: flow-root; }   /* 现代推荐的 BFC 触发方式 */
```

其他触发方式还有 `overflow: hidden`、`display: inline-block`、`float` 等，但 `flow-root` 语义最明确、无副作用。

**2. 避免与浮动元素重叠**

```css
.sidebar { float: left; width: 200px; }
.content { display: flow-root; }   /* 不与 sidebar 重叠 */
```

> 现代布局里 float 主要用来做文字环绕，多列布局交给 Flex/Grid，BFC 的坑比过去少多了，但排查老代码时仍常遇到。

## 脱离文档流

| 方式 | 效果 |
| --- | --- |
| `float: left/right` | 脱离流但仍影响行内文字环绕 |
| `position: absolute/fixed` | 完全脱离流，不影响其他元素占位 |
| `display: none` | 不渲染，不占位 |

元素脱离流后，原本占的位置被"抽走"，后面的元素会顶上来——这是很多布局错位的根源。卷二第 4 篇会专讲定位。

## 现代 display 值

| 值 | 用途 |
| --- | --- |
| `flex` | 一维弹性布局（卷二第 2 篇） |
| `grid` | 二维网格布局（卷二第 3 篇） |
| `flow-root` | 建立 BFC |
| `contents` | 元素本身不生成盒子，子元素直接参与父布局 |
| `none` | 不渲染 |

`display: contents` 适合"语义上需要包裹标签、视觉上希望子元素直接参与 Grid/Flex"的场景，但注意它可能影响可访问性树（部分浏览器对某些元素有 bug），别滥用。

## 实战：导航条的演进

先用行内块做一版：

```html
<nav class="nav">
  <a href="#">首页</a>
  <a href="#">分类</a>
  <a href="#">关于</a>
</nav>
```

```css
.nav a {
  display: inline-block;
  padding: 8px 14px;
}
```

问题：元素间有源码空格、垂直对齐麻烦、空间分配不灵活。改成 Flex 只要两行：

```css
.nav { display: flex; gap: 8px; align-items: center; }
.nav a { padding: 8px 14px; text-decoration: none; }
```

这就是卷二接下来要讲的：用 Flexbox / Grid 替代靠行内块与 float 硬凑的布局。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 本篇 | 文档流与 display |
| 卷二 · 后续 | [Flexbox 布局]({{ '/posts/css-flexbox/' | relative_url }}) · Grid 布局 · 定位与层叠上下文（待发布） |
| 卷一 · 前篇 | [排版与字体]({{ '/posts/css-typography/' | relative_url }}) |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**给 `inline` 元素设宽高**。无效，改用 `inline-block` 或 Flex 子项。

**图片底部有空隙**。默认基线对齐导致，`display: block` 或 `vertical-align: middle` 解决。

**float 子元素让父元素塌陷**。用 `display: flow-root` 建立 BFC。

**用 `display: none` 想保留占位**。该用 `visibility: hidden`。

**靠 `inline-block` + 负 margin 拼导航**。直接用 Flex + `gap`。

## 小结

- 正常文档流：块级独占一行、行内同行排列
- `display` 决定元素参与布局的方式：`block` / `inline` / `inline-block` / `flex` / `grid` / `flow-root`
- BFC 是独立渲染区域，`display: flow-root` 能包住浮动子元素、避免重叠
- float、绝对定位、`display: none` 会让元素脱离文档流
- 行内元素图片基线空隙、inline 设宽高无效，是新手最常撞的两个坑

理解了默认文档流，就能看清 Flexbox 与 Grid 到底改进了什么。下一篇讲 Flexbox。

想深入的话，从这几个地方入手：

- [MDN：CSS 显示模式](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_display)
- [MDN：块级格式化上下文](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_display/Block_formatting_context)
- [MDN：正常文档流](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_display/Flow_layout)
