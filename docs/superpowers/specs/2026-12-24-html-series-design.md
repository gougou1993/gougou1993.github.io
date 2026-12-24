# HTML 教程系列 — 设计文档

日期：2026-12-24
仓库：`gougou1993.github.io`（Jekyll + Chirpy + GitHub Actions）

## 意图与原因

截至本日，博客共有 122 篇文章。CSS 18 篇、JavaScript 17 篇已齐，但 HTML 零覆盖。前端三件套里只差这一块，且 HTML 的语义化、表单、可访问性、元数据与响应式图片，正是本站静态站点实践的基础。

目标是补齐前端结构层，与 CSS（表现层）、JavaScript（行为层）形成完整体系。

## 目标 / 非目标 / 反目标

**目标**
- 覆盖 HTML 从文档结构到现代特性与工程实践的完整路径
- 强调"HTML 表达结构与语义，不负责样式与行为"的核心观念
- 每篇带可直接运行的 HTML 片段，与本站风格一致

**非目标**
- 不重复讲 CSS 属性与 JS DOM API（以链接引用已有文章）
- 不深入框架模板语法（React/Vue）
- 不覆盖完整的 WCAG 合规审计流程

**反目标**
- 写成标签速查表，罗列属性而缺少判断标准
- 用 div 堆结构、忽略语义与可访问性的示例

## 约束

- 所有新文章用 `categories: [技术教程]` + `tags` 含 `HTML`
- front matter 遵循既有约定：`title`、`date`（早于当前时间）、`categories`、`tags`
- 中文撰写；示例路径用通用占位符，不出现本机用户名（见 `SOUL.md`）
- 展示 Liquid 或 GitHub Actions 表达式用 `raw` 保护；嵌套代码块用四反引号
- 每篇提交前跑 `JEKYLL_ENV=production bundle exec jekyll build` 与 `htmlproofer`
- 写完先提交，推送单独等用户明确指令

## 方案对比

| 方案 | 内容 | 取舍 |
| --- | --- | --- |
| A. 基础速成 | 文档结构、语义化、表单 6 篇 | 快，但可访问性与现代特性留空 |
| B. 完整四卷 | 结构 → 表单交互 → 元数据组件 → 现代与工程，约 16 篇 | 与 CSS/JS 系列同规格，补齐前端三件套 |
| C. 语义与可访问性聚焦 | 语义化、ARIA、表单、SEO 7 篇 | 偏专业方向，缺基础与工程化 |

**选定 B**。理由：HTML 常被低估，补齐后与 CSS/JS 构成完整前端基础，且本站 Jekyll 站点提供真实案例。

## 系列结构

### 卷一 · 基础与文档结构（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 1 | HTML 入门与实战：文档骨架与语法 | DOCTYPE、html/head/body、元素与属性、注释、实体、空白 |
| 2 | 语义化 HTML | header/nav/main/article/section/aside/footer、标题层级 |
| 3 | 文本、链接与列表 | 段落、强调、引用、代码、超链接与 rel、列表 |
| 4 | 图片、音视频与嵌入 | img 属性、figure、audio/video、SVG 内联、iframe |

### 卷二 · 表单与原生交互（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 5 | 表单基础与控件 | form、input 类型、label 关联、select/textarea、fieldset |
| 6 | 表单验证与原生约束 | required/pattern/minlength、type=email、:valid、自定义校验 |
| 7 | 原生交互元素 | details/summary、dialog、popover、input list |
| 8 | 可访问性与 ARIA 基础 | 键盘导航、alt 与 label、语义优先、ARIA 角色与状态 |

### 卷三 · 元数据与组件化（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 9 | head 与 SEO 元数据 | title、description、charset、viewport、canonical、favicon |
| 10 | 结构化数据与社交分享 | JSON-LD、Open Graph、Twitter Card、本站 SEO 实践 |
| 11 | 模板与 Web Components 入门 | template、slot、Custom Elements、Shadow DOM |
| 12 | 脚本与资源加载 | defer/async、type=module、preload/prefetch、CSP |

### 卷四 · 现代 HTML 与工程（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 13 | 响应式图片 | srcset/sizes、picture、WebP/AVIF、懒加载 |
| 14 | HTML 性能与资源优化 | 关键 HTML、DOM 深度、懒加载、第三方脚本 |
| 15 | 验证、检查与调试 | HTML 校验器、DevTools、可访问性审计、htmlproofer |
| 16 | HTML 与静态站点实践 | Jekyll/Liquid 生成 HTML、Markdown 转 HTML、本站案例 |

## 组织方式

- **分类 / 标签**：统一 `categories: [技术教程]` + `tags` 含 `HTML`，不新建独立分类
- **总览与导航页**：写《HTML 学习路线总览》；在 `_tabs/html.md` 建 `/html/` 页面（`order: 10`，接在 `/se/` 的 9 之后）
- **互链**：每篇末尾加"系列导航"块；与 CSS 系列、JS 系列 DOM 篇、GitHub Pages 教程互链

## 推进顺序

先写**总览 + 卷一第 1、2、3 篇**（文档骨架、语义化、文本链接），验证系列结构；其余按反馈排期。

## 已做的决定

- 分类统一用 `技术教程` + `HTML` 标签（用户决定）
- 建 `_tabs/html.md` 导航页，`order: 10`（用户决定）
- 示例为可直接运行的 HTML 片段，不依赖构建工具（实现者默认）
- `_tabs/html.md` 只链接已发布篇目，未发布以纯文本列规划，避免死链

## 留给实现者的细节

- 各篇按既有单篇流程推进：给单篇方案 → 用户确认 → 写文件 → 构建与 htmlproofer 验证 → 提交（不自动推送）
- 样式与 DOM API 以链接引用已有文章，避免重复
- 引用本站 Jekyll 生成的 HTML 作为真实案例
