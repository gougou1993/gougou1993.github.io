---
title: 原生交互元素
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 原生交互]
---

这是「HTML 教程系列」卷二第 3 篇。HTML 这几十年默默补上了不少**不用写 JS 就能用的交互元素**：折叠面板、模态对话框、弹出层、输入候选。能用原生的就别自己造。

## details / summary：折叠面板

```html
<details>
  <summary>常见问题：如何安装？</summary>
  <p>执行 dsh plugin --profile desktop add 包名即可。</p>
</details>

<!-- 默认展开 -->
<details open>
  <summary>展开状态</summary>
  <p>默认显示内容。</p>
</details>
```

浏览器原生处理展开/收起、键盘操作（Enter/Space）与可访问性语义。

- `<summary>` 必须是 `<details>` 的第一个子元素
- 多个 `<details>` 想做成"手风琴"（同时只开一个），给它们加相同的 `name` 属性（现代浏览器支持）：

```html
<details name="faq"><summary>问题一</summary>...</details>
<details name="faq"><summary>问题二</summary>...</details>
```

样式上可用 `details[open]` 与 `::marker` 自定义箭头（见[ CSS 伪元素]({{ '/posts/css-selectors/' | relative_url }})）。

## dialog：模态对话框

```html
<dialog id="confirm-dialog">
  <h2>确认删除？</h2>
  <p>此操作不可撤销。</p>
  <form method="dialog">
    <button value="cancel">取消</button>
    <button value="confirm" autofocus>确认</button>
  </form>
</dialog>

<button id="open-btn">打开对话框</button>

<script>
  const dlg = document.querySelector('#confirm-dialog')
  document.querySelector('#open-btn').addEventListener('click', () => dlg.showModal())
  dlg.addEventListener('close', () => console.log('结果：', dlg.returnValue))
</script>
```

原生优势：

- **自动焦点管理**：打开时聚焦对话框内元素，Tab 不会跑到背景页面
- **自动背景 inert**：背后的内容不可交互
- **Esc 关闭**、返回焦点到触发按钮
- 顶层显示（top layer），不受 `z-index` 与层叠上下文困扰（见[定位与层叠上下文]({{ '/posts/css-positioning/' | relative_url }})）

`showModal()` 以模态打开（带遮罩、Esc 可关）；`show()` 以非模态打开。`form method="dialog"` 提交会关闭对话框并把按钮 `value` 写入 `returnValue`。

`::backdrop` 伪元素可自定义遮罩样式：

```css
dialog::backdrop { background: rgb(0 0 0 / 50%); backdrop-filter: blur(2px); }
```

## popover：轻量弹出层

```html
<button popovertarget="tips">显示提示</button>
<div id="tips" popover>
  <p>这是一段弹出内容，点外部或按 Esc 即可关闭。</p>
</div>
```

**完全不用 JS**：`popovertarget` 指向目标 id，浏览器负责显示/隐藏、Esc 与外部点击关闭、顶层渲染。

| 属性 | 作用 |
| --- | --- |
| `popover` | 自动弹出层（关其他 popover、Esc/外部点击关闭） |
| `popover="manual"` | 手动关闭，不自动关其他 |
| `popovertarget` | 触发按钮指向的目标 |
| `popovertargetaction` | `toggle`（默认）/ `show` / `hide` |

`popover` 与 `dialog` 的区别：

| | `popover` | `dialog` |
| --- | --- | --- |
| 用途 | 提示、菜单、浮层 | 需要用户决策的模态框 |
| 焦点 | 不锁定焦点 | 锁定焦点、背景 inert |
| 关掉方式 | Esc / 点外部 | Esc / form method=dialog |
| 是否需 JS | 通常不需要 | 需要 `showModal()` |

## datalist：输入候选

```html
<label for="lang">语言</label>
<input id="lang" name="lang" list="languages">
<datalist id="languages">
  <option value="Python"><option value="JavaScript"><option value="Rust">
</datalist>
```

提供自动补全候选，但**允许输入任意值**（不像 `<select>` 只能选）。适合标签、语言、城市这类"可推荐但不强制"的输入。

## 其他原生交互

| 元素 / 属性 | 作用 |
| --- | --- |
| `<input type="color">` | 取色器 |
| `<input type="range">` | 滑块 |
| `<input type="date">` | 日期选择器 |
| `contenteditable` | 让元素可直接编辑（慎用，富文本编辑器仍需大量工作） |
| `draggable` | HTML 拖拽 API（复杂场景建议评估库） |
| `spellcheck` | 拼写检查开关 |

## 为什么优先原生

| 维度 | 原生元素 | 自己用 div 模拟 |
| --- | --- | --- |
| 键盘操作 | 自带（Tab、Enter、Esc） | 全部手写 |
| 焦点管理 | 自动 | 极易漏 |
| 读屏支持 | 自带角色与状态 | 需补 ARIA |
| 顶层与遮罩 | top layer，无视 z-index | 层叠上下文坑多 |
| 代码量 | 几行 HTML | 数百行 JS/CSS |

**选择顺序：纯 HTML → HTML + 少量 JS → 自己造组件**。每往下走一步，维护成本都上升。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [表单验证与原生约束]({{ '/posts/html-validation/' | relative_url }}) |
| 卷二 · 本篇 | 原生交互元素 |
| 卷二 · 下一篇 | [可访问性与 ARIA 基础]({{ '/posts/html-a11y/' | relative_url }}) |
| 相关 | [浏览器运行环境与事件机制]({{ '/posts/javascript-dom-events/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**用 div 模拟对话框**。焦点、Esc、背景隔离、层叠全是坑，用 `dialog`。

**`<summary>` 不是 `<details>` 第一个子元素**。折叠行为异常。

**`popover` 当模态框用**。它不锁焦点，需要决策请用 `dialog.showModal()`。

**`dialog` 忘写 `form method="dialog"` 或关闭逻辑**。用户可能关不掉。

**浏览器兼容性没查**。新特性用前查 Can I Use，必要时提供降级。

## 小结

- `details` + `summary` 实现折叠面板，同名 `name` 可做手风琴
- `dialog.showModal()` 提供完整模态能力：焦点锁定、背景 inert、Esc、top layer
- `popover` + `popovertarget` 零 JS 实现提示与菜单，不锁焦点
- `datalist` 给输入框加可选候选
- **能用原生就别自己造**：键盘、焦点与读屏支持是原生元素最大的隐性价值

下一篇系统讲可访问性与 ARIA，把前面埋下的线索串起来。

想深入的话，从这几个地方入手：

- [MDN：details 元素](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/details)
- [MDN：dialog 元素](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/dialog)
- [MDN：Popover API](https://developer.mozilla.org/zh-CN/docs/Web/API/Popover_API)
