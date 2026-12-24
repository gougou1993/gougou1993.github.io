---
title: Flexbox 布局
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, Flexbox, 布局]
---

这是「CSS 教程系列」卷二第 2 篇。Flexbox 是**一维布局**系统：沿一条轴（横向或纵向）排布子项，天然擅长对齐、等分、伸缩和居中。导航栏、按钮组、卡片行、垂直居中，几乎都是它的主场。

## 启用 Flex

```css
.container {
  display: flex;
  gap: 12px;          /* 子项间距，不产生外边距折叠 */
}
```

设为 `flex` 后，直接子元素成为 **flex 项目（flex item）**，默认沿水平方向从左到右排。

### 主轴与交叉轴

```text
flex-direction: row（默认）
  主轴：左 ──────────────→ 右
  交叉轴：上 ↓ 下

flex-direction: column
  主轴：上 ↓ 下
  交叉轴：左 ───────────→ 右
```

**所有对齐属性都基于这两条轴**，分清主轴和交叉轴，Flexbox 就懂了一半。

## 容器属性

| 属性 | 作用 | 常用值 |
| --- | --- | --- |
| `flex-direction` | 主轴方向 | `row` / `column` / `row-reverse` / `column-reverse` |
| `flex-wrap` | 是否换行 | `nowrap`（默认）/ `wrap` |
| `justify-content` | 主轴对齐 | `flex-start` / `center` / `flex-end` / `space-between` / `space-around` / `space-evenly` |
| `align-items` | 交叉轴对齐 | `stretch`（默认）/ `center` / `flex-start` / `flex-end` / `baseline` |
| `align-content` | 多行时在交叉轴的分布 | 仅 `wrap` 且有多行时生效 |
| `gap` | 子项间距 | `12px` / `1rem 2rem`（行列分别设） |

### 居中：两行搞定

```css
.center {
  display: flex;
  justify-content: center;  /* 主轴居中 */
  align-items: center;      /* 交叉轴居中 */
}
```

这就是经典的"Flex 垂直水平居中"，比过去 `position: absolute` + `transform` 或表格布局简洁得多。

### space-between 与 gap

```css
.header {
  display: flex;
  justify-content: space-between;  /* 首尾贴边，中间均分 */
  align-items: center;
}
```

`gap` 与 `justify-content` 可以配合：gap 保证最小间距，space-between 分配剩余空间。

## 子项属性

| 属性 | 作用 |
| --- | --- |
| `flex-grow` | 剩余空间分配比例，默认 0（不伸展） |
| `flex-shrink` | 空间不足时收缩比例，默认 1 |
| `flex-basis` | 分配前的初始主轴尺寸，默认 `auto` |
| `flex` | 上面三个的简写：`flex: grow shrink basis` |
| `align-self` | 单个项目覆盖容器的 `align-items` |
| `order` | 视觉顺序，默认 0 |

### 常用 flex 简写

```css
.item { flex: 1; }        /* = flex: 1 1 0%，等分剩余空间 */
.item { flex: auto; }     /* = flex: 1 1 auto，按内容大小参与等分 */
.item { flex: none; }     /* = flex: 0 0 auto，不伸不缩，保持原尺寸 */
```

一个常见场景：侧栏固定宽度，主内容占满剩余：

```css
.layout { display: flex; }
.sidebar { flex: 0 0 240px; }
.main { flex: 1; min-width: 0; }
```

`min-width: 0` 很重要：Flex 子项默认 `min-width: auto`，长内容（代码块、长 URL）可能撑破容器不让收缩，设 `min-width: 0` 才允许它缩。

## 常见模式

### 等分卡片

```css
.cards { display: flex; gap: 16px; }
.card { flex: 1; }
```

### 固定 + 自适应

```css
.toolbar { display: flex; gap: 8px; }
.toolbar .title { flex: none; }
.toolbar .spacer { flex: 1; }   /* 把右侧按钮推到最右 */
```

### 换行卡片

```css
.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
```

`flex-wrap: wrap` 让子项排不下时自动换到下一行，标签组、按钮组常用。

### 垂直排列表单

```css
.form { display: flex; flex-direction: column; gap: 12px; }
```

方向变成 `column` 后，主轴是纵向，`justify-content` 控制纵向分布，`align-items` 控制横向对齐——别记混。

## 一个完整例子

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>Flexbox 示例</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: system-ui, sans-serif; margin: 0; }
    .navbar {
      display: flex; align-items: center; gap: 16px;
      padding: 12px 24px; background: #1e293b; color: #fff;
    }
    .brand { font-weight: 700; flex: none; }
    .spacer { flex: 1; }
    .navbar a { color: #cbd5e1; text-decoration: none; }
    .navbar a:hover { color: #fff; }
    .layout { display: flex; min-height: 80vh; }
    .sidebar { flex: 0 0 220px; background: #f1f5f9; padding: 20px; }
    .main { flex: 1; min-width: 0; padding: 20px; }
    .card { padding: 16px; border: 1px solid #e2e8f0; border-radius: 8px; }
  </style>
</head>
<body>
  <nav class="navbar">
    <span class="brand">My Site</span>
    <span class="spacer"></span>
    <a href="#">首页</a><a href="#">分类</a><a href="#">关于</a>
  </nav>
  <div class="layout">
    <aside class="sidebar">固定宽度侧栏 220px</aside>
    <main class="main">
      <div class="card">主内容占满剩余空间，随视口伸缩</div>
    </main>
  </div>
</body>
</html>
```

存成 `flexbox.html` 打开，拖动窗口宽度观察伸缩效果。

## Flexbox 与 Grid 怎么选

| 场景 | 选 |
| --- | --- |
| 一行/一列的元素对齐与分布 | Flexbox |
| 导航栏、工具栏、按钮组 | Flexbox |
| 固定侧栏 + 自适应主内容 | Flexbox |
| 整页二维结构、规则行列网格 | Grid |
| 卡片网格（多行多列同时控制） | Grid |

一句话：**一维用 Flex，二维用 Grid**。两者可以嵌套配合，卷二第 3 篇讲 Grid。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [文档流与 display]({{ '/posts/css-document-flow/' | relative_url }}) |
| 卷二 · 本篇 | Flexbox 布局 |
| 卷二 · 后续 | [Grid 布局]({{ '/posts/css-grid/' | relative_url }}) · 定位与层叠上下文 · 响应式（待发布） |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**主轴交叉轴记混**。设了 `flex-direction: column` 后，`justify-content` 管纵向、`align-items` 管横向。

**长内容撑破 Flex 子项**。给自适应子项加 `min-width: 0`（纵向加 `min-height: 0`）。

**用 `margin: auto` 硬凑对齐**。优先用 `justify-content` 与 `gap`，语义更清楚。

**`align-content` 不生效**。它只在 `flex-wrap: wrap` 且有多行时起作用，单行用 `align-items`。

**用 `flex: 1` 却期望保持内容宽度**。`flex: 1` 会把 `flex-basis` 设为 0 强制等分；想按内容大小伸展用 `flex: auto`。

## 小结

- `display: flex` 让子项沿主轴排列；`flex-direction` 决定主轴方向
- `justify-content` 管主轴对齐，`align-items` 管交叉轴对齐，`gap` 管间距
- 子项用 `flex: 1` 伸展、`flex: none` 固定、`flex: 0 0 240px` 定宽不缩
- 自适应子项加 `min-width: 0` 防止长内容撑破
- 一维布局用 Flexbox，记住这句就不容易选错

下一篇讲二维布局的 Grid，把整页结构也纳入掌控。

想深入的话，从这几个地方入手：

- [MDN：Flexbox 完整指南](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_flexible_box_layout/Complete_guide)
- [Flexbox Froggy](https://flexboxfroggy.com/)——游戏化练习
- [CSS Tricks: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
