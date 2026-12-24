---
title: CSS 架构与命名
date: 2026-12-24 14:18:00 +0800
categories: [技术教程]
tags: [CSS, 架构, BEM]
---

这是「CSS 教程系列」卷四第 2 篇。单个页面写几十行 CSS 很轻松，项目大了之后样式互相覆盖、类名撞车、删一条怕弄坏三处，才是真正的问题。这篇讲怎么组织 CSS 让它可持续维护。

## 问题从哪来

```css
/* 全局命名，谁都能改 */
.title { font-size: 2rem; }
.box { padding: 16px; }
.red { color: red; }
```

三个隐患：

1. **命名冲突**：不同组件都叫 `.title`，后加载的覆盖前面的
2. **选择器越来越长**：为了赢过别人，不断加父级前缀或 `!important`
3. **不敢删**：不知道某条规则还有没有地方用

解法是给样式建立**作用域与分层**。

## BEM：块-元素-修饰符

BEM 是一种命名约定，把组件结构编码进类名：

```css
/* Block：独立组件 */
.card { ... }

/* Element：组件内部部分，用双下划线 */
.card__title { ... }
.card__body  { ... }

/* Modifier：状态或变体，用双连字符 */
.card--featured { border-color: #2563eb; }
.card__title--large { font-size: 1.5rem; }
```

```html
<article class="card card--featured">
  <h2 class="card__title card__title--large">标题</h2>
  <div class="card__body">内容</div>
</article>
```

优点：

- 类名自带归属，不会撞车
- 选择器基本都是单类（权重 0-1-0），覆盖可预测
- 看 HTML 就知道结构关系

缺点：类名偏长，写起来啰嗦。适合中大型、长生命周期的项目。

## CSS Modules：自动局部作用域

现代构建工具（Vite 原生支持，见[构建工具：Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }})）提供 CSS Modules：

```css
/* Card.module.css */
.card { padding: 16px; }
.title { font-size: 1.25rem; }
```

```jsx
import styles from './Card.module.css'

export function Card() {
  return <div className={styles.card}><h2 className={styles.title}>标题</h2></div>
}
```

构建时 `.card` 被自动改写成带哈希的唯一类名（如 `_card_1a2b3`），**组件间彻底不冲突**，本地仍写短名。

适合组件化框架（React / Vue / Svelte），现在是前端项目最主流的方案之一。

## @layer：显式分层控制层叠

卷一第 1 篇提过 `@layer`，这里看它在架构里的作用：

```css
@layer reset, base, components, utilities;

@layer reset {
  *, *::before, *::after { box-sizing: border-box; }
  body { margin: 0; }
}

@layer base {
  a { color: #2563eb; }
}

@layer components {
  .btn { padding: 8px 16px; }
}

@layer utilities {
  .mt-4 { margin-top: 1rem; }   /* 再简单也能赢过 components 里的高权重 */
}
```

**层顺序先于选择器权重**：`utilities` 层里的单类永远赢过 `components` 层里的 ID。这把"靠 specificity 博弈"变成了"按职责分层"，大型项目尤其受益。

## 变量驱动的设计 Token

把颜色、间距、字号、圆角抽成语义化变量：

```css
:root {
  --color-bg: #ffffff;
  --color-surface: #f8fafc;
  --color-primary: #2563eb;
  --color-text: #1a1a1a;
  --color-text-muted: #64748b;

  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-4: 1rem;
  --space-6: 1.5rem;

  --radius-sm: 4px;
  --radius-md: 8px;
}

.card {
  background: var(--color-bg);
  padding: var(--space-4);
  border-radius: var(--radius-md);
  color: var(--color-text-muted);
}
```

**语义命名**（`--color-primary`）比**值命名**（`--blue-500`）更好：换主题时只改变量值，不必满仓库替换颜色。本站 Chirpy 主题就是这种变量驱动的方式。

## 文件组织

按项目规模逐步演进：

**小项目（单文件）**：

```text
styles.css
```

**中等项目（按职责拆）**：

```text
styles/
├── tokens.css        # 变量与主题
├── reset.css         # 基础重置
├── layout.css        # 页面骨架
├── components/       # 组件样式
│   ├── card.css
│   └── button.css
└── utilities.css     # 工具类
```

**组件化项目（样式随组件走）**：

```text
src/
└── components/
    └── Card/
        ├── Card.jsx
        └── Card.module.css
```

没有银弹：原则是**样式靠近使用它的地方**，共享的放全局，组件独有的随组件。

## 减少全局污染

- 基础重置只做必要的（box-sizing、margin 清零），别把浏览器默认样式全扒光
- 避免裸元素选择器写组件样式（`button { ... }`），用类限定
- 第三方样式用 `@layer` 或局部容器隔离，别让它参与你的层叠博弈

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [现代选择器与容器查询]({{ '/posts/css-modern/' | relative_url }}) |
| 卷四 · 本篇 | CSS 架构与命名 |
| 卷四 · 后续 | [预处理器与 Tailwind]({{ '/posts/css-preprocessors/' | relative_url }}) · CSS 性能与调试实践（待发布） |
| 总览 | [CSS 学习路线总览]({{ '/posts/css-roadmap/' | relative_url }}) |
| 导航页 | [CSS 系列]({{ '/css/' | relative_url }}) |

## 踩坑与最佳实践

**全局裸类名 `.title`、`.box`**。用 BEM 或 CSS Modules 建立作用域。

**靠加深选择器解决覆盖**。用 `@layer` 分层，或调整导入顺序。

**颜色直接写死在组件里**。抽成语义化 token 变量。

**CSS 文件按字母堆一个目录**。按职责或组件组织，样式靠近使用处。

**把重置写得过重**。只重置真正需要的默认样式。

## 小结

CSS 架构的核心是**控制作用域与层叠**：

- **BEM** 用命名约定表达组件归属，选择器权重低且可预测
- **CSS Modules** 由构建工具自动生成局部类名，组件化项目首选
- **`@layer`** 把层叠顺序显式化，按职责分层而非拼权重
- **语义化变量**做设计 Token，主题切换与统一改版都更轻松

下一篇比较两条路线：Sass 预处理器与 Tailwind 原子化 CSS，看看各适合什么团队。

想深入的话，从这几个地方入手：

- [BEM 官方文档](https://getbem.com/)
- [MDN：@layer](https://developer.mozilla.org/zh-CN/docs/Web/CSS/@layer)
- [Vite：CSS Modules](https://vite.dev/guide/features.html#css-modules)
