---
title: CSS 入门：层叠、继承与样式来源
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 层叠, 基础]
---

这是「CSS 教程系列」卷一第 1 篇。CSS 全称 **Cascading Style Sheets（层叠样式表）**，关键就在"Cascading（层叠）"：多条规则同时命中一个元素时，浏览器按一套确定规则决定谁生效。

理解这套规则，就能回答最常问的问题："我明明写了这个样式，为什么没生效？"

## 一条规则长什么样

```css
h1 {
  color: #1a1a1a;
  font-size: 2rem;
  margin-bottom: 1em;
}
```

- `h1` 是**选择器**，指定作用于哪些元素（作用对象是 DOM，见[浏览器运行环境与事件机制]({{ '/posts/javascript-dom-events/' | relative_url }})）
- 花括号里是**声明块**，每条 `属性: 值;` 是一个声明

引入方式三种：

```html
<!-- 外部样式表（推荐） -->
<link rel="stylesheet" href="styles.css">

<!-- 内联样式 -->
<p style="color: red;">文字</p>

<!-- 内部样式表 -->
<style> p { color: blue; } </style>
```

外部样式可被缓存、可复用，日常首选；内联样式优先级极高，难覆盖，只适合动态生成的样式。

## 样式来源与层叠顺序

浏览器按以下顺序合并样式（后者优先）：

```text
1. 浏览器默认样式（User Agent Stylesheet）
2. 用户样式（浏览器设置/扩展注入）
3. 作者样式（你的 CSS）
4. 作者 !important
5. 用户 !important
6. 浏览器 !important（极少）
```

同一来源内，再按**优先级（specificity）**和**源码顺序**决定。

### 源码顺序

同优先级时，**后写的赢**：

```css
p { color: blue; }
p { color: red; }   /* 生效 */
```

这也是为什么基础样式放前面、覆盖样式放后面。

### !important

`!important` 会跳到 highest 层，但它是"核选项"：

```css
.error { color: red !important; }
```

滥用会让后续覆盖变得困难，最终演变成 `!important` 军备竞赛。优先用更精确的选择器或调整源码顺序；只在确实需要压过第三方样式时考虑。

## 优先级（specificity）

优先级由四个分量组成，从左到右比较，**不是简单相加**：

| 分量 | 例子 | 权重 |
| --- | --- | --- |
| 内联样式 | `style="..."` | 1-0-0-0 |
| ID | `#header` | 0-1-0-0 |
| 类 / 属性 / 伪类 | `.card`、`[type]`、`:hover` | 0-0-1-0 |
| 元素 / 伪元素 | `div`、`::before` | 0-0-0-1 |

比较规则：先比 ID 数，相同再比类数，再比元素数。所以 **1 个类永远赢过 10 个元素选择器**：

```css
#nav a { color: red; }        /* 0-1-0-1，赢 */
.nav a:hover { color: blue; } /* 0-0-2-1，输 */
```

通用选择器 `*`、组合符 `>` `+` `~`、`:where()` 的权重都是 0。

### 降低优先级的现代工具

```css
:where(.card, .panel) h2 { color: #333; }  /* 0-0-0-1，:where 内部权重为 0 */
:is(.card, .panel) h2 { color: #333; }     /* 0-0-1-1，取参数中最高优先级 */
```

写基础样式时用 `:where()` 包一层，后续组件覆盖就不用堆选择器或 `!important`。

> 下一卷（卷一第 2 篇）会专门展开选择器与优先级的各种细节和计算练习。

## 继承

部分属性会从父元素传给子元素：

```css
body {
  font-family: system-ui, sans-serif;
  color: #222;
}
```

子元素没显式设 `font-family` 和 `color` 时自动继承，所以通常在 `body` 上设全局字体与文字色。

**继承的属性**主要是文本相关：`color`、`font-*`、`line-height`、`text-align`、`letter-spacing`、`visibility` 等。

**不继承的属性**主要是盒模型相关：`width`、`height`、`margin`、`padding`、`border`、`background`、`display`、`position` 等。

一个常见困惑：

```css
body { font-size: 16px; }
.box { border: 1px solid; }   /* 边框颜色不继承 color，默认是 currentColor */
```

`border-color` 不继承，但默认值是 `currentColor`（当前文字颜色），所以看起来像"跟着变"。

### 强制继承

```css
.child { font-family: inherit; }
```

`inherit` 显式取父元素值；`initial` 重置为属性初始值；`unset` 对继承属性等于 `inherit`，非继承属性等于 `initial`。

## 层叠层：@layer（先了解）

现代 CSS 提供了显式控制层叠顺序的工具：

```css
@layer base, components, utilities;

@layer base {
  p { color: #333; }
}
@layer utilities {
  .text-red { color: red; }
}
```

`@layer` 声明的层顺序决定优先级，**层内优先级不再跨层比较**——`utilities` 里的简单类永远赢过 `base` 里的 ID 选择器。这解决了大型项目里 specificity 越来越难管的问题，卷四第 16 篇会详细讲。

## 一个完整例子

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>层叠示例</title>
  <style>
    body { font-family: system-ui, sans-serif; color: #222; }
    p { color: blue; }
    .note { color: green; }
    #special { color: purple; }
    p.emphasis { color: red; }
  </style>
</head>
<body>
  <p>普通段落（blue）</p>
  <p class="note">带类（green）</p>
  <p id="special">带 ID（purple）</p>
  <p class="note emphasis">note + emphasis（red，同为类，后写赢）</p>
</body>
</html>
```

存成 `cascade.html` 用浏览器打开，逐行对照颜色，层叠规则一眼就懂。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 本篇 | CSS 入门：层叠、继承与样式来源 |
| 卷一 · 后续 | [选择器与优先级]({{ '/posts/css-selectors/' | relative_url }}) · [盒模型与尺寸]({{ '/posts/css-box-model/' | relative_url }}) |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**靠 `!important` 解决覆盖问题**。先查优先级和源码顺序，再考虑 `!important`。

**以为 10 个类能赢过 1 个 ID**。specificity 不进位相加，ID 一档压倒所有类。

**给 `body` 设 `color` 就以为边框也会变**。边框默认用 `currentColor`，不是继承。

**在基础样式里写高优先级选择器**。用 `:where()` 压低权重，给覆盖留空间。

**内联样式写多了**。难维护、难覆盖，用类名代替。

## 小结

CSS 的"层叠"是一套确定的决策顺序：

1. **来源**：浏览器默认 → 用户 → 作者 → `!important` 各层
2. **优先级**：内联 > ID > 类/属性/伪类 > 元素，按分量逐位比较
3. **源码顺序**：同优先级时后写的赢
4. **继承**：文本类属性向下传，盒模型类不传

这三步能解释绝大多数"样式没生效"的问题。下一篇把选择器与优先级展开细讲。

想深入的话，从这几个地方入手：

- [MDN：层叠与继承](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_cascade/Cascade)
- [MDN：Specificity](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Specificity)
- [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }})
