---
title: transform 与合成层
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, transform, 性能]
---

这是「CSS 教程系列」卷三收官篇。前面说"动画优先用 transform 和 opacity"，这篇解释为什么：它们能留在**合成层**，不触发布局与重绘。同时把 transform 的常用函数与坑讲清。

## transform 常用函数

```css
.box { transform: translateX(20px); }
.box { transform: translate(20px, -10px); }
.box { transform: scale(1.2); }
.box { transform: rotate(45deg); }
.box { transform: skewX(10deg); }
```

可以组合多个函数，**从左到右依次应用**：

```css
.box { transform: translate(-50%, -50%) rotate(15deg); }
```

注意顺序影响结果：先旋转再平移，和先平移再旋转，落点不同。

### 独立变换属性（现代写法）

```css
.box {
  translate: 20px -10px;
  scale: 1.2;
  rotate: 15deg;
}
```

独立属性更容易单独过渡其中一项，也不必重复写整串 transform。

### transform-origin

变换默认以元素中心为原点，可以改：

```css
.menu { transform-origin: top left; }
```

下拉菜单从左上角展开、门绕边缘旋转，都靠它。

## 绝对定位居中

```css
.modal {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
}
```

先移到视口中心，再回退自身宽高的一半，尺寸未知也能居中。现代更简洁的写法：

```css
.modal {
  position: absolute;
  inset: 0;
  margin: auto;
  width: fit-content;
  height: fit-content;
}
```

## transform 不影响布局

```css
.card:hover { transform: scale(1.05); }
```

视觉上卡片变大了，但**周围元素的位置不变**——transform 只改变绘制结果，不参与布局计算。这既是优点（动画不影响别人、不触发重排），也是坑（可能盖住相邻内容，或点击区域与视觉区域不一致）。

## 渲染流水线与合成层

浏览器把 CSS 变成屏幕像素，大致经过：

```text
样式计算 → 布局(Layout) → 绘制(Paint) → 合成(Composite)
```

| 动画属性 | 触及阶段 | 代价 |
| --- | --- | --- |
| `transform`、`opacity` | 只到合成 | 最低，可交给 GPU |
| `background-color`、`color`、`box-shadow` | 重绘 | 中 |
| `width`、`height`、`top`、`margin`、`font-size` | 重排 + 重绘 + 合成 | 最高 |

合成层把元素单独缓存为纹理，动画时只需移动/缩放纹理，无需重新计算布局或重画像素。所以 `transform: translateX(...)` 比 `left: ...` 流畅得多。

### 什么时候会提升为合成层

浏览器通常对以下情况创建合成层：

- `transform` / `opacity` 正在动画
- `will-change: transform`
- `position: fixed`、3D transform、`video`、`canvas`

`will-change` 要**慎用**：

```css
.card:hover { will-change: transform; }
```

提前给大量常驻元素加 `will-change: transform` 会占用显存，反而变慢。只在明确即将动画的元素上、临近动画前短暂使用，动画结束就移除。

## 3D 变换与透视

```css
.scene { perspective: 800px; }
.card {
  transform: rotateY(20deg);
  transform-style: preserve-3d;
  backface-visibility: hidden;
}
```

- `perspective` 放在父容器，决定 3D 景深
- `backface-visibility: hidden` 隐藏背面，常用于翻转卡片
- 3D 变换会自动提升合成层，但滥用同样耗显存

## 实战：悬停浮起与入场

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>transform 示例</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: system-ui, sans-serif; background: #f1f5f9;
           display: grid; place-items: center; min-height: 100vh; margin: 0; }
    .card {
      width: 260px; padding: 24px; border-radius: 14px;
      background: #fff; box-shadow: 0 2px 8px rgb(0 0 0 / 8%);
      transition: transform 250ms cubic-bezier(.2, .8, .2, 1),
                  box-shadow 250ms ease;
      animation: enter 450ms ease-out both;
    }
    .card:hover {
      transform: translateY(-6px) scale(1.02);
      box-shadow: 0 12px 28px rgb(0 0 0 / 14%);
    }
    @keyframes enter {
      from { opacity: 0; transform: translateY(16px) scale(.96); }
      to   { opacity: 1; transform: none; }
    }
    @media (prefers-reduced-motion: reduce) {
      .card { transition: none; animation: none; }
    }
  </style>
</head>
<body>
  <div class="card">
    <h2>丝滑的浮起</h2>
    <p>只用 transform 与 opacity 做动画，不触发布局重排。</p>
  </div>
</body>
</html>
```

存成 `transform.html` 打开，悬停观察浮起；用 DevTools 的 Performance 面板录制，能看到几乎没有 Layout 阶段。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [过渡与关键帧动画]({{ '/posts/css-transitions/' | relative_url }}) |
| 卷三 · 本篇 | transform 与合成层 |
| 卷四 · 下一篇 | 现代选择器与容器查询（待发布） |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

> 卷三「视觉与动效」四篇到此完成。卷四进入现代 CSS 与工程实践。

## 踩坑与最佳实践

**用 `top`/`left` 做位移动画**。触发布局，改用 `transform: translate()`。

**给大量元素常驻 `will-change: transform`**。显存暴涨反而掉帧，用时再加。

**组合 transform 顺序随意**。缩放、旋转、平移顺序影响最终位置。

**以为 transform 改变布局**。它不影响周围元素，可能遮挡，需要时配合布局属性。

**`transform: scale()` 让文字模糊**。非整数倍缩放到合成纹理可能发虚，尽量用整倍或用 `zoom`/字号调整。

## 小结

- `transform` 提供 `translate`/`scale`/`rotate`/`skew` 与独立属性，默认以中心为原点
- 变换不影响布局计算，只改变绘制结果
- 渲染流水线中 `transform`/`opacity` 只到合成阶段，不触发布局与重绘，所以动画最流畅
- `will-change` 只该在临近动画时短暂使用，别常驻滥用
- 配合 `transform-origin` 与 `prefers-reduced-motion` 做完整交互

卷三收官，卷四开始讲现代 CSS 与工程化：容器查询、CSS 架构、Sass/Tailwind、性能调试。

想深入的话，从这几个地方入手：

- [MDN：CSS transform](https://developer.mozilla.org/zh-CN/docs/Web/CSS/transform)
- [web.dev: Compositing and Animation](https://web.dev/articles/compositing-and-animation)
- [MDN：will-change](https://developer.mozilla.org/zh-CN/docs/Web/CSS/will-change)
