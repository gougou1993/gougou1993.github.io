# React 教程系列 — 设计文档

日期：2026-12-25
仓库：`gougou1993.github.io`（Jekyll + Chirpy + GitHub Actions）

## 意图与原因

截至本日，博客共有 262 篇文章。HTML（16）、CSS（18）、JavaScript（17，含 TS/Vite/Vitest）、Vue.js（12）、微信小程序（12）已齐，但 **React 零覆盖**。React 是另一大主流前端框架，补上后前端框架层完整，并能与 Vue 系列形成对照。

React 与 Vue 的心智模型差异明显：Vue 用响应式代理 + 模板，React 用**不可变状态 + 重新渲染 + JSX**，且生态更依赖社区选型（React Router、TanStack Query、Zustand 等）。

## 目标 / 非目标 / 反目标

**目标**
- 覆盖 React 18/19 从项目创建、JSX、Hooks 到状态、路由、数据获取与工程实践的完整路径
- 每篇带可运行组件示例与决策表
- 与站内 HTML/CSS/JS/TS/Vite 和 Vue 系列衔接，前置知识只引用不重复

**非目标**
- 不覆盖类组件与旧版生命周期迁移细则
- 不深入 Next.js 与服务端渲染实现
- 不重复 JavaScript / TypeScript 基础语法

**反目标**
- 写成 Hook API 字典，缺少渲染模型解释
- 忽略状态不可变性与 Effect 清理等核心约束

## 约束

- 所有新文章用 `categories: [技术教程]` + `tags` 含 `React`
- front matter 遵循既有约定：`title`、`date`（早于当前时间）、`categories`、`tags`
- 中文撰写；示例路径用通用占位符，不出现本机用户名（见 `SOUL.md`）
- 展示 Liquid 或 JSX 表达式用 `raw` 保护；链接闭合 `}}` 写全
- 每篇提交前跑 `JEKYLL_ENV=production bundle exec jekyll build` 与 `htmlproofer`
- 写完先提交，推送单独等用户明确指令
- 新增侧栏按 `SOUL.md` 共识插入认知分组，不追加到末尾

## 方案对比

| 方案 | 内容 | 取舍 |
| --- | --- | --- |
| A. 核心速成 | JSX、组件、Hooks、状态 6 篇 | 快，但路由、数据获取与工程化留空 |
| B. 完整三卷 | 基础与渲染 → Hooks 与状态 → 路由数据工程与实战，12 篇 | 与 Vue/小程序同规格，补齐 React 完整路径 |
| C. 进阶聚焦 | 性能、并发、状态库、SSR 6 篇 | 偏深，缺上手路径 |

**选定 B**。理由：前置语言与工具链已完整，补上另一主流框架形成对照与完整前端能力。

## 系列结构

### 卷一 · 基础与渲染（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 1 | React 入门：创建项目与 JSX | Vite React 模板、JSX 规则、组件与渲染 |
| 2 | props、条件与列表渲染 | 单向数据流、map + key、与 Vue 模板对照 |
| 3 | 事件与表单：受控组件 | onClick/onChange、受控 vs 非受控、与 HTML 表单对照 |
| 4 | 组件结构与组合模式 | 容器/展示分离、children 组合、Compound Components |

### 卷二 · Hooks 与状态（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 5 | 状态与渲染：useState 与不可变性 | 状态更新触发重渲染、函数式更新、不可变操作 |
| 6 | 副作用与清理：useEffect | 依赖数组、清理函数、防竞态、何时不需要 Effect |
| 7 | 派生状态与性能：useMemo/useCallback/useRef | 缓存边界、引用稳定性、ref 与不触发渲染的值 |
| 8 | 状态组织：上提、Context 与 Zustand | 状态上提、Context 边界、轻量外部 Store 与持久化 |

### 卷三 · 路由、数据与工程（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 9 | React Router 与单页应用 | 路由配置、嵌套布局、loader/action、懒加载 |
| 10 | 数据获取与缓存 | fetch + 竞态取消、TanStack Query 思路、加载与错误态 |
| 11 | TypeScript、测试与工程化 | 类型化 props/hooks、Vitest + Testing Library、质量门禁 |
| 12 | 实战：用 React + Vite 做一个内容管理界面 | 与 Vue 实战同题对照，串起全套 |

## 组织方式

- **分类 / 标签**：统一 `categories: [技术教程]` + `tags` 含 `React`，不新建独立分类
- **总览与导航页**：写《React 学习路线总览》；建 `_tabs/react.md`
- **侧栏位置**：按 `SOUL.md` 共识，归入"语言与工程"组，插在 `vue`（7）之后 → `/react/` `order: 8`，`wechat-miniprogram` 顺延 9，`python` 10，`se` 11，`vibe-coding` 12，`agent-tools` 13，`agent-skills` 14，`agent-rag` 15，`plugins` 16，`dsh-workbench` 17，`ade` 18，`fde` 19，`ai-pm` 20，`about` 21
- **互链**：与 HTML/CSS/JS/TS/Vite/Vitest、Vue 系列互链，前置语言与框架基础只引用不重复

## 推进顺序

先写**总览 + 卷一第 1、2、3 篇**，验证系列结构；其余按反馈排期。

## 已做的决定

- 分类统一用 `技术教程` + `React` 标签（用户决定）
- 建 `/react/` 导航页，按共识插在 `vue` 之后（用户决定）
- 以 React 18/19 函数组件 + Hooks 为主线，前置知识以链接引用（实现约束）
- `_tabs/react.md` 只链接已发布篇目，避免死链

## 留给实现者的细节

- 各篇按既有单篇流程推进：给单篇方案 → 用户确认 → 写文件 → 构建与 htmlproofer 验证 → 提交（不自动推送）
- JSX 中的花括号插值须用 `{% raw %}` 保护，避免 Liquid 解析警告
- 示例不含本机用户名与真实密钥，链接闭合写全
