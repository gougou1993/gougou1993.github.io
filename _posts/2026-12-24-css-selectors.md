---
title: 选择器与优先级
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 选择器]
---

这是「CSS 教程系列」卷一第 2 篇。选择器决定"样式作用于哪些元素"，优先级决定"冲突时谁赢"。两者合起来，是写出可维护 CSS 的关键。

## 基础选择器

| 选择器 | 含义 | 例子 |
| --- | --- | --- |
| `*` | 通用，所有元素 | `* { box-sizing: border-box; }` |
| `div` | 元素（类型） | `p { line-height: 1.6; }` |
| `.card` | 类 | `.btn { padding: 8px 16px; }` |
| `#header` | ID | `#app { min-height: 100vh; }` |
| `[disabled]` | 属性存在 | `[disabled] { opacity: .5; }` |
| `[type="text"]` | 属性值等于 | `input[type="text"] { ... }` |
| `[href^="https"]` | 属性值开头 | `[href^="https"]::after { ... }` |

ID 在页面中应唯一，且优先级高、难覆盖，**日常优先用类选择器**。

## 组合选择器

```html
<article class="post">
  <h2>标题</h2>
  <p>第一段</p>
  <div class="box"><p>盒内段落</p></div>
</article>
```

| 写法 | 含义 | 匹配 |
| --- | --- | --- |
| `.post p` | 后代 | 文章内所有 p（含盒内的） |
| `.post > p` | 直接子元素 | 仅第一个和第二个 p，不含盒内的 |
| `h2 + p` | 相邻兄弟 | 紧跟 h2 的那个 p |
| `h2 ~ p` | 后续兄弟 | h2 之后的所有同级 p |

`>` 比空格更精确，能减少样式意外泄漏到深层子元素。

## 伪类与伪元素

**伪类**是元素的状态或位置：

```css
a:hover { color: #06c; }
a:focus-visible { outline: 2px solid #06c; }  /* 仅键盘聚焦，鼠标点击不显示 */
input:focus { border-color: #06c; }
li:first-child { font-weight: bold; }
li:nth-child(2n) { background: #f5f5f5; }     /* 偶数行 */
:root { --brand: #06c; }                       /* 文档根元素 */
```

**伪元素**创建不在 HTML 里的"虚拟元素"：

```css
p::first-line { font-weight: bold; }
.quote::before { content: "「"; }
.quote::after { content: "」"; }
```

伪元素用**双冒号** `::`，伪类用单冒号 `:`（老写法 `:before` 仍兼容，但建议用 `::before`）。

`content` 是伪元素必需的，否则不生成内容。装饰性内容用伪元素，有意义的文本别藏进 CSS——屏幕阅读器可能读不到，也不利于 SEO。

### 常用表单伪类

```css
input:required { border-left: 3px solid orange; }
input:invalid { border-color: red; }
input:placeholder-shown { color: #999; }
button:disabled { cursor: not-allowed; opacity: .5; }
```

## 优先级计算练习

按「ID - 类 - 元素」三位（内联单独算最高）：

| 选择器 | 权重 | 说明 |
| --- | --- | --- |
| `*` | 0-0-0 | 零权重 |
| `p` | 0-0-1 | 1 个元素 |
| `.card` | 0-1-0 | 1 个类 |
| `.card p` | 0-1-1 | 1 类 + 1 元素 |
| `.card > p.note` | 0-2-1 | `>` 不计权，2 类 + 1 元素 |
| `#app .card p` | 1-1-1 | 1 ID + 1 类 + 1 元素 |
| `[type="text"]:focus` | 0-2-0 | 属性 + 伪类各算 1 个类 |

比较是**逐位**的：0-2-0 赢不过 1-0-0。

```
style="..."        >  #id  >  .class / [attr] / :pseudo  >  element / ::pseudo
```

## 控制优先级的现代语法

```css
/* :where() 内部权重为 0，适合写基础样式 */
:where(.card, .panel) h2 { margin: 0; }

/* :is() 取参数中最高权重 */
:is(.card, #featured) h2 { color: #333; }
```

```css
/* :not() 自身不加权重，但括号内参数按自身权重算 */
:not(.muted) { opacity: 1; }
```

`:has()`（父选择器）权重也按括号内最重参数计算，卷四第 15 篇会详细讲。

## 可维护性建议

**别用 ID 写样式**。ID 权重太高，组件复用和覆盖都麻烦；用类。

**别过度嵌套**。`body main .container .card .title` 权重 0-4-2，既脆弱又难覆盖；两层以内通常够。

**用类表达语义**。`.card-title` 比 `.text-lg.bold.gray` 更清楚结构（具体取舍见卷四的 Tailwind 篇）。

**选择器越短越好**。短选择器性能略好、可读性更高、更容易被覆盖。

## 实战：给列表做隔行与状态样式

```html
<ul class="task-list">
  <li class="done">写文章</li>
  <li>跑构建</li>
  <li class="done">提交</li>
  <li>推送</li>
</ul>
```

```css
.task-list { list-style: none; padding: 0; }

.task-list li {
  padding: 8px 12px;
  border-bottom: 1px solid #eee;
}

.task-list li:nth-child(even) { background: #fafafa; }

.task-list li.done {
  color: #888;
  text-decoration: line-through;
}

.task-list li.done:hover {
  color: #555;
}
```

权重分析：`.task-list li.done` 是 0-2-1，能覆盖上面的 `.task-list li:nth-child(even)`（0-2-1）因为后写；`.task-list li.done:hover` 是 0-3-1，hover 时再赢。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [CSS 入门：层叠、继承与样式来源]({{ '/posts/css-cascade/' | relative_url }}) |
| 卷一 · 本篇 | 选择器与优先级 |
| 卷一 · 后续 | [盒模型与尺寸]({{ '/posts/css-box-model/' | relative_url }}) |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**用 ID 写普通样式**。权重过高导致覆盖困难。

**选择器堆太长**。脆弱、难覆盖，两层以内通常够。

**混淆 `>` 与空格**。前者只选直接子元素，后者选所有后代。

**伪元素忘写 `content`**。不会生成任何内容。

**把有意义的文案放 `::before`**。屏幕阅读器和 SEO 可能读不到。

**靠加 `!important` 提权**。用 `:where()` 降基础样式权重，或调整源码顺序。

## 小结

- 选择器分基础、组合（后代/子元素/兄弟）、伪类（状态）、伪元素（虚拟内容）
- 优先级按「内联 > ID > 类/属性/伪类 > 元素/伪元素」逐位比较，不进位相加
- `:where()` 权重为 0，`:is()` 取最高权重，是控制层叠的现代工具
- 日常优先短的类选择器，少用 ID 和深层嵌套

下一篇讲盒模型——为什么 `width: 100px` 的元素实际可能比 100px 宽。

想深入的话，从这几个地方入手：

- [MDN：CSS 选择器](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_selectors)
- [Specificity Calculator](https://specificity.keegan.st/)——在线算权重
- [MDN：:where() 与 :is()](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:where)
