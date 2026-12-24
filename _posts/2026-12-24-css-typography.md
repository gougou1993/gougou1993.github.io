---
title: 排版与字体
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 排版, 字体]
---

这是「CSS 教程系列」卷一收官篇，也是卷二布局前的最后一块基础。内容主要是文字：字体栈、字号、行高、行宽、对齐与 Web 字体。排版做好了，页面即使没有复杂装饰，读起来也舒服。

## 字体栈

```css
body {
  font-family: system-ui, -apple-system, "Segoe UI", "PingFang SC",
               "Microsoft YaHei", sans-serif;
}
```

`font-family` 是**回退列表**：浏览器从左到右找第一个可用字体。规则：

- 多词字体名加引号，如 `"PingFang SC"`
- 末尾放通用族兜底：`sans-serif` / `serif` / `monospace` / `cursive`
- 系统字体栈（`system-ui`）加载最快、最贴合各平台原生观感

代码字体：

```css
code { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; }
```

## 字号与行高

```css
body {
  font-size: 1rem;       /* 通常 16px */
  line-height: 1.6;      /* 无单位倍数，推荐 */
}

h1 { font-size: clamp(1.75rem, 4vw, 2.5rem); line-height: 1.25; }
```

**`line-height` 用无单位数值**，不用 `px` 或 `em`：

- 无单位倍数会随子元素自身字号缩放，继承时表现一致
- 用 `em` 会先算成固定像素再继承，嵌套后行高错乱

正文行高一般 1.5–1.8；标题行高紧一些（1.2–1.35）。

## 行宽与阅读舒适度

```css
.article {
  max-width: 65ch;   /* 约 65 个字符宽 */
  margin-inline: auto;
}
```

一行太长眼睛回扫困难，太短频繁换行。正文的理想行宽约 45–75 字符，`ch` 单位正好按字符宽度衡量。本站 Chirpy 主题的正文区也控制在舒适宽度内。

## 字重、字距与大小写

```css
.title { font-weight: 700; letter-spacing: -0.02em; }
.label { font-size: 0.75rem; letter-spacing: 0.08em; text-transform: uppercase; }
```

- 标题字距略收紧、正文不调
- 小号全大写标签略加字距，提升识别度
- `font-weight` 用数值（400 常规、600 半粗、700 粗体），依赖字体实际支持的字重

## 文本对齐与换行

```css
p { text-align: left; }          /* 中文正文左对齐，别用 justify */
.quote { text-indent: 2em; }

.long-word {
  overflow-wrap: anywhere;       /* 长 URL 或代码可断行 */
}
```

`text-align: justify` 在中文里会产生不均匀的词间距，除非做专门排版，否则左对齐更稳。

`text-wrap: balance` 让标题各行长度更均衡，现代浏览器支持：

```css
h1, h2 { text-wrap: balance; }
```

## 字体变体与数字

```css
.price { font-variant-numeric: tabular-nums; }
```

等宽数字让表格里的金额、时间竖向对齐，财务与数据表格很实用。

## Web 字体

系统字体不够用时，用 `@font-face` 或 Google Fonts 等加载自定义字体：

```css
@font-face {
  font-family: "MyFont";
  src: url("/fonts/myfont.woff2") format("woff2");
  font-weight: 400 700;      /* 可变字体范围 */
  font-display: swap;        /* 字体未加载时先用后备字体显示 */
}
```

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;600;700&display=swap" rel="stylesheet">
```

性能要点：

- **优先 `woff2`**，体积最小
- **`font-display: swap`** 避免文字在字体下载期间空白（FOIT）
- **只加载需要的字重和字符集**，中文字体尤其大，可用子集化
- `preconnect` 提前建连，减少字体加载延迟

> 本站 Chirpy 主题从 Google Fonts 加载 Lato 与 Source Sans Pro，正文中文回退到系统字体，是"西文 Web 字体 + 中文系统字体"的常见组合。

## 可访问性提醒

- 别用小于 `0.875rem`（约 14px）的正文
- 文字与背景对比度至少 4.5:1（卷一第 4 篇）
- 尊重用户字号设置，别把 `html` 锁死在固定 `px`
- `line-height` 至少 1.5 对长文更友好

## 实战：一段舒适的正文样式

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>排版示例</title>
  <style>
    :root { --text: #1a1a1a; --muted: #555; --brand: #2563eb; }
    body {
      margin: 0; padding: 3rem 1.5rem;
      font-family: system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
      font-size: 1rem; line-height: 1.75; color: var(--text);
    }
    main { max-width: 65ch; margin-inline: auto; }
    h1 { font-size: clamp(1.75rem, 4vw, 2.25rem); line-height: 1.3;
         letter-spacing: -0.02em; text-wrap: balance; margin-bottom: 0.5em; }
    .meta { font-size: 0.875rem; color: var(--muted); margin-bottom: 2rem; }
    p { margin: 0 0 1.25em; }
    a { color: var(--brand); text-underline-offset: 3px; }
    code { font-family: ui-monospace, Menlo, Consolas, monospace; font-size: 0.9em;
           background: #f1f5f9; padding: 0.15em 0.35em; border-radius: 4px; }
  </style>
</head>
<body>
  <main>
    <h1>好的排版让内容自己说话</h1>
    <div class="meta">2026-12-24 · 阅读约 3 分钟</div>
    <p>合适的行宽、行高与字距，比花哨的装饰更能提升阅读体验。试着在窄屏上打开这个页面，标题会随视口平滑缩放。</p>
    <p>行内代码如 <code>font-size: 1rem</code> 用等宽字体区分，与正文形成清晰层次。</p>
  </main>
</body>
</html>
```

存成 `typography.html` 打开，调整浏览器宽度观察标题的 `clamp()` 缩放与 `65ch` 行宽效果。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [颜色、单位与自定义属性]({{ '/posts/css-colors-units/' | relative_url }}) |
| 卷一 · 本篇 | 排版与字体 |
| 卷二 · 下一篇 | 文档流与 display（待发布） |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

> 卷一「基础与核心概念」五篇到此完成。卷二进入布局：文档流、Flexbox、Grid、定位与响应式。

## 踩坑与最佳实践

**`line-height` 用 `em` 或 `px`**。嵌套会错乱，用无单位倍数。

**`html { font-size: 14px }` 硬锁根字号**。覆盖用户浏览器偏好，尽量保留默认 `16px`。

**正文 `text-align: justify`**。中文易出现不均匀空隙，左对齐更稳。

**Web 字体不设 `font-display: swap`**。加载期文字空白。

**加载完整中文字体文件**。体积巨大，用系统字体或子集化。

**标题行宽不限制**。用 `text-wrap: balance` 让换行更均衡。

## 小结

- 字体栈按回退顺序写，末尾带通用族；系统字体最快
- 字号用 `rem` / `clamp()`，行高用**无单位倍数**
- 正文行宽控制在 `45–75ch`，中文左对齐
- Web 字体优先 `woff2` + `font-display: swap`，只加载必要字重
- 尊重用户字号与对比度偏好

卷一五篇把"规则怎么生效、盒子多大、值怎么写"讲完了。从下一篇开始，卷二正式进入布局：先讲浏览器默认的文档流，再讲 Flexbox 与 Grid。

想深入的话，从这几个地方入手：

- [MDN：CSS 字体](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_fonts)
- [MDN：CSS 文本](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_text)
- [Web.dev: Web Fonts](https://web.dev/articles/fonts)
