---
title: 盒模型与尺寸
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 盒模型, 布局]
---

这是「CSS 教程系列」卷一第 3 篇。页面上每个元素都是一个矩形盒子。盒模型规定了盒子的尺寸由哪几部分组成——它是理解布局、间距、溢出的地基。

## 盒子的四层

```text
┌──────────────── margin ────────────────┐
│  ┌──────────── border ─────────────┐   │
│  │  ┌──────── padding ────────┐    │   │
│  │  │                         │    │   │
│  │  │       content           │    │   │
│  │  │                         │    │   │
│  │  └─────────────────────────┘    │   │
│  └─────────────────────────────────┘   │
└───────────────────────────────────────┘
```

从内到外：

| 层 | 属性 | 说明 |
| --- | --- | --- |
| 内容 | `width` / `height` | 文本、图片等内容区域 |
| 内边距 | `padding` | 内容与边框之间的空间，透明，算进元素背景 |
| 边框 | `border` | 围绕 padding 的线 |
| 外边距 | `margin` | 盒子与其他元素之间的空间，透明 |

## content-box 与 border-box

`box-sizing` 决定 `width` 指的是哪一层：

```css
.box-a { box-sizing: content-box; width: 200px; padding: 20px; border: 2px solid; }
/* 实际宽度 = 200 + 20*2 + 2*2 = 244px */

.box-b { box-sizing: border-box; width: 200px; padding: 20px; border: 2px solid; }
/* 实际宽度 = 200px（内容区自动缩到 156px） */
```

**几乎每个项目都该在全局设 `border-box`**：

```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

原因很实际：设计稿说"这个卡片宽 300px"，用 `content-box` 加了 padding 后实际变成 340px，布局全乱；`border-box` 让 `width` 就是肉眼看到的宽度。

## padding 与 margin 的写法

```css
.box {
  padding: 10px;              /* 四边都 10px */
  padding: 10px 20px;         /* 上下 10px，左右 20px */
  padding: 10px 20px 30px;    /* 上 / 左右 / 下 */
  padding: 10px 20px 30px 40px; /* 上 右 下 左（顺时针） */
  margin-top: 16px;
  margin-inline: auto;        /* 逻辑属性：左右 auto，常用于居中 */
}
```

`margin: 0 auto` 是块级元素水平居中的经典写法（前提是有明确宽度）。

## margin 折叠（Collapsing）

**相邻的垂直 margin 会合并成一个**，取较大值，而不是相加：

```html
<div class="a">A</div>
<div class="b">B</div>
```

```css
.a { margin-bottom: 20px; }
.b { margin-top: 30px; }
```

A 与 B 之间的距离是 **30px**，不是 50px。

折叠只发生在**垂直方向**的普通流块级元素之间；`flex` / `grid` 容器内的子项、行内元素、创建了 BFC 的容器之间**不折叠**。

控制折叠的实用手段：

- 统一只用一个方向的 margin（如"只设 `margin-bottom`"）
- 用 `gap` 控制间距（Flex/Grid 推荐）
- 用 `padding` 代替容器边缘的 margin

## 溢出：overflow

内容超出盒子时：

```css
.box {
  width: 200px;
  height: 100px;
  overflow: visible;  /* 默认，溢出照常显示 */
  /* overflow: hidden;    裁剪，不显示滚动条 */
  /* overflow: auto;      需要时才出滚动条（推荐） */
  /* overflow: scroll;    始终显示滚动条 */
}
```

`overflow-x` / `overflow-y` 可分别控制。长文本溢出用 `text-overflow: ellipsis`：

```css
.ellipsis {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

## 最小/最大尺寸

```css
img { max-width: 100%; height: auto; }  /* 响应式图片，不超出容器 */
.card { min-width: 240px; max-width: 600px; width: 100%; }
```

`max-width: 100%` 是让图片自适应容器的必备规则，几乎所有响应式站点都会写。

## 单位与百分比的参照

| 单位 | 参照 |
| --- | --- |
| `px` | 绝对像素（CSS 像素，非物理像素） |
| `%` 宽度 | 父元素内容区宽度 |
| `%` 高度 | 父元素**明确指定**的高度；父元素高度 auto 时不生效 |
| `em` | 当前元素 `font-size` |
| `rem` | 根元素 `html` 的 `font-size` |
| `vw` / `vh` | 视口宽/高的 1% |

`width: 50%` 很好理解，但 `height: 50%` 在父元素没设高度时经常"没反应"——这是盒模型最常见的困惑之一。卷二讲 Flexbox 与 Grid 时会出现更可靠的高度分配方式。

## 实战：一张不跑版的卡片

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>盒模型示例</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; }
    body { font-family: system-ui, sans-serif; margin: 40px; background: #f5f5f5; }
    .card {
      width: 300px;
      padding: 20px;
      border: 1px solid #ddd;
      border-radius: 8px;
      background: #fff;
      box-shadow: 0 2px 8px rgba(0,0,0,.06);
    }
    .card img { max-width: 100%; height: auto; border-radius: 4px; }
    .card h2 { margin: 12px 0 8px; font-size: 1.2rem; }
    .card p { margin: 0; color: #555; line-height: 1.6; }
  </style>
</head>
<body>
  <div class="card">
    <img src="https://placehold.co/600x300" alt="示例图">
    <h2>卡片标题</h2>
    <p>宽度 300px 包含 padding 与 border，内容区自动收缩，不会出现意外溢出。</p>
  </div>
</body>
</html>
```

存成 `box.html` 打开，在 DevTools 里点 `.card`，能直观看到四层盒子的尺寸标注。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [选择器与优先级]({{ '/posts/css-selectors/' | relative_url }}) |
| 卷一 · 本篇 | 盒模型与尺寸 |
| 卷一 · 后续 | 颜色、单位与自定义属性、排版与字体（待发布） |
| 卷二 · 下一篇 | 文档流与 display（待发布） |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**忘设 `box-sizing: border-box`**。加 padding 后元素变宽，布局错位。

**给子元素设 `height: 50%` 却发现无效**。父元素必须有明确高度，或改用 Flex/Grid。

**相邻块元素的垂直 margin 相加**。它们会折叠取最大值，用 `gap` 或单一方向 margin 规避。

**`overflow: hidden` 当万能修复**。会裁剪阴影、下拉菜单和 focus 轮廓，先查清溢出原因。

**用 `margin` 撑容器内部间距**。容器内部用 `padding`，元素之间用 `gap` 或 margin。

## 小结

- 每个元素是 content → padding → border → margin 四层盒子
- **全局设 `box-sizing: border-box`**，让 `width` 等于肉眼宽度
- 垂直相邻 margin 会折叠取最大值；Flex/Grid 内不折叠
- `overflow: auto` 按需出滚动条，`max-width: 100%` 让图片自适应
- 百分比宽度参照父元素内容区；百分比高度需父元素有明确高度

盒模型讲清了"一个元素占多大地方"。卷二开始讲"多个元素怎么排"——从文档流到 Flexbox 和 Grid。

想深入的话，从这几个地方入手：

- [MDN：盒模型](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_box_model/Introduction_to_the_CSS_box_model)
- [MDN：box-sizing](https://developer.mozilla.org/zh-CN/docs/Web/CSS/box-sizing)
- [MDN：边距折叠](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_box_model/Mastering_margin_collapsing)
