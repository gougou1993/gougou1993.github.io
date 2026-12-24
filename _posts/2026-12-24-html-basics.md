---
title: HTML 入门：文档骨架与语法
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 基础]
---

这是「HTML 教程系列」卷一第 1 篇。HTML（HyperText Markup Language，超文本标记语言）不是编程语言，而是**标记语言**：用标签描述文档里每块内容是什么。

## 最小文档骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>我的页面</title>
</head>
<body>
  <h1>你好，HTML</h1>
  <p>这是第一段内容。</p>
</body>
</html>
```

逐块看：

| 部分 | 作用 |
| --- | --- |
| `<!DOCTYPE html>` | 声明 HTML5 文档类型，触发标准模式（别省） |
| `<html lang="zh-CN">` | 根元素，`lang` 告诉浏览器与读屏软件文档语言 |
| `<head>` | 元数据：字符编码、视口、标题、样式链接等，**不直接显示** |
| `<meta charset="utf-8">` | 声明 UTF-8 编码，避免中文乱码 |
| `<meta name="viewport">` | 移动端视口（见[响应式设计]({{ '/posts/css-responsive/' | relative_url }})） |
| `<title>` | 浏览器标签页与搜索结果标题 |
| `<body>` | 页面可见内容 |

`lang="zh-CN"` 常被忽略，却影响字体回退、连字、翻译提示与屏幕阅读器发音，值得每次都写对。

## 元素、标签与属性

```html
<a href="https://example.com" target="_blank" rel="noopener">示例链接</a>
```

- **元素** = 开始标签 `<a ...>` + 内容 + 结束标签 `</a>`
- **属性**写在开始标签里，形如 `name="value"`：`href`、`target`、`rel`
- 少数**空元素**没有结束标签：`<img>`、`<br>`、`<meta>`、`<link>`、`<input>`、`<hr>`

属性约定：

- 属性值建议用双引号，尤其含空格或特殊字符时
- 布尔属性（如 `disabled`、`required`、`hidden`）写属性名即可，不用 `="true"`
- 自定义数据用 `data-*`：`data-id="42"`，JS 里通过 `element.dataset.id` 读取（见[ DOM 事件]({{ '/posts/javascript-dom-events/' | relative_url }})）

## 注释与实体

```html
<!-- 这是一段注释，不会显示在页面上 -->

<p>5 &lt; 10 &amp; 10 &gt; 5</p>
<p>空格 &nbsp; 不会被折叠</p>
```

`<`、`>`、`&` 在正文里要写成实体 `&lt;`、`&gt;`、`&amp;`，否则浏览器会当成标签解析。常用实体：

| 实体 | 含义 |
| --- | --- |
| `&lt;` / `&gt;` | `<` / `>` |
| `&amp;` | `&` |
| `&quot;` | `"` |
| `&nbsp;` | 不换行空格 |
| `&copy;` | © |

## 空白处理

HTML 里连续的空格、换行、Tab 会被折叠成一个空格：

```html
<p>多个      空格
和换行</p>
```

显示效果是"多个 空格 和换行"。想保留原格式用 `<pre>`：

```html
<pre>
  第一行
    缩进保留
</pre>
```

这也是为什么源码里为可读性换行缩进，不影响最终排版。

## 嵌套规则

元素必须正确嵌套，不能交叉：

```html
<!-- ❌ 交叉 -->
<p>外层 <strong>加粗</p></strong>

<!-- ✅ 正确 -->
<p>外层 <strong>加粗</strong></p>
```

浏览器会尽量"纠错"错误嵌套，但纠正结果可能与预期不同，还会让 DOM 结构与源码不一致。用[ HTML 校验器]({{ '/posts/html-validation-tools/' | relative_url }})能及早发现。

## 块级与行内（结构视角）

初学常听到"块级元素 / 行内元素"：

| 类别 | 例子 | 行为 |
| --- | --- | --- |
| 块级 | `div`、`p`、`h1`、`section`、`ul` | 独占一行，可包含其他块级与行内 |
| 行内 | `span`、`a`、`strong`、`em`、`code` | 同行排列，通常只含文本或其他行内 |

注意两点：

- 这个分类是历史概念，现代 HTML 更强调**语义类别**（卷一第 2 篇）；视觉排布由 CSS 的 `display` 决定（见[文档流与 display]({{ '/posts/css-document-flow/' | relative_url }})）
- 别把行内元素套在块级元素里：`<a><div>...</div></a>` 在 HTML5 里其实合法（透明内容模型），但 `<p><div>...</div></p>` 不合法，浏览器会自动闭合 `<p>`

## 一个完整可运行示例

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>第一个 HTML 页面</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 60ch;
           margin: 40px auto; padding: 0 16px; line-height: 1.7; }
    code { background: #f1f5f9; padding: 2px 5px; border-radius: 4px; }
  </style>
</head>
<body>
  <h1>第一个 HTML 页面</h1>
  <p>HTML 描述的是<strong>结构</strong>，不是外观。</p>
  <p>比较大小：3 &lt; 5 &amp; 5 &gt; 3。</p>
  <p>行内代码如 <code>&lt;h1&gt;</code> 用实体转义展示。</p>
</body>
</html>
```

存成 `hello.html` 用浏览器打开。`<style>` 这里只是为了方便演示，正式项目应把样式放到外部 CSS 文件（见[ CSS 层叠]({{ '/posts/css-cascade/' | relative_url }})）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 本篇 | HTML 入门：文档骨架与语法 |
| 卷一 · 后续 | [语义化 HTML]({{ '/posts/html-semantics/' | relative_url }}) · [文本、链接与列表]({{ '/posts/html-text-links/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**省掉 `<!DOCTYPE html>`**。触发怪异模式，盒模型与排版行为异常。

**忘写 `lang`**。影响读屏发音与翻译。

**不声明 `charset="utf-8"`**。中文在不同环境乱码。

**正文里直接写 `<` 和 `&`**。用 `&lt;`、`&amp;` 转义。

**靠 HTML 属性设样式**（已废弃的 `bgcolor`、`align`）。样式交给 CSS。

**标签交叉嵌套**。浏览器纠错结果不可控，用校验器检查。

## 小结

- HTML 用标签表达内容结构，不是编程语言
- 标准骨架：`DOCTYPE` + `html[lang]` + `head`（元数据）+ `body`（可见内容）
- 属性写在开始标签；布尔属性不需赋值；`data-*` 给 JS 用
- 空白折叠、特殊字符用实体、标签必须正确嵌套
- 视觉表现交给 CSS，行为交给 JS

下一篇讲最关键的观念：语义化 HTML——用正确的标签表达含义。

想深入的话，从这几个地方入手：

- [MDN：HTML 基础](https://developer.mozilla.org/zh-CN/docs/Learn/HTML/Introduction_to_HTML)
- [HTML 规范（WHATWG）](https://html.spec.whatwg.org/multipage/)
- [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }})
