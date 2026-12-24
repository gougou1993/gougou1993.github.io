---
title: 颜色、单位与自定义属性
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 颜色, 单位, 变量]
---

这是「CSS 教程系列」卷一第 4 篇。前面讲了"哪些规则生效"和"盒子多大"，这篇讲"用什么值"：颜色怎么表示、长度单位怎么选、以及 CSS 自定义属性（变量）怎么让样式可维护。

## 颜色表示

```css
.text { color: #1a1a1a; }                    /* 十六进制 */
.text { color: rgb(26, 26, 26); }            /* RGB */
.text { color: hsl(0, 0%, 10%); }            /* HSL：色相/饱和度/亮度 */
.text { color: hwb(0 10% 90%); }             /* HWB：更直观的调色 */
.text { color: oklch(0.7 0.15 250); }        /* 感知均匀的现代色彩空间 */
.text { color: rebeccapurple; }              /* 命名色 */
```

### 带透明度

```css
.card { background: rgb(0 0 0 / 50%); }      /* 现代斜杠写法 */
.card { background: #0008; }                 /* 8 位十六进制简写 */
.card { background: transparent; }
.card { color: currentColor; }               /* 跟随当前文字色 */
```

现代写法推荐 `rgb(r g b / a)` 或 `hsl(h s% l% / a)`，比旧的 `rgba()` 更统一。

### 选哪种

- 设计稿给十六进制，直接用 `#RRGGBB`
- 需要调深浅时用 `hsl()` 或 `oklch()`，改亮度一个数字就够
- 需要主题色派生透明度时，配合自定义属性（下文）

### 对比度与可访问性

文字与背景的对比度要足够（WCAG 建议正文至少 4.5:1）。浅灰字配白底看起来"高级"，实际很多人读不清。DevTools 的颜色选择器会显示对比度，调色时顺手看一眼。

## 长度单位

| 单位 | 含义 | 适合 |
| --- | --- | --- |
| `px` | CSS 像素 | 边框、精确小尺寸 |
| `em` | 当前元素 `font-size` 的倍数 | 与文字相关的间距（但会随嵌套放大） |
| `rem` | 根元素 `html` 的 `font-size` 倍数 | 字号、间距（推荐，可控） |
| `%` | 相对父元素对应属性 | 宽度、百分比布局 |
| `vw` / `vh` | 视口宽 / 高的 1% | 全屏区块、视口相关尺寸 |
| `svh` / `lvh` / `dvh` | 小/大/动态视口高度 | 移动端地址栏伸缩场景 |
| `ch` | 数字 `0` 的宽度 | 限制文本行宽（如 `max-width: 65ch`） |

### rem 与 em 的区别

```css
html { font-size: 16px; }
.parent { font-size: 20px; }
.child { padding: 1em; }    /* = 20px（相对父级字号 20px） */
.other  { padding: 1rem; }  /* = 16px（相对根字号 16px） */
```

`em` 在嵌套元素里会逐级累积，容易失控；**全局字号与间距优先用 `rem`**，组件内需要随字号缩放的小间距可用 `em`。

### clamp()：流式尺寸

```css
h1 {
  font-size: clamp(1.5rem, 4vw, 3rem);
}
```

含义：最小 `1.5rem`，理想值 `4vw`，最大 `3rem`。一行实现随视口平滑缩放，不用堆很多媒体查询。

## 自定义属性（CSS 变量）

以 `--` 开头，用 `var()` 读取：

```css
:root {
  --brand: #2563eb;
  --brand-soft: color-mix(in srgb, var(--brand) 15%, white);
  --text: #1a1a1a;
  --space-md: 1rem;
  --radius: 8px;
}

.btn {
  background: var(--brand);
  color: white;
  padding: var(--space-md) calc(var(--space-md) * 2);
  border-radius: var(--radius);
}

.btn:hover {
  background: color-mix(in srgb, var(--brand) 85%, black);
}
```

四个要点：

1. **定义在 `:root`** 就是全局可用；定义在某个元素上则只对该元素及其后代生效
2. **有作用域与层叠**：子元素可以重新定义 `--brand` 覆盖父级，这就是深浅色主题的基础
3. **后备值**：`var(--missing, #ccc)` 在变量未定义时使用后备值
4. **不能用在选择器里**：变量值是属性值，不是选择器名

### 深浅色主题

```css
:root {
  --bg: #ffffff;
  --text: #1a1a1a;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #1b1b1e;
    --text: #f0f0f0;
  }
}

body {
  background: var(--bg);
  color: var(--text);
}
```

只需换几个变量，整站配色跟着切换。本站 Chirpy 主题正是用 CSS 变量配合切换按钮实现深浅色与跟随系统（见[主题模式配置]({{ '/posts/jekyll-tutorial/' | relative_url }})）。

### color-mix()

```css
--brand-soft: color-mix(in oklch, var(--brand) 20%, white);
```

从主色自动派生浅色/深色变体，不用手调一堆十六进制值。现代浏览器已广泛支持。

## 数值与角度、时间

```css
.box { rotate: 45deg; }          /* 角度：deg / rad / turn */
.box { transition-duration: 300ms; }  /* 时间：s / ms */
.box { opacity: 0.8; }           /* 无单位数值 0~1 */
```

带单位与无单位不能混写，`0` 是唯一可以省略单位的长度值。

## 实战：一套小型主题变量

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>变量示例</title>
  <style>
    :root {
      --brand: #2563eb;
      --text: #1a1a1a;
      --bg: #f8fafc;
      --card: #ffffff;
      --radius: 12px;
      --space: clamp(0.75rem, 2vw, 1.5rem);
    }
    @media (prefers-color-scheme: dark) {
      :root { --text: #f1f5f9; --bg: #0f172a; --card: #1e293b; }
    }
    body {
      margin: 0; padding: var(--space);
      font-family: system-ui, sans-serif;
      background: var(--bg); color: var(--text);
    }
    .card {
      max-width: 60ch; padding: var(--space);
      background: var(--card); border-radius: var(--radius);
      border-top: 4px solid var(--brand);
      box-shadow: 0 4px 16px rgb(0 0 0 / 8%);
    }
    a { color: var(--brand); }
  </style>
</head>
<body>
  <div class="card">
    <h2>用变量管理主题</h2>
    <p>切换系统的深浅色设置，配色会自动变化；改动 --brand 一处，全站强调色一起更新。</p>
    <a href="#">示例链接</a>
  </div>
</body>
</html>
```

存成 `variables.html` 打开，切换系统深浅色模式看效果。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [盒模型与尺寸]({{ '/posts/css-box-model/' | relative_url }}) |
| 卷一 · 本篇 | 颜色、单位与自定义属性 |
| 卷一 · 下一篇 | 排版与字体（待发布） |
| 卷二 · 后续 | 文档流与 display、Flexbox、Grid（待发布） |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**正文用 rem/em 却把 html 字号改得很小**。用户浏览器默认字号是可访问性设置，别用 `px` 硬锁根字号去覆盖用户偏好。

**嵌套里滥用 `em`**。会逐级累积，间距越深层越大。

**`var()` 里拼单位**。`var(--size)px` 无效，应把单位写进变量值或用 `calc(var(--size) * 1px)`。

**纯靠肉眼挑对比度**。用 DevTools 检查 WCAG 对比度。

**颜色写死在几十处**。抽成变量，改主题时只动一处。

## 小结

- 颜色可用十六进制 / `rgb` / `hsl` / `oklch`，透明度用斜杠写法，对比度要达标
- 尺寸优先 `rem` + `clamp()`；`em` 随当前字号、嵌套会累积
- 自定义属性 `--name` + `var()` 提供作用域与层叠，是主题切换与组件配置的基础
- `color-mix()` 从主色派生变体，减少手工调色

卷一还差最后一篇「排版与字体」，之后就进入重点卷二「布局」。

想深入的话，从这几个地方入手：

- [MDN：CSS 自定义属性](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Using_CSS_custom_properties)
- [MDN：CSS 值与单位](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_Values_and_Units)
- [MDN：color-mix()](https://developer.mozilla.org/zh-CN/docs/Web/CSS/color_value/color-mix)
