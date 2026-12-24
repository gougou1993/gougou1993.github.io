---
title: 预处理器与 Tailwind
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, Sass, Tailwind]
---

这是「CSS 教程系列」卷四第 3 篇。原生 CSS 补齐了很多能力，但工程里仍常见两条增强路线：**Sass 预处理器**与 **Tailwind 原子化 CSS**。它们思路相反，适合不同场景。

## Sass：给 CSS 加编程能力

Sass 是 CSS 预处理器，编译后输出普通 CSS。Vite 装了 `sass` 就直接支持 `.scss` 文件（见[构建工具：Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }})）：

```bash
npm install -D sass
```

### 变量与嵌套

```scss
$brand: #2563eb;
$radius: 8px;

.card {
  padding: 16px;
  border-radius: $radius;

  &__title { font-size: 1.2rem; color: $brand; }
  &:hover { box-shadow: 0 4px 12px rgb(0 0 0 / 10%); }
}
```

编译结果：

```css
.card { padding: 16px; border-radius: 8px; }
.card__title { font-size: 1.2rem; color: #2563eb; }
.card:hover { box-shadow: 0 4px 12px rgb(0 0 0 / 10%); }
```

### mixin 与函数

```scss
@mixin respond-to($breakpoint) {
  @media (min-width: $breakpoint) { @content; }
}

.card {
  display: block;
  @include respond-to(768px) { display: grid; }
}
```

`@content` 把调用处的内容插入 mixin，适合封装重复的媒体查询、主题片段。

### @use 模块化

现代 Sass 用 `@use` 替代老的 `@import`：

```scss
// styles.scss
@use "tokens";
@use "components/card";

.btn { color: tokens.$brand; }
```

`@use` 每个文件只加载一次、有命名空间，避免全局变量污染。

### 什么时候还需要 Sass

原生 CSS 已有变量、嵌套、`@layer`、`color-mix()`，Sass 的独特价值剩下：

- 复杂 mixin 与循环生成
- 老项目已有大量 `.scss` 代码
- 需要在编译期做计算与条件逻辑

新项目如果只需变量和嵌套，**原生 CSS 已经够用**，可以少一层构建依赖。本站 Chirpy 主题使用 Sass 编译样式，属于"主题生态已基于 Sass"的情况。

## Tailwind：原子化 CSS

Tailwind 走另一条路：不写自定义类名，直接在 HTML 里组合原子工具类：

```html
<article class="max-w-sm rounded-xl border border-slate-200 bg-white p-6 shadow-sm hover:shadow-md transition-shadow">
  <h2 class="text-lg font-semibold text-slate-900 mb-2">卡片标题</h2>
  <p class="text-sm text-slate-600 leading-relaxed">内容……</p>
</article>
```

对应手写 CSS：

```css
.card { max-width: 24rem; border-radius: .75rem; border: 1px solid #e2e8f0;
        background: #fff; padding: 1.5rem; box-shadow: 0 1px 2px rgb(0 0 0 / .05); }
```

### 安装（Vite）

```bash
npm install -D tailwindcss @tailwindcss/vite
```

```ts
// vite.config.ts
import tailwindcss from '@tailwindcss/vite'
import { defineConfig } from 'vite'

export default defineConfig({ plugins: [tailwindcss()] })
```

```css
/* src/style.css */
@import "tailwindcss";
```

### 核心理念

- **原子类**：每个类只做一件事（`p-6`、`text-lg`、`flex`）
- **设计系统内置**：间距、色板、字号是一套一致的刻度，不容易"每个按钮差两像素"
- **样式与结构同处**：改组件不用在两个文件间跳
- **构建时裁剪**：只输出实际用到的类，产物很小

### 变体与自定义

```html
<div class="flex gap-4 md:grid md:grid-cols-3 dark:bg-slate-900">
<button class="bg-blue-600 hover:bg-blue-700 focus-visible:outline-2 ...">
```

`md:` 是响应式变体，`dark:` 是主题变体，`hover:` 是状态变体。自定义主题在 CSS 里配：

```css
@theme {
  --color-brand: #2563eb;
  --font-sans: system-ui, sans-serif;
}
```

之后就能用 `bg-brand`、`font-sans`。

## 怎么选

| 维度 | 原生 CSS | Sass | Tailwind |
| --- | --- | --- | --- |
| 额外依赖 | 无 | 编译依赖 | 构建插件 |
| 学习成本 | 低 | 低 | 中（要记类名与设计刻度） |
| 样式与结构 | 分离 | 分离 | 同处 |
| 一致性 | 靠团队约定 | 靠团队约定 | 框架内置刻度 |
| 适合 | 小项目、内容站、主题开发 | 已有 Sass 生态 | 组件化应用、追求快速迭代 |

我的判断：

- **内容站 / 博客主题**：原生 CSS 或 Sass（本站 Chirpy 主题就是 Sass + CSS 变量），因为样式需要按语义组织、便于用户覆盖
- **中大型组件化 Web 应用**：Tailwind 与 CSS Modules 都是成熟选择，看团队偏好
- **别混用太多体系**：Sass + Tailwind + BEM 三层叠在一起，维护成本反而最高

> 工具之争没有绝对答案。关键是团队统一、产出可维护，别让样式成为瓶颈。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [CSS 架构与命名]({{ '/posts/css-architecture/' | relative_url }}) |
| 卷四 · 本篇 | 预处理器与 Tailwind |
| 卷四 · 下一篇 | [CSS 性能与调试实践]({{ '/posts/css-performance/' | relative_url }}) |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**`@import` 老语法**。Sass 新版用 `@use`，避免重复加载与全局污染。

**过度嵌套 Sass**。生成的选择器又长又重，控制在两三层内。

**原生 CSS 已够用却引入 Sass**。新项目先评估是否真的需要 mixin/循环。

**HTML 里堆几十个 Tailwind 类**。超过一定长度应抽成组件或 `@apply` 复用。

**同时混用多套样式体系**。选一条主线走到底。

## 小结

- **Sass** 给 CSS 加变量、嵌套、mixin 与模块化（`@use`），适合已有生态或需要编译期逻辑的项目
- **Tailwind** 用原子类 + 内置设计刻度把样式写进 HTML，构建时裁剪，适合组件化应用快速迭代
- 原生 CSS 这些年补上了变量、嵌套、`@layer`、`color-mix()`，很多场景不再需要预处理器
- 选型看项目类型与团队约定，别叠太多体系

最后一篇讲 CSS 性能与调试，把 DevTools 排查流程补上。

想深入的话，从这几个地方入手：

- [Sass 官方文档](https://sass-lang.com/documentation/)
- [Tailwind CSS 文档](https://tailwindcss.com/docs)
- [MDN：CSS 嵌套](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_nesting)
