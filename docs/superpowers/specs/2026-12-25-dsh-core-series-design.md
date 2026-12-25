# DeepSeek Harness 核心教程系列 — 设计文档

日期：2026-12-25
仓库：`gougou1993.github.io`（Jekyll + Chirpy + GitHub Actions）

## 意图与原因

截至本日，博客共有 275 篇文章。DSH 已有三套视角：[DSH 工作台](../_posts/2026-12-24-dsh-wb-roadmap.md)（使用者操作界面）、[DSH 插件系列](../_posts/2026-12-23-dsh-plugin-overview.md)（插件开发）、[ADE 系列](../_posts/2026-12-24-ade-roadmap.md)（环境工程方法论），以及 [DeepSeek Harness 入门与实战](../_posts/2026-12-23-deepseek-harness-tutorial.md) 单篇概览。

但安装版 `docs/` 中的内核机制文档——`architecture.zh.md`、`agent-lifecycle.zh.md`、`tool-execution-pipeline.zh.md`、`capability-seams.zh.md`、`api-gateway.zh.md` 与 40+ `subsystems/*.zh.md`——尚未系统讲过。本系列补齐 **DSH 核心机制与架构** 视角，与前三套互补。

## 目标 / 非目标 / 反目标

**目标**
- 讲清 DSH 的运行模型：Cordis 一切皆插件、Profile 组合树、轮次生命周期、工具执行流水线
- 讲清权限、审批、PTC、子 Agent 与扩展接缝的设计取舍
- 以安装版官方文档为依据，注明"以本机版本为准"

**非目标**
- 不重复工作台界面操作（链接 `/dsh-workbench/`）
- 不重复插件开发步骤（链接 `/plugins/`）
- 不逐个翻译 40+ 子系统文档

**反目标**
- 凭记忆编造内部 API 或事件名
- 写成源码注释搬运，缺少跨子系统视角

## 约束

- 所有新文章用 `categories: [技术教程]` + `tags` 含 `DeepSeek Harness`
- front matter 遵循既有约定：`title`、`date`（早于当前时间）、`categories`、`tags`
- 中文撰写；示例路径用通用占位符，不出现本机用户名（见 `SOUL.md`）
- 展示 Liquid 或模板表达式用 `raw` 保护；链接闭合 `}}` 写全
- 每篇提交前跑 `JEKYLL_ENV=production bundle exec jekyll build` 与 `htmlproofer`
- 写完先提交，推送单独等用户明确指令
- 新增侧栏按 `SOUL.md` 共识插入认知分组，不追加到末尾

## 方案对比

| 方案 | 内容 | 取舍 |
| --- | --- | --- |
| A. 架构速览 | 架构、生命周期、工具流水线、权限 5 篇 | 快，但会话、扩展接缝与网关留空 |
| B. 完整三卷 | 运行模型 → 工具与执行控制 → 扩展接缝与运维，10 篇新文 + 1 篇已有 | 与已有系列同规格，补齐内核视角 |
| C. 子系统深潜 | 40+ 子系统逐个拆解 | 太细，变成文档翻译 |

**选定 B**。理由：已有工作台与插件两层，补上内核即可形成"用 → 扩 → 懂"的完整 DSH 认知。

## 系列结构

### 卷一 · 运行模型与架构（3 篇新 + 已有 1 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 1 | 已有 [DeepSeek Harness 入门与实战](../_posts/2026-12-23-deepseek-harness-tutorial.md) | 概念概览，补回链 |
| 2 | DSH 核心架构：Cordis、Profile 与组合树 | 一切皆插件、无特权内核、启动叠加与 `cordis.patch.yml` |
| 3 | Agent 轮次与步骤生命周期 | User→Agent→Driver→Hooks→LLM→Tools；`session/event` 回放事实 vs `agent/*` 实时状态 |
| 4 | 会话、上下文与压缩 | 会话日志、system prompt、Skills 加载、compaction 与 token-meter |

### 卷二 · 工具、权限与执行控制（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 5 | 工具执行流水线 | `tools/pre-execute` 瀑布 → 单调守卫 → 审批 → 沙箱 → 后置改写与 `tool/result` |
| 6 | 审批、权限预设与沙箱 | `ctx.approval`、`permission-presets`、文件系统守卫、授权留人 |
| 7 | PTC 与工具集治理 | PTC runtime、按需工具激活、会话级工具可见性 |
| 8 | 子 Agent、计划与目标 | `subagent`、`plan`、`goal`、`workflow` 的协作与终止条件 |

### 卷三 · 扩展接缝与运维（3 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 9 | 能力 Seams 与核心服务 | `ctx.*` 服务映射、可替换接缝、核心服务与组合点 |
| 10 | API Gateway 与 Typert | Host/Client RPC 边界、`@Remote`、wire identity |
| 11 | 版本升级与一次完整轨迹复盘 | upgrade-guide、兼容性、从输入到输出跑一遍完整生命周期 |

## 组织方式

- **分类 / 标签**：统一 `categories: [技术教程]` + `tags` 含 `DeepSeek Harness`，不新建独立分类
- **总览与导航页**：写《DeepSeek Harness 核心教程总览》；建 `_tabs/dsh-core.md`
- **侧栏位置**：按 `SOUL.md` 共识，遵循"用工作台 → 写插件 → 懂内核 → 泛化到 ADE"的路径，插在 `dsh-workbench`（17）之后 → `/dsh-core/` `order: 18`，`ade` 顺延 19，`fde` 20，`ai-pm` 21，`about` 22
- **互链**：与工作台、插件、ADE 系列互链；机制类事实引用安装版官方文档

## 推进顺序

先写**总览 + 卷一第 2、3 篇**，验证系列结构；其余按反馈排期。

## 已做的决定

- 分类统一用 `技术教程` + `DeepSeek Harness` 标签（用户决定）
- 建 `/dsh-core/` 导航页，按共识插在 `dsh-workbench` 之后（用户决定）
- 已有 `deepseek-harness-tutorial` 只加回链，不重写正文（控制范围）
- `_tabs/dsh-core.md` 同时收录已有篇目，保证系列完整

## 留给实现者的细节

- 各篇按既有单篇流程推进：给单篇方案 → 用户确认 → 写文件 → 构建与 htmlproofer 验证 → 提交（不自动推送）
- 机制类事实以安装版 `docs/architecture.zh.md`、`agent-lifecycle.zh.md`、`tool-execution-pipeline.zh.md`、`subsystems/*.zh.md` 为准，注明"以本机版本为准"
- 示例不含本机用户名与真实密钥，链接闭合写全，Liquid 表达式用 `raw` 保护
