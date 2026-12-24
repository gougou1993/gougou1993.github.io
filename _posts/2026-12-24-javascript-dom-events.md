---
title: 浏览器运行环境与事件机制
date: 2026-12-24 12:53:00 +0800
categories: [技术教程]
tags: [JavaScript, DOM, 事件]
---

这是「JavaScript 教程系列」卷三第 1 篇。卷一、卷二讲的是语言与异步，无论在 Node 还是浏览器都成立。卷三进入浏览器特有部分：DOM、事件、网络、存储。

浏览器里的 JavaScript 多了一个 `window` 全局对象，能操作 DOM（文档对象模型）、响应事件、发起网络请求。这篇讲 DOM 与事件机制。

## DOM 是什么

浏览器把 HTML 解析成一棵树，每个标签、文本、属性都是节点，JS 通过 DOM API 读写这棵树：

```html
<!DOCTYPE html>
<html>
  <body>
    <div id="app">
      <h1>标题</h1>
      <button class="btn">点我</button>
    </div>
  </body>
</html>
```

```text
document
 └── html
      └── body
           └── div#app
                ├── h1
                └── button.btn
```

### 查找元素

```js
document.getElementById('app')            // 单个，最快
document.querySelector('.btn')            // 单个，CSS 选择器
document.querySelectorAll('li.item')      // NodeList，全部匹配
```

`querySelector` / `querySelectorAll` 支持完整 CSS 选择器，日常最常用。

### 修改内容与属性

```js
const title = document.querySelector('h1')
title.textContent = '新标题'          // 纯文本，安全
title.innerHTML = '<em>新标题</em>'    // 解析 HTML，有 XSS 风险

const btn = document.querySelector('.btn')
btn.disabled = true
btn.dataset.state = 'loading'         // 对应 data-state="loading"
btn.classList.add('active')
btn.classList.toggle('open')
```

> **能用 `textContent` 就别用 `innerHTML`**。把用户输入拼进 `innerHTML` 会造成 XSS（跨站脚本）漏洞。

### 创建与插入节点

```js
const li = document.createElement('li')
li.textContent = '新项目'
document.querySelector('ul').append(li)
```

频繁批量插入时，用 `DocumentFragment` 或现代框架，避免反复触发重排。

## 事件机制

浏览器通过事件把用户操作、网络完成、定时器等通知给 JS。

### 绑定监听

```js
const btn = document.querySelector('.btn')
btn.addEventListener('click', event => {
  console.log('点击了', event.target)
})

// 加选项
btn.addEventListener('click', handler, { once: true })     // 只触发一次
window.addEventListener('scroll', handler, { passive: true }) // 不调用 preventDefault，滚动更顺
```

`addEventListener` 可叠加多个监听器，比 `onclick = ...` 灵活（后者会覆盖）。

移除监听器必须传**同一个函数引用**：

```js
function onClick(e) { /* ... */ }
btn.addEventListener('click', onClick)
btn.removeEventListener('click', onClick)
```

传箭头函数字面量两次，引用不同，移不掉。

### 冒泡与捕获

事件传播分三阶段：

```text
捕获：window → document → ... → 目标元素
目标：目标元素本身
冒泡：目标元素 → ... → document → window
```

```js
container.addEventListener('click', handler, true)   // 捕获阶段
container.addEventListener('click', handler, false)  // 冒泡阶段（默认）
```

`event.stopPropagation()` 阻止继续传播；`event.preventDefault()` 阻止默认行为（如表单提交、链接跳转），两者作用不同。

### 事件委托

不在每个子元素上绑监听，而是在共同父元素上绑一个，靠 `event.target` 判断来源：

```js
document.querySelector('#list').addEventListener('click', event => {
  const btn = event.target.closest('button[data-id]')
  if (!btn) return
  console.log('点击了条目：', btn.dataset.id)
})
```

好处：

- 动态新增的子元素自动生效，不用重新绑定
- 只挂一个监听器，内存与性能更好

`closest` 从 `event.target` 向上找最近匹配的选择器，解决点到子元素图标时的定位问题。

## 常见事件

| 类别 | 事件 |
| --- | --- |
| 鼠标 | `click`、`dblclick`、`mousedown`、`mouseover` |
| 键盘 | `keydown`、`keyup`、`input` |
| 表单 | `submit`、`change`、`focus`、`blur` |
| 窗口 | `resize`、`scroll`、`load`、`DOMContentLoaded` |
| 剪贴板 | `copy`、`paste` |

`DOMContentLoaded` 在 HTML 解析完成时触发（不必等图片）；`load` 要等所有资源加载完。初始化 DOM 逻辑用前者更快。

### 表单与输入法

输入框实时响应要用 `input`，不是 `keydown`——中文输入法组合、粘贴、拖拽填充都不会触发完整的 `keydown` 序列。

```js
input.addEventListener('input', e => {
  console.log(e.target.value)
})
```

## 渲染与动画

DOM 修改会触发样式计算、布局、绘制。频繁读写布局属性会造成**强制同步布局（layout thrashing）**：

```js
// ❌ 交替读写，每次读都迫使浏览器重新布局
for (const el of elements) {
  el.style.width = '100px'
  console.log(el.offsetWidth)
}

// ✅ 先批量读，再批量写
const widths = elements.map(el => el.offsetWidth)
elements.forEach((el, i) => { el.style.width = `${widths[i] + 10}px` })
```

动画优先用 CSS `transform` / `opacity`（走合成层，不触发布局），需要 JS 逐帧驱动时用 `requestAnimationFrame`：

```js
function animate(time) {
  // time 是浏览器给出的帧时间戳
  element.style.transform = `translateX(${time % 1000}px)`
  requestAnimationFrame(animate)
}
requestAnimationFrame(animate)
```

它会在下一次重绘前调用，和屏幕刷新同步，比 `setInterval` 更流畅省电。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 本篇 | 浏览器运行环境与事件机制 |
| 卷三 · 后续 | [Fetch、CORS 与网络请求]({{ '/posts/javascript-fetch-cors/' | relative_url }}) · 浏览器存储与本地状态（待发布） |
| 卷二 · 前篇 | [实战：并发请求与重试工具]({{ '/posts/javascript-concurrency-tool/' | relative_url }}) |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**把用户输入拼进 `innerHTML`**。XSS 风险，用 `textContent`。

**移除监听器时传新函数**。`removeEventListener` 必须传原引用。

**给大量子元素逐个绑事件**。用事件委托挂在父元素上。

**用 `keydown` 监听输入框内容**。用 `input`，兼容输入法与粘贴。

**交替读写布局属性**。先批量读、再批量写。

**用 `setInterval` 做动画**。用 `requestAnimationFrame`。

## 小结

浏览器里的 JS 通过 DOM 操作页面、通过事件响应用户：

- 查元素用 `querySelector` / `getElementById`；改文本用 `textContent`，避免 `innerHTML` 的 XSS
- 事件传播分捕获与冒泡，用 `addEventListener` 绑定，注意移除时传同一引用
- **事件委托**挂在父元素上，动态子元素自动生效，性能更好
- 动画与布局：避免强制同步布局，动画用 CSS transform 或 `requestAnimationFrame`

下一篇讲浏览器怎么发网络请求，以及绕不开的 CORS。

想深入的话，从这几个地方入手：

- [MDN：DOM 简介](https://developer.mozilla.org/zh-CN/docs/Web/API/Document_Object_Model/Introduction)
- [MDN：事件介绍](https://developer.mozilla.org/zh-CN/docs/Learn/JavaScript/Building_blocks/Events)
- [MDN：requestAnimationFrame](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/requestAnimationFrame)
