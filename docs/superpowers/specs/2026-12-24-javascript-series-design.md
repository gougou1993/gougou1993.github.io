# JavaScript 教程系列 — 设计文档

日期：2026-12-24
仓库：`gougou1993.github.io`（Jekyll + Chirpy + GitHub Actions）

## 意图与原因

截至本日，博客共有 48 篇文章。JavaScript 生态只覆盖了工具链三篇（nvm、npm、pnpm），语言本身、异步、浏览器、TypeScript、测试、构建、框架均为空白。

目标是把 JS 内容从零散工具 tutorial 升级为一条完整学习路径：从装环境、语言核心、异步、浏览器，到工程化与 TypeScript，并与已有的 Git、Linux、GitHub Actions、AI 工程教程形成互链。

## 目标 / 非目标 / 反目标

**目标**
- 覆盖现代 JavaScript 从基础到工程化的完整路径
- 把已有 nvm / npm / pnpm 三篇纳入系列，补回链与导航
- 每篇带可运行的代码示例，与本站风格一致

**非目标**
- 不覆盖 React / Vue 等前端框架（如需可扩展为卷五）
- 不深入 Node 服务端开发（如 Express、数据库集成）
- 不重写现有 3 篇工具链文章正文（只补回链）

**反目标**
- 写得像语言规范文档，堆砌概念而缺少实战
- 示例依赖过重或需要复杂环境才能跑通

## 约束

- 所有新文章用 `categories: [技术教程]` + `tags` 含 `JavaScript`
- front matter 遵循既有约定：`title`、`date`（早于当前时间）、`categories`、`tags`
- 中文撰写；示例路径用通用占位符，不出现本机用户名（见 `SOUL.md`）
- 展示 Liquid 或 GitHub Actions 表达式用 `raw` 保护；嵌套代码块用四反引号
- 每篇提交前跑 `JEKYLL_ENV=production bundle exec jekyll build` 与 `htmlproofer`
- 按既有习惯：写完先提交，推送单独等用户明确指令

## 方案对比

| 方案 | 内容 | 取舍 |
| --- | --- | --- |
| A. 语言核心 | 只补语言本身 6 篇 | 快，但工程化与前端仍散 |
| B. 完整四卷 | 语言 → 异步 → 浏览器 → 工程化，约 17 篇（含现有 3 篇） | 形成完整路径；工作量最大 |
| C. 工程化聚焦 | TypeScript + 构建 + 测试 7 篇 | 贴近项目，但语言基础断层 |

**选定 B**。理由：已有 nvm/npm/pnpm 打底，补齐语言核心与工程化后即可形成闭环，与现有教程体系契合。

## 系列结构

### 卷一 · 语言核心（6 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 1 | JavaScript 入门与实战：变量、类型与函数 | 运行模型、`let/const`、原始类型与对象、函数与作用域、闭包 |
| 2 | 数组、对象与常用内置 API | `map/filter/reduce`、解构、展开、`JSON`、`Map/Set` |
| 3 | 原型、类与 this | 原型链、`class`、继承、`this` 绑定规则 |
| 4 | 模块系统：从 CommonJS 到 ESM | `require` vs `import`、`type` 字段、循环依赖 |
| 5 | 错误处理与调试 | 异常、try/catch/finally、自定义 Error、Node/浏览器调试 |
| 6 | 事件循环与并发模型 | 调用栈、任务队列、微任务、同步/异步执行顺序 |

### 卷二 · 异步编程（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 7 | Promise 入门与实战 | 状态机、链式调用、组合方法、`Promise.all` 等 |
| 8 | async/await 与异步流程控制 | 语法、错误传播、并发与串行、超时与取消 |
| 9 | 异步迭代与 Stream | `for await`、Node Stream、背压 |
| 10 | 实战：写一个并发请求与重试工具 | 限流、重试、超时、AbortSignal |

### 卷三 · 浏览器与 DOM（3 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 11 | 浏览器运行环境与事件机制 | DOM 树、事件冒泡与捕获、委托、`requestAnimationFrame` |
| 12 | Fetch、CORS 与网络请求 | `fetch`、状态码、CORS、凭证、中断请求 |
| 13 | 浏览器存储与本地状态 | Cookie / localStorage / sessionStorage / IndexedDB |

### 卷四 · 工程化与 TypeScript（现有 3 篇 + 新 4 篇）

已有：[nvm](../../_posts/2026-12-22-nvm-tutorial.md)、[npm](../../_posts/2026-12-22-npm-tutorial.md)、[pnpm](../../_posts/2026-12-22-pnpm-tutorial.md)，各补一行回链到总览。

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 14 | TypeScript 入门与实战 | 类型标注、接口与类型别名、泛型、类型收窄 |
| 15 | 构建工具：Vite 与打包 | 模块打包、dev server、HMR、生产构建 |
| 16 | JavaScript 测试入门 | 单元测试、mock、异步测试、Vitest |
| 17 | 代码规范与质量工具 | ESLint、Prettier、格式化与 CI 集成 |

## 组织方式

- **分类 / 标签**：统一 `categories: [技术教程]` + `tags` 含 `JavaScript`，不新建独立分类
- **总览与导航页**：写《JavaScript 学习路线总览》；在 `_tabs/js.md` 建 `/js/` 页面（`order: 6`），链接全部篇目
- **互链**：每篇末尾加"系列导航"块；与 nvm/npm/pnpm、Git、Actions、AI 教程互链

## 推进顺序

先写**总览 + 卷一第 1、4、6 篇**（语言入门、模块系统、事件循环），验证系列结构；其余按反馈排期。

## 已做的决定

- 分类统一用 `技术教程` + `JavaScript` 标签（用户决定）
- 建 `_tabs/js.md` 导航页，`order: 6`（用户决定；与 `/plugins/` 的 `order: 4`、`/about/` 的 `order: 5` 衔接）
- 现有 3 篇工具链文章只加回链，不重写正文（控制范围）

## 留给实现者的细节

- 各篇按既有单篇流程推进：给单篇方案 → 用户确认 → 写文件 → 构建与 htmlproofer 验证 → 提交（不自动推送）
- 代码示例尽量用 Node.js 直接可跑，减少依赖
- `_tabs/js.md` 只链接已发布篇目，未发布篇目以纯文本列规划，避免死链
