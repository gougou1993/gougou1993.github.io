# Agent Skill 开发教程系列 — 设计文档

日期：2026-12-24
仓库：`gougou1993.github.io`（Jekyll + Chirpy + GitHub Actions）

## 意图与原因

截至本日，博客共有 152 篇文章。Agent Skill 仅有一篇 [Agent Skills 入门与实战](../../_posts/2026-12-23-agent-skills-tutorial.md)（概念、发现优先级、加载机制），以及 [规则、技能与记忆](../../_posts/2026-12-24-vibe-coding-rules.md) 里的一节提及。缺少"怎么动手写、怎么设计触发、怎么测试、怎么分发维护"的实践路径。

目标是把 Skill 从概念落成可维护的工程资产，与 AI 工程系列、Vibe Coding 系列和 DeepSeek Harness 插件系列衔接。

## 目标 / 非目标 / 反目标

**目标**
- 覆盖从写第一个 `SKILL.md` 到团队分发的完整开发路径
- 每篇带可复制的配置、目录结构与示例
- 明确触发设计、评估方式与信息分层边界

**非目标**
- 不重复已有概念篇的注册表与优先级原理（链接引用）
- 不覆盖某一家厂商专有 Skill 格式的全部细节（以通用约定 + DSH 实现为准）
- 不写成 Skill 目录清单

**反目标**
- 只堆模板不解释触发与评估
- 把常驻规则、长期记忆与工具职责混进 Skill

## 约束

- 所有新文章用 `categories: [技术教程]` + `tags` 含 `Agent Skills`
- front matter 遵循既有约定：`title`、`date`（早于当前时间）、`categories`、`tags`
- 中文撰写；示例路径用通用占位符，不出现本机用户名（见 `SOUL.md`）
- 展示 Liquid 或 GitHub Actions 表达式用 `raw` 保护；嵌套代码块用四反引号
- 每篇提交前跑 `JEKYLL_ENV=production bundle exec jekyll build` 与 `htmlproofer`
- 写完先提交，推送单独等用户明确指令

## 方案对比

| 方案 | 内容 | 取舍 |
| --- | --- | --- |
| A. 上手速成 | 写第一个 Skill、description、资源组织 4 篇 | 快，但测试与分发留空 |
| B. 完整三卷 | 基础与设计 → 触发资源与评估 → 工程与分发，9 篇新文 + 1 篇已有 | 与前面系列同规格，把 Skill 落成工程资产 |
| C. 评估与治理聚焦 | 触发测试、冲突、安全、版本管理 5 篇 | 偏深，缺上手路径 |

**选定 B**。理由：已有概念篇与真实使用经验，补上开发与治理闭环即可形成完整路径。

## 系列结构

### 卷一 · 基础与设计（2 篇新 + 已有 1 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 1 | 从零写第一个 Agent Skill | 建目录、写 SKILL.md、触发、验证 |
| 2 | SKILL.md 结构详解 | frontmatter、正文组织、渐进式披露、description 写法 |
| — | 已有 [Agent Skills 入门与实战](../../_posts/2026-12-23-agent-skills-tutorial.md) | 概念、发现优先级、会话目录与加载，补回链 |

### 卷二 · 触发、资源与评估（4 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 3 | 组织 Skill 资源 | references/、scripts/、assets/ 与按需解析 |
| 4 | 触发与路由设计 | whenToUse、避免误触发、同名冲突与调用策略 |
| 5 | 测试与评估 Skill | 触发用例、输出质量验证、回归与迭代 |
| 6 | 与规则、记忆、工具的边界 | 常驻规则 / Skill / 长期记忆 / 工具的取舍 |

### 卷三 · 工程与分发（3 篇）

| # | 标题 | 核心内容 |
| --- | --- | --- |
| 7 | 作用域与安装 | 项目级 / 用户级 / 随包提供、rank 优先级、热更新 |
| 8 | 发布与团队共享 | 随仓库分发、安全审查、敏感信息隔离 |
| 9 | 实战：把本站工作流沉淀成 Skill 体系 | 写作规范、发布流程、调试手册等真实设计复盘 |

## 组织方式

- **分类 / 标签**：统一 `categories: [技术教程]` + `tags` 含 `Agent Skills`，不新建独立分类
- **总览与导航页**：写《Agent Skill 开发学习路线》；在 `_tabs/agent-skills.md` 建 `/agent-skills/` 页面（`order: 12`，接在 `/vibe-coding/` 的 11 之后）
- **互链**：与 AI 工程系列、Vibe Coding 系列、DeepSeek Harness 插件系列互链；已有概念篇只补回链

## 推进顺序

先写**总览 + 卷一第 1、2 篇**（第一个 Skill、SKILL.md 结构），验证系列结构；其余按反馈排期。

## 已做的决定

- 分类统一用 `技术教程` + `Agent Skills` 标签（用户决定）
- 建 `_tabs/agent-skills.md` 导航页，`order: 12`（用户决定）
- 已有 `agent-skills-tutorial` 只加回链，不重写正文（控制范围）
- `_tabs/agent-skills.md` 同时收录已有篇目，保证系列完整

## 留给实现者的细节

- 各篇按既有单篇流程推进：给单篇方案 → 用户确认 → 写文件 → 构建与 htmlproofer 验证 → 提交（不自动推送）
- 机制类事实以 DSH 安装版 `docs/subsystems/skills.zh.md` 与已有概念篇为准，注明"以你本机版本为准"
- 示例不含本机用户名与真实密钥
