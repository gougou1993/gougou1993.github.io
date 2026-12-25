# Vue.js 教程系列 — 设计文档

日期：2026-12-25
仓库：`gougou1993.github.io`（Jekyll + Chirpy + GitHub Actions）

## 意图与原因

截至本日，博客共有 236 篇文章。HTML（16 篇）、CSS（18 篇）、JavaScript（17 篇，含 TypeScript、Vite、Vitest）已齐，但 **Vue.js 零覆盖**。前端框架层是原生三件套之后的自然延伸，本系列以 Vue 3 组合式 API 为主线补齐这一层。

## 目标 / 非目标 / 反目标

**目标**
- 覆盖 Vue 3 从创建项目到状态管理、路由、测试与实战的完整路径
- 每篇带可运行的 SFC 示例与决策表
- 与站内 HTML/CSS/JS/TS/Vite 文章衔接，平滑过渡

**非目标**
- 不重复讲解 JavaScript / TypeScript 基础语法（链接引用已有文章）
- 不覆盖 Vue 2 Options API 迁移细则
- 不深入服务端渲染（Nuxt）与底层响应式源码实现

**反目标**
- 写成 API 字典，缺少场景与取舍
- 示例依赖复杂脚手架才能理解

## 约束

- 所有新文章用 `categories: [技术教程]` + `tags` 含 `Vue.js`
- front matter 遵循既有约定：`title`、`date`（早于当前时间）、`categories`、`tags`
- 中文撰写；示例路径用通用占位符，不出现本机用户名（见 `SOUL.md`）
- 展示 Liquid 或 GitHub Actions 表达式用 `raw` 保护；链接闭合 `}}` 写全
- 每篇提交前跑 `JEKYLL_ENV=production bundle exec jekyll build` 与 `htmlproofer`
- 写完先提交，推送单独等用户明确指令
- 新增侧栏按 `SOUL.md` 共识插入认知分组，不追加到末尾

## 方案对比

| 方案 | 内容 | 取舍 |
| --- | --- | --- |
| A. 核心速成 | 响应式、模板、组件、路由 6 篇 | 快，但状态管理与工程化留空 |
| B. 完整三卷 | 基础与响应式 → 组件与状态 → 路由工程与实战，12 篇 | 与已有系列同规格，补齐前端框架层 |
| C. 进阶聚焦 | Pinia、Composables、TS、性能优化 6 篇 | 偏深，缺上手路径 |

**选定 B**。理由：前置语言与工具链已完整，补上框架层即可形成前端全栈认知。

## 系列结构

### 卷一 · 基础与响应式（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 1 | Vue 3 入门：创建项目与第一个组件 | npm create vue@latest、SFC 结构、Vite 集成 |
| 2 | 模板语法与指令 | 插值、v-bind/v-on/v-if/v-for/v-show、事件修饰 |
| 3 | 响应式基础：ref、reactive 与 computed | 响应式代理、.value、派生状态、解构陷阱 |
| 4 | 侦听与生命周期 | watch/watchEffect、onMounted 等钩子、清理副作用 |

### 卷二 · 组件与状态（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 5 | 组件通信：props、emits 与 v-model | 单向数据流、类型校验、双向绑定语法糖 |
| 6 | 插槽与组合式函数（Composables） | 默认/具名/作用域插槽、逻辑复用 |
| 7 | Pinia 状态管理 | Store、state/getters/actions、持久化与适用边界 |
| 8 | 依赖注入与组件复用模式 | provide/inject、动态/异步组件、KeepAlive |

### 卷三 · 路由、工程与实战（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 9 | Vue Router 与单页应用 | 路由配置、嵌套、导航守卫、懒加载 |
| 10 | TypeScript 与 Vue | script setup lang=ts、类型化 props/emits |
| 11 | 测试与工程化 | Vitest 组件测试、代码规范、构建与部署 |
| 12 | 实战：用 Vue 3 + Vite 做一个内容管理界面 | 串起响应式、Pinia、Router、测试与部署 |

## 组织方式

- **分类 / 标签**：统一 `categories: [技术教程]` + `tags` 含 `Vue.js`，不新建独立分类
- **总览与导航页**：写《Vue.js 学习路线总览》；建 `_tabs/vue.md`
- **侧栏位置**：按 `SOUL.md` 共识，归入"语言与工程"组，插在 `js`（6）之后 → `/vue/` `order: 7`，`python` 顺延 8，`se` 9，`vibe-coding` 10，`agent-tools` 11，`agent-skills` 12，`agent-rag` 13，`plugins` 14，`dsh-workbench` 15，`ade` 16，`fde` 17，`ai-pm` 18，`about` 19
- **互链**：与 HTML/CSS/JS/TS/Vite/Vitest 文章互链，前置语言与构建细节只引用不重复

## 推进顺序

先写**总览 + 卷一第 1、2、3 篇**，验证系列结构；其余按反馈排期（本次按用户要求一次写完）。

## 已做的决定

- 分类沿用 `技术教程` + `Vue.js` 标签（用户决定）
- 建 `/vue/` 导航页，按共识插在 `js` 之后（用户决定）
- 以 Vue 3 组合式 API 为主线，前置语言与工具链以链接引用（实现约束）
- `_tabs/vue.md` 只链接已发布篇目，避免死链

## 留给实现者的细节

- 示例不含本机用户名与真实密钥
- Liquid 表达式用 `raw` 保护，链接闭合写全，避免构建报错
