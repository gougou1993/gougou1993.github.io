---
title: 圆角、阴影与边框
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 阴影, 边框]
---

这是「CSS 教程系列」卷三第 2 篇。圆角、阴影和边框决定元素的"质感"：卡片浮起来、按钮有边界、输入框聚焦有反馈。这几样用好了页面立刻有层次，用过头则显得廉价。

## 圆角 border-radius

```css
.card { border-radius: 12px; }
.pill { border-radius: 999px; }              /* 胶囊形 */
.avatar { border-radius: 50%; }              /* 圆形 */

/* 分别指定四角：左上 右上 右下 左下 */
.box { border-radius: 8px 8px 0 0; }         /* 只有上方圆角 */
```

支持椭圆圆角，用斜杠分隔水平与垂直半径：

```css
.blob { border-radius: 50% / 30%; }
```

注意：`border-radius` 会裁切背景与内容（除非 `overflow: visible` 配合子内容），卡片圆角配图片时给图片也设圆角或父容器 `overflow: hidden`。

## 阴影 box-shadow

语法：

```css
box-shadow: [inset] offset-x offset-y blur spread color;
```

| 参数 | 说明 |
| --- | --- |
| `inset` | 可选，内阴影 |
| `offset-x` / `offset-y` | 水平/垂直偏移，可为负 |
| `blur` | 模糊半径，越大越柔 |
| `spread` | 扩散半径，可省略 |
| `color` | 颜色，常用带透明度的 `rgb(... / ...)` |

### 常用层次

```css
/* 轻卡片阴影 */
.card { box-shadow: 0 1px 3px rgb(0 0 0 / 8%), 0 4px 12px rgb(0 0 0 / 5%); }

/* 浮起状态 */
.card:hover { box-shadow: 0 8px 24px rgb(0 0 0 / 12%); }

/* 内阴影（凹陷感） */
.inset { box-shadow: inset 0 2px 4px rgb(0 0 0 / 10%); }

/* 聚焦环 */
input:focus-visible { box-shadow: 0 0 0 3px rgb(37 99 235 / 35%); }
```

**多层阴影**用逗号分隔，第一层在最上；把小而实的阴影叠大而柔的，比单层大模糊更自然。

现代的属性级写法 `box-shadow-color` / `box-shadow-blur` 等也能单独调某层，便于做主题，但兼容性按项目确认。

### 性能考量

`box-shadow` 的模糊半径大、元素多时，绘制成本不低。滚动区域里大量卡片叠重阴影可能掉帧：

- 用较小 blur、低透明度，避免纯黑大模糊
- 交互时平滑过渡阴影（配合卷三第 3 篇 `transition`）
- 极重场景可用伪元素 + `filter: blur()` 或预渲染图片

## text-shadow

```css
.title { text-shadow: 0 1px 2px rgb(0 0 0 / 30%); }
```

文字阴影适合提升浅色文字在图片上的可读性，别拿它做发光字 Stack 太深。

## 边框 border

```css
.box { border: 1px solid #e2e8f0; }
.dashed { border: 2px dashed #94a3b8; }
```

### outline 与 border 的区别

```css
button:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

| | `border` | `outline` |
| --- | --- | --- |
| 占布局空间 | 是（影响尺寸） | 否（画在盒子外） |
| 跟随圆角 | 是 | 现代浏览器跟随 |
| 用途 | 装饰与结构 | 焦点指示、可访问性 |

**永远不要 `outline: none` 而不给替代焦点样式**——键盘用户会失去焦点位置。用 `:focus-visible` 配一个清晰的 outline 或 box-shadow 环。

### 特殊边框技巧

```css
/* 半透明边框不露出底色 */
.card {
  background: #fff;
  background-clip: padding-box;
  border: 3px solid rgb(37 99 235 / 30%);
}

/* 渐变边框 */
.gradient-border {
  border: 2px solid transparent;
  background:
    linear-gradient(#fff, #fff) padding-box,
    linear-gradient(90deg, #2563eb, #9333ea) border-box;
}
```

`background-clip: padding-box` 让白底只铺到内边距，边框区域露出下面的渐变——这是渐变边框的经典做法。

## 分隔线与内部边框

卡片列表里，给每一行加边框容易在两端或相邻处叠成双线。常用技巧：

```css
.list > * + * { border-top: 1px solid #eee; }
```

`> * + *` 选中"除第一个之外的每个直接子元素"，只在元素之间画一条线，不多不少。

## 实战：一张有层次的卡片

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>层次示例</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: system-ui, sans-serif; background: #f8fafc;
           display: grid; place-items: center; min-height: 100vh; margin: 0; }
    .card {
      width: 320px; padding: 24px; border-radius: 16px;
      background: #fff;
      border: 1px solid #e2e8f0;
      box-shadow: 0 1px 2px rgb(15 23 42 / 5%), 0 8px 24px rgb(15 23 42 / 8%);
      transition: transform .2s, box-shadow .2s;
    }
    .card:hover {
      transform: translateY(-2px);
      box-shadow: 0 4px 8px rgb(15 23 42 / 6%), 0 16px 32px rgb(15 23 42 / 12%);
    }
    .badge { display: inline-block; padding: 2px 10px; border-radius: 999px;
             background: #dbeafe; color: #1d4ed8; font-size: .75rem; }
    h2 { margin: 12px 0 8px; }
    p { margin: 0; color: #475569; line-height: 1.6; }
    button { margin-top: 16px; padding: 8px 16px; border: none; border-radius: 8px;
             background: #2563eb; color: #fff; cursor: pointer; }
    button:focus-visible { outline: 2px solid #2563eb; outline-offset: 2px; }
  </style>
</head>
<body>
  <div class="card">
    <span class="badge">推荐</span>
    <h2>有层次的卡片</h2>
    <p>圆角、细边框与双层柔和阴影组合，悬停时轻微浮起并加深阴影。</p>
    <button>了解更多</button>
  </div>
</body>
</html>
```

存成 `shadows.html` 打开，悬停观察层次变化。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [背景、渐变与遮罩]({{ '/posts/css-backgrounds/' | relative_url }}) |
| 卷三 · 本篇 | 圆角、阴影与边框 |
| 卷三 · 后续 | [过渡与关键帧动画]({{ '/posts/css-transitions/' | relative_url }}) · transform（待发布） |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**`outline: none` 不补焦点样式**。键盘用户找不到焦点，务必给 `:focus-visible` 替代方案。

**阴影过重、blur 过大**。层次靠"小而实 + 大而柔"的组合，不是单层大黑影。

**圆角配图片露直角**。父容器 `overflow: hidden` 或给图片也设圆角。

**列表每项四边加边框**。出现双线，用 `> * + *` 只画分隔线。

**半透明边框被背景透出**。加 `background-clip: padding-box`。

## 小结

- `border-radius` 做圆角、胶囊与圆形，会裁切背景
- `box-shadow` 支持偏移、模糊、扩散、内阴影与多层叠加；大面积重阴影影响性能
- `outline` 不占布局，专用于焦点提示，别随便去掉
- 渐变边框用 `border: transparent` + 双层 `background` + `background-clip` 实现

下一篇讲过渡与关键帧动画，让这些视觉属性随时间变化。

想深入的话，从这几个地方入手：

- [MDN：box-shadow](https://developer.mozilla.org/zh-CN/docs/Web/CSS/box-shadow)
- [MDN：border-radius](https://developer.mozilla.org/zh-CN/docs/Web/CSS/border-radius)
- [MDN：outline](https://developer.mozilla.org/zh-CN/docs/Web/CSS/outline)
