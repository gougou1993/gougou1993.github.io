---
title: 过渡与关键帧动画
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 动画, transition]
---

这是「CSS 教程系列」卷三第 3 篇。静态页面有层次之后，下一步是让状态变化更自然：按钮悬停缓缓变色、弹窗淡入、加载指示器旋转。CSS 提供两套机制——`transition`（过渡）与 `@keyframes`（关键帧动画）。

## transition：状态之间的桥

```css
.btn {
  background: #2563eb;
  transition: background-color 200ms ease, transform 150ms ease;
}
.btn:hover {
  background: #1d4ed8;
  transform: translateY(-1px);
}
```

属性变化时，浏览器在起点和终点之间插值，不再瞬间跳变。

### 语法

```css
transition: [property] [duration] [timing-function] [delay];
```

| 部分 | 说明 | 常用值 |
| --- | --- | --- |
| property | 哪些属性过渡 | `all` / 具体属性 / `none` |
| duration | 时长 | `200ms`、`0.3s` |
| timing-function | 缓动曲线 | `ease`、`ease-out`、`linear`、`cubic-bezier(...)` |
| delay | 延迟 | `0ms`、`100ms` |

**别滥用 `transition: all`**：所有属性都监听会意外触发不想要的动画（比如布局尺寸变化），还增加性能开销；明确列出要过渡的属性。

### 缓动函数

| 值 | 感觉 | 适合 |
| --- | --- | --- |
| `linear` | 匀速 | 旋转、进度条 |
| `ease` | 慢起快中慢收 | 通用默认 |
| `ease-out` | 快起慢收 | 元素进入、展开 |
| `ease-in` | 慢起快收 | 元素退出 |
| `cubic-bezier(...)` | 自定义 | 弹性、手感调校 |

### 多属性不同参数

```css
.card {
  transition:
    transform 200ms ease-out,
    box-shadow 200ms ease-out,
    opacity 150ms linear;
}
```

## @keyframes：多阶段动画

过渡只能做"从 A 到 B"，关键帧动画可以控制任意多个阶段、自动播放或循环：

```css
@keyframes fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}

.toast {
  animation: fade-in 250ms ease-out both;
}
```

也可以用百分比定义多个阶段：

```css
@keyframes pulse {
  0%, 100% { opacity: 1;   transform: scale(1); }
  50%      { opacity: .6; transform: scale(1.05); }
}

.dot { animation: pulse 1.5s ease-in-out infinite; }
```

### animation 简写

```css
animation: [name] [duration] [timing] [delay] [iteration-count] [direction] [fill-mode] [play-state];
```

```css
.spinner {
  animation: spin 800ms linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
```

常用值：

| 属性 | 常用 |
| --- | --- |
| `animation-iteration-count` | `1`、`infinite` |
| `animation-direction` | `normal`、`reverse`、`alternate` |
| `animation-fill-mode` | `none`、`forwards`、`backwards`、`both` |
| `animation-play-state` | `running`、`paused` |

`fill-mode: both` 很实用：动画开始前应用第一帧、结束后保持最后一帧，避免元素在延迟期间闪现最终状态或结束后弹回。

## 可访问性：prefers-reduced-motion

部分用户开启"减少动态效果"后会晕动，尊重这个系统设置：

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

更精细的做法是只对位移动画降级，保留颜色淡变。至少给旋转、大幅位移动画加这个保护。

## 性能：哪些属性动画流畅

浏览器渲染一帧大致经过：样式计算 → 布局（Layout）→ 绘制（Paint）→ 合成（Composite）。

| 动画属性 | 触发 | 流畅度 |
| --- | --- | --- |
| `transform`、`opacity` | 仅合成 | 最流畅，可 GPU 加速 |
| `color`、`background-color`、`box-shadow` | 绘制 | 中等 |
| `width`、`height`、`top`、`margin` | 布局 + 绘制 + 合成 | 最贵，易掉帧 |

**优先动画 `transform` 和 `opacity`**。例如把"从左滑入"写成 `transform: translateX(-20px)` 而不是 `left: -20px`，性能差距明显（下一篇详解合成层）。

## 实战：通知卡片与加载点

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>动画示例</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: system-ui, sans-serif; padding: 40px; background: #f8fafc; }
    .toast {
      display: flex; align-items: center; gap: 12px;
      max-width: 360px; padding: 14px 18px; border-radius: 10px;
      background: #fff; border: 1px solid #e2e8f0;
      box-shadow: 0 4px 16px rgb(0 0 0 / 8%);
      animation: slide-in 350ms cubic-bezier(.2, .8, .2, 1) both;
    }
    .dots { display: inline-flex; gap: 4px; }
    .dots i {
      width: 7px; height: 7px; border-radius: 50%; background: #2563eb;
      animation: bounce 1s ease-in-out infinite;
    }
    .dots i:nth-child(2) { animation-delay: .15s; }
    .dots i:nth-child(3) { animation-delay: .3s; }
    @keyframes slide-in {
      from { opacity: 0; transform: translateY(-12px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    @keyframes bounce {
      0%, 60%, 100% { transform: translateY(0); opacity: .4; }
      30%           { transform: translateY(-6px); opacity: 1; }
    }
    @media (prefers-reduced-motion: reduce) {
      .toast, .dots i { animation: none; }
    }
  </style>
</head>
<body>
  <div class="toast">
    <span class="dots"><i></i><i></i><i></i></span>
    <span>正在同步内容…</span>
  </div>
</body>
</html>
```

存成 `animations.html` 打开，看入场与循环点阵；系统开启减少动效时动画自动停止。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [圆角、阴影与边框]({{ '/posts/css-shadows/' | relative_url }}) |
| 卷三 · 本篇 | 过渡与关键帧动画 |
| 卷三 · 下一篇 | [transform 与合成层]({{ '/posts/css-transform/' | relative_url }}) |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**`transition: all`**。意外动画与性能开销，明确列出属性。

**动画 `width`/`top`/`margin`**。触发布局，容易掉帧，改用 `transform`。

**`animation` 结束弹回原状**。加 `animation-fill-mode: forwards` 或 `both`。

**忽略 `prefers-reduced-motion`**。至少给大幅动效加降级。

**`transition` 写在 `:hover` 里**。应写在基础状态上，否则鼠标移出时没有过渡。

## 小结

- `transition` 在两种状态间插值，写在基础状态上，明确列出属性
- `@keyframes` + `animation` 控制多阶段、循环自动播放，`fill-mode: both` 避免闪现与弹回
- 缓动曲线影响手感：进入用 `ease-out`，退出用 `ease-in`
- **优先动画 `transform` 和 `opacity`**，避免布局属性
- 尊重 `prefers-reduced-motion`

下一篇深入 transform 与合成层，解释为什么这两属性特别快。

想深入的话，从这几个地方入手：

- [MDN：CSS 过渡](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_transitions)
- [MDN：CSS 动画](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_animations)
- [web.dev: Animations Guide](https://web.dev/articles/animations-guide)
