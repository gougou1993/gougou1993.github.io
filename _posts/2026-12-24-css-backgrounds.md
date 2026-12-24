---
title: 背景、渐变与遮罩
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 背景, 渐变]
---

这是「CSS 教程系列」卷三第 1 篇。背景不只是填个颜色：可以叠多层、画渐变、裁切到文字或边框，再配合遮罩做复杂视觉效果。这篇把常用背景能力理清楚。

## background 简写与多层背景

```css
.hero {
  background:
    linear-gradient(rgb(0 0 0 / 40%), rgb(0 0 0 / 40%)),
    url("/images/hero.jpg") center / cover no-repeat;
}
```

**多层背景用逗号分隔，第一层在最上面**。常见用途：在图片上压一层半透明渐变，让白色文字更清晰。

单层简写顺序：

```css
background: [image] [position] / [size] [repeat] [attachment] [origin] [clip] [color];
```

`position / size` 中间的斜杠不能省：`center / cover`。

### 常用属性

| 属性 | 作用 | 常用值 |
| --- | --- | --- |
| `background-color` | 底色 | `#fff`、`var(--bg)` |
| `background-image` | 图片或渐变 | `url(...)`、`linear-gradient(...)` |
| `background-size` | 尺寸 | `cover`、`contain`、`100% auto` |
| `background-position` | 位置 | `center`、`top right`、`50% 30%` |
| `background-repeat` | 重复 | `no-repeat`、`repeat-x` |
| `background-attachment` | 是否随滚动 | `scroll`、`fixed`（移动端慎用） |

`cover` 填满容器并裁切，`contain` 完整显示可能留白；两者按场景选。

## 渐变

### 线性渐变

```css
.box {
  background: linear-gradient(to right, #2563eb, #9333ea);
  /* 角度写法：0deg 向上，90deg 向右 */
  background: linear-gradient(135deg, #2563eb 0%, #9333ea 100%);
}
```

多个色标可以做双色/三色过渡，色标后跟百分比指定位置。

### 径向渐变

```css
.glow {
  background: radial-gradient(circle at 50% 30%, #fff 0%, #e2e8f0 60%, #cbd5e1 100%);
}
```

适合光晕、聚光灯效果。

### 锥形渐变

```css
.color-wheel {
  background: conic-gradient(red, yellow, lime, aqua, blue, magenta, red);
  border-radius: 50%;
}
```

做饼图、色环很顺手，不必上 Canvas。

### 重复渐变

```css
.stripes {
  background: repeating-linear-gradient(
    45deg, #eee 0 10px, #fff 10px 20px
  );
}
```

色标支持简写区间 `#eee 0 10px`，表示从 0 到 10px 都是该色。

## background-clip 与文字渐变

```css
.gradient-text {
  background: linear-gradient(90deg, #2563eb, #9333ea);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}
```

把渐变裁到文字形状，再让文字本身透明，就露出渐变色。注意必须设 `color: transparent`，否则看不到效果。

`background-clip` 还可取 `border-box`（默认，铺到边框下）、`padding-box`、`content-box`，控制背景铺到哪一层。

## background-origin

决定 `background-position` 从哪一层算起：

```css
.box {
  background-origin: padding-box;  /* 默认 */
  /* border-box / content-box */
}
```

## 遮罩（mask）

`mask` 用一张"透明度图"决定元素哪些部分可见：

```css
.fade-edge {
  -webkit-mask-image: linear-gradient(to bottom, #000 70%, transparent 100%);
  mask-image: linear-gradient(to bottom, #000 70%, transparent 100%);
}
```

黑色（不透明）区域显示，透明区域隐藏。效果：长列表底部渐隐，提示"还有更多内容"。

图片遮罩同理：

```css
.shaped {
  mask: url("/shapes/star.svg") center / contain no-repeat;
}
```

`mask` 在某些浏览器仍需 `-webkit-` 前缀，两者一起写更稳。

## 实战：带暗角与文字渐变的封面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>背景示例</title>
  <style>
    * { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, sans-serif; padding: 40px; }
    .cover {
      max-width: 640px; height: 260px; border-radius: 16px;
      display: grid; place-items: center;
      background:
        radial-gradient(circle at 20% 20%, rgb(37 99 235 / 50%), transparent 60%),
        linear-gradient(135deg, #0f172a, #1e1b4b);
      color: #fff; text-align: center;
    }
    .cover h1 {
      margin: 0; font-size: 2.5rem;
      background: linear-gradient(90deg, #93c5fd, #f0abfc);
      -webkit-background-clip: text; background-clip: text;
      color: transparent;
    }
    .cover p { opacity: .8; }
    .fade-list {
      max-width: 640px; margin-top: 24px; max-height: 120px; overflow: auto;
      -webkit-mask-image: linear-gradient(to bottom, #000 65%, transparent);
      mask-image: linear-gradient(to bottom, #000 65%, transparent);
    }
  </style>
</head>
<body>
  <div class="cover">
    <div><h1>渐变封面</h1><p>多层背景 + 文字渐变</p></div>
  </div>
  <div class="fade-list">
    <p>第一行</p><p>第二行</p><p>第三行</p><p>第四行</p><p>第五行</p>
  </div>
</body>
</html>
```

存成 `backgrounds.html` 打开看效果。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 本篇 | 背景、渐变与遮罩 |
| 卷三 · 后续 | [圆角、阴影与边框]({{ '/posts/css-shadows/' | relative_url }}) · 过渡与关键帧动画 · transform（待发布） |
| 卷二 · 前篇 | [响应式设计与媒体查询]({{ '/posts/css-responsive/' | relative_url }}) |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**多层背景顺序写反**。第一层在最上，半透明遮罩要写在图片前面。

**`background-size: cover` 忘写 `no-repeat`**。默认重复，配合 cover 通常没问题，但显式写更清楚。

**文字渐变忘设 `color: transparent`**。看不到渐变。

**`background-attachment: fixed` 用在中屏移动端**。iOS 表现异常且影响滚动性能，用普通背景或伪元素替代。

**`mask` 只写标准属性**。补 `-webkit-mask-image` 兼容 Safari。

## 小结

- 多层背景逗号分隔，第一层在最上；`position / size` 用斜杠连接
- 渐变分 `linear-gradient`、`radial-gradient`、`conic-gradient` 与 `repeating-*` 四种
- `background-clip: text` + `color: transparent` 实现文字渐变
- `mask-image` 用透明度图控制可见区域，适合渐隐与异形

下一篇讲圆角、阴影与边框——让元素有层次感的三件套。

想深入的话，从这几个地方入手：

- [MDN：CSS 背景与边框](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_backgrounds_and_borders)
- [MDN：使用 CSS 渐变](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_images/Using_CSS_gradients)
- [MDN：CSS 遮罩](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_masking)
