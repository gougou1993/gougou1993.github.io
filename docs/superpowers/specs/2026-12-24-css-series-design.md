# CSS 教程系列 — 设计文档

日期：2026-12-24
仓库：`gougou1993.github.io`（Jekyll + Chirpy + GitHub Actions）

## 意图与原因

截至本日，博客共有 84 篇文章。JavaScript 系列 17 篇（含 DOM 与事件、Fetch/CORS、Vite、TypeScript）已齐，但 CSS 零覆盖。CSS 是前端三件套的最后一块，也是本站 Chirpy 主题（Sass、CSS 变量、响应式布局）的基础。

目标是把 CSS 从零散查资料，升级为一条完整学习路径：基础机制 → 布局 → 视觉动效 → 现代 CSS 与工程，与 JavaScript 系列衔接，补齐前端表现层。

## 目标 / 非目标 / 反目标

**目标**
- 覆盖 CSS 从核心机制到现代工程特性的完整路径
- 重点讲清布局（Flexbox / Grid / 响应式）与层叠机制
- 每篇带可运行 HTML + CSS 示例，与本站风格一致

**非目标**
- 不覆盖 UI 框架组件库（Bootstrap / MUI 等）
- 不深入设计系统与视觉设计理论
- 不重写已有 JS 系列文章（通过互链衔接）

**反目标**
- 写成属性手册，罗列参数而缺少机制解释
- 示例依赖复杂构建环境才能运行

## 约束

- 所有新文章用 `categories: [技术教程]` + `tags` 含 `CSS`
- front matter 遵循既有约定：`title`、`date`（早于当前时间）、`categories`、`tags`
- 中文撰写；示例路径用通用占位符，不出现本机用户名（见 `SOUL.md`）
- 展示 Liquid 或 GitHub Actions 表达式用 `raw` 保护；嵌套代码块用四反引号
- 每篇提交前跑 `JEKYLL_ENV=production bundle exec jekyll build` 与 `htmlproofer`
- 写完先提交，推送单独等用户明确指令

## 方案对比

| 方案 | 内容 | 取舍 |
| --- | --- | --- |
| A. 核心基础 | 选择器、盒模型、布局 6 篇 | 快，但现代特性与工程化仍散 |
| B. 完整四卷 | 基础 → 布局 → 视觉动效 → 现代 CSS 与工程，约 18 篇 | 与 JS/Python 系列同规格，补齐前端三件套 |
| C. 布局聚焦 | Flexbox/Grid/响应式 6 篇 | 实用，但基础与工程化断层 |

**选定 B**。理由：JS 系列已覆盖行为，CSS 补上表现，且本站主题本身可作为现成案例。

## 系列结构

### 卷一 · 基础与核心概念（5 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 1 | CSS 入门与实战：层叠、继承与样式来源 | 样式生效机制、层叠规则、继承、`!important`、浏览器默认值 |
| 2 | 选择器与优先级 | 基础/组合/伪类/伪元素选择器、specificity、`:where`/`:is` |
| 3 | 盒模型与尺寸 | content-box vs border-box、margin 折叠、`box-sizing`、overflow |
| 4 | 颜色、单位与自定义属性 | 颜色表示、`rem`/`em`/`vw`/`clamp()`、CSS 变量 |
| 5 | 排版与字体 | font 栈、行高、字号、文本对齐、Web 字体与加载性能 |

### 卷二 · 布局（5 篇，重点卷）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 6 | 文档流与 display | 块级/行内/行内块、BFC、正常流与脱离流 |
| 7 | Flexbox 布局 | 主轴/交叉轴、对齐、`flex-grow/shrink`、常见模式 |
| 8 | Grid 布局 | 网格轨道、`grid-template-areas`、隐式网格、`auto-fit/minmax` |
| 9 | 定位与层叠上下文 | `relative`/`absolute`/`fixed`/`sticky`、`z-index` 与 stacking context |
| 10 | 响应式设计与媒体查询 | 断点、`@media`、流式布局、移动优先 |

### 卷三 · 视觉与动效（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 11 | 背景、渐变与遮罩 | 多层 background、线性/径向渐变、`background-clip` |
| 12 | 圆角、阴影与边框 | `border-radius`、`box-shadow`/`text-shadow`、性能考量 |
| 13 | 过渡与关键帧动画 | `transition`、`@keyframes`、`animation`、`prefers-reduced-motion` |
| 14 | transform 与合成层 | `translate`/`rotate`/`scale`、GPU 合成、动画优先 transform |

### 卷四 · 现代 CSS 与工程（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 15 | 现代选择器与容器查询 | `:has()`、CSS 嵌套、`@container`、逻辑属性 |
| 16 | CSS 架构与命名 | BEM、CSS Modules、`@layer`、组件化样式 |
| 17 | 预处理器与 Tailwind | Sass 变量/嵌套/mixin、原子化 CSS 取舍 |
| 18 | CSS 性能与调试实践 | 选择器与重排重绘、关键 CSS、DevTools、结合 Vite 与本站主题 |

## 组织方式

- **分类 / 标签**：统一 `categories: [技术教程]` + `tags` 含 `CSS`，不新建独立分类
- **总览与导航页**：写《CSS 学习路线总览》；在 `_tabs/css.md` 建 `/css/` 页面（`order: 8`，接在 `/python/` 的 7 之后）
- **互链**：每篇末尾加"系列导航"块；与 JS 系列的 DOM、Vite 教程互链

## 推进顺序

先写**总览 + 卷一第 1、2、3 篇**（层叠、选择器、盒模型），验证系列结构；其余按反馈排期。

## 已做的决定

- 分类统一用 `技术教程` + `CSS` 标签（用户决定）
- 建 `_tabs/css.md` 导航页，`order: 8`（用户决定）
- HTML + CSS 示例尽量独立可运行，不依赖构建工具（实现者默认）
- `_tabs/css.md` 只链接已发布篇目，未发布以纯文本列规划，避免死链

## 留给实现者的细节

- 各篇按既有单篇流程推进：给单篇方案 → 用户确认 → 写文件 → 构建与 htmlproofer 验证 → 提交（不自动推送）
- 示例用通用占位符，不出现本机用户名
- 卷二与卷四适当引用本站 Chirpy 主题的响应式与 Sass 实践作为对照
