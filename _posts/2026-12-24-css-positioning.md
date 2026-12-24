---
title: 定位与层叠上下文
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, position, z-index]
---

这是「CSS 教程系列」卷二第 4 篇。Flexbox 和 Grid 解决"元素怎么排"，定位解决"元素放在哪一层、怎么相对某个参照物偏移"。而 `z-index` 为什么有时怎么调都没用，答案在**层叠上下文**。

## position 的五个值

| 值 | 参照物 | 是否脱离文档流 |
| --- | --- | --- |
| `static` | 正常文档流（默认） | 否 |
| `relative` | 自身原位置 | 否（仍占位） |
| `absolute` | 最近的非 `static` 祖先 | **是** |
| `fixed` | 视口 | **是** |
| `sticky` | 最近滚动祖先 + 自身原位置 | 否（滚动时吸附） |

### relative：微调与定位容器

```css
.badge {
  position: relative;
  top: -4px;         /* 相对原位置向上偏 4px，原位置仍保留 */
}
```

`relative` 最常见的用途其实不是偏移，而是**给 `absolute` 子元素提供参照物**：

```css
.card { position: relative; }
.card .close {
  position: absolute;
  top: 8px; right: 8px;   /* 相对 .card 的 padding box 定位 */
}
```

### absolute：脱离流，相对最近定位祖先

```css
.dropdown {
  position: absolute;
  top: 100%;
  left: 0;
}
```

- 若没有任何非 `static` 祖先，则相对初始包含块（通常是视口）定位
- 脱离文档流后不占位，后面的元素会顶上来
- 常用 `inset` 简写：`inset: 0` 等于 `top/right/bottom/left: 0`

居中一个绝对定位且尺寸已知的盒子：

```css
.modal {
  position: absolute;
  inset: 0;
  margin: auto;
  width: 400px;
  height: 200px;
}
```

更通用（尺寸未知）的写法是 `left: 50%; top: 50%; transform: translate(-50%, -50%);`（卷三第 14 篇讲 transform）。

### fixed：固定在视口

```css
.navbar {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
}
```

注意：若祖先元素设了 `transform`、`filter`、`perspective`、`contain: paint` 等属性，`fixed` 会**相对该祖先而非视口**定位——这是很隐蔽的坑。

### sticky：滚动吸附

```css
.toc {
  position: sticky;
  top: 20px;    /* 滚到距顶部 20px 时吸附 */
}
```

特性：

- 在正常流中占位，滚动到阈值才"粘住"
- 只在**最近的滚动祖先**范围内生效，超出其容器就不再吸附
- 祖先设了 `overflow: hidden` / `auto` / `scroll` 常导致 sticky 失效（滚动容器变了）
- `top` / `bottom` 等阈值必填至少一个，否则不生效

目录、表头、侧栏跟随都是典型场景。本站 Chirpy 主题的侧栏目录就用了 sticky。

## z-index 与层叠上下文

`z-index` 只在同一**层叠上下文（Stacking Context）**内比较。子元素再大的 `z-index` 也逃不出父级所在的层。

### 什么会创建层叠上下文

| 触发条件 | 例子 |
| --- | --- |
| 根元素 | `html` |
| `position` 非 `static` + `z-index` 不是 `auto` | `position: relative; z-index: 1` |
| `opacity` 小于 1 | `opacity: 0.9` |
| `transform` / `filter` / `perspective` 非 `none` | `transform: translateX(0)` |
| `isolation: isolate` | 显式创建，推荐 |
| `display: flex` / `grid` 的直接子项且 `z-index` 非 `auto` | 常见于 Flex 子项 |
| `mix-blend-mode` 非 `normal`、`contain: paint`、`will-change` 等 |  |

### 经典问题

```html
<div class="parent-a" style="position: relative; z-index: 1;">
  <div class="child" style="position: absolute; z-index: 9999;">弹层</div>
</div>
<div class="parent-b" style="position: relative; z-index: 2;">
  覆盖在上面
</div>
```

`.child` 的 `z-index: 9999` 再大也没用，因为 `.parent-a`（z-index 1）整体低于 `.parent-b`（z-index 2）。

**解法**：调整父级之间的层级，或把弹层移到更高层（如 `body` 下的 portal 容器），而不是无脑加大子元素的 `z-index`。

### 显式创建隔离

```css
.widget { isolation: isolate; }
```

给组件创建独立层叠上下文，内部再怎么设 `z-index` 都不会影响外部——大型项目里很有用。

## 层叠顺序（同一上下文内）

从后往前（后者盖前者）：

```text
1. 背景与边框（容器自身）
2. 负 z-index 的子元素
3. 块级后代
4. 浮动元素
5. 行内后代
6. z-index: auto / 0 的定位元素
7. 正 z-index 的定位元素（数字越大越靠上）
```

`z-index` 只对定位元素（或 Flex/Grid 子项）生效，给普通 `static` 元素写 `z-index` 没用。

## 实战：卡片上的角标与吸顶表头

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>定位示例</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: system-ui, sans-serif; margin: 40px; }
    .card {
      position: relative;
      width: 300px; padding: 20px;
      border: 1px solid #ddd; border-radius: 8px;
    }
    .card .badge {
      position: absolute; top: -10px; right: 12px;
      background: #e11d48; color: #fff;
      padding: 2px 10px; border-radius: 999px; font-size: 0.75rem;
    }
    .table-wrap { max-height: 160px; overflow: auto; margin-top: 30px; }
    table { border-collapse: collapse; width: 100%; }
    th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
    th { position: sticky; top: 0; background: #f1f5f9; }
  </style>
</head>
<body>
  <div class="card">
    <span class="badge">新</span>
    <h3>卡片标题</h3>
    <p>角标相对卡片绝对定位，超出边界也不影响文档流。</p>
  </div>
  <div class="table-wrap">
    <table>
      <thead><tr><th>列 A</th><th>列 B</th></tr></thead>
      <tbody>
        <tr><td>1</td><td>数据</td></tr>
        <tr><td>2</td><td>数据</td></tr>
        <tr><td>3</td><td>数据</td></tr>
        <tr><td>4</td><td>数据</td></tr>
        <tr><td>5</td><td>数据</td></tr>
        <tr><td>6</td><td>数据</td></tr>
      </tbody>
    </table>
  </div>
</body>
</html>
```

存成 `position.html`，滚动表格观察吸顶表头。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [Grid 布局]({{ '/posts/css-grid/' | relative_url }}) |
| 卷二 · 本篇 | 定位与层叠上下文 |
| 卷二 · 下一篇 | 响应式设计与媒体查询（待发布） |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**`z-index` 怎么调都不生效**。先看父级层叠上下文，别无脑加大数字。

**给 `static` 元素写 `z-index`**。无效，需先设 `position` 非 `static`（或用 Flex/Grid 子项）。

**`sticky` 不吸顶**。检查祖先是否设了 `overflow: hidden/auto`，以及是否写了 `top` 等阈值。

**`fixed` 相对祖先而非视口**。祖先有 `transform` / `filter` 等属性会改变参照物。

**`absolute` 满屏乱跑**。给最近的合理祖先加 `position: relative`。

**用大数字 `z-index`（99999）**。按层级规划（如 10 导航、100 弹层），配合 `isolation: isolate`。

## 小结

- `relative` 微调且给绝对定位当参照；`absolute` 相对最近定位祖先、脱离流；`fixed` 相对视口；`sticky` 滚动吸附
- `z-index` 只在**同一层叠上下文**内比较，父级层级决定子级上限
- `transform`、`opacity < 1`、`isolation: isolate` 等都会创建层叠上下文
- 排查层级问题先看上下文树，再调 `z-index`

下一篇讲响应式设计，让布局在不同屏幕尺寸下都好用。

想深入的话，从这几个地方入手：

- [MDN：CSS 定位](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_positioned_layout)
- [MDN：层叠上下文](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_positioned_layout/Understanding_z-index/Stacking_context)
- [MDN：position: sticky](https://developer.mozilla.org/zh-CN/docs/Web/CSS/position#sticky)
