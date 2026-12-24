---
title: 实战：把本站工作流沉淀成 Skill 体系
date: 2026-12-24 15:44:00 +0800
categories: [技术教程]
tags: [Agent Skills, 实战复盘]
---

这是「Agent Skill 开发教程系列」卷三收官篇，也是整个系列的收官。用本站真实的工作流复盘：哪些约定该常驻、哪些该做成 Skill、哪些该进记忆、怎么验证与迭代。

## 本站的信息分层

```text
SOUL.md                       常驻行为底线（不用本机用户名、先提交不推送）
.dsh/skills/                  任务型手册（写作规范、发布流程、调试手册）
.learnings/LEARNINGS.md       纠错与经验条目（带来源、验证状态）
docs/superpowers/specs/       系列设计文档（任务级上下文）
_config.yml / _posts/         项目配置与内容本身
```

这不是设计出来的完美架构，而是 152 篇文章迭代过程中**按真实痛点逐层长出来的**——正好印证[与规则、记忆、工具的边界]({{ '/posts/skill-boundaries/' | relative_url }})里的判断标准。

## 一个真实 Skill 的设计：blog-post-style

本系列第 1 篇写的 `blog-post-style` 对应本站最频繁的任务：写教程。它的设计取舍：

| 部分 | 内容 | 为什么 |
| --- | --- | --- |
| description | "在本博客撰写技术教程或插件介绍时使用……不用于 README / _config.yml" | 三段式路由，避免误触发 |
| 适用时机 | 新建或修改 `_posts/` 下文章 | 明确边界 |
| 正文结构 | 引言 → 概念 → 实战 → 踩坑 → 小结 | 可执行，不靠形容词 |
| 硬性约定 | 占位符、`raw` 保护、四反引号、系列导航 | 都来自真实踩坑 |
| 验证 | `jekyll build` + `htmlproofer` | 机器可判定 |

其中每一条硬约定几乎都对应一次真实事故：

- **未来日期** → Jekyll 静默跳过文章
- **未用 `raw` 保护的双花括号表达式** → Liquid 吃掉模板示例
- **嵌套三反引号** → 代码块提前闭合
- **本机用户名** → 泄露个人信息，后提升为 `SOUL.md` 常驻规则
- **死链** → htmlproofer 在部署前拦住

**好 Skill 不是凭空设计出来的，是把反复踩的坑固化成可执行约定。**

## 一条经验的生命周期

"生成内容不出现本机用户名"走过的完整路径：

```text
1. 用户纠正 → 记为 .learnings/ 里的 correction，带 Pattern-Key 与 Maintenance
2. 多次验证有效 → 提升到 SOUL.md 成为常驻规则
3. 原条目标注 Status: promoted 并链接到目标
4. 每次提交前 grep 检查（自动化兜底）
```

[与规则、记忆、工具的边界]({{ '/posts/skill-boundaries/' | relative_url }})里的"层间提升"，在这里是真实发生的。

## 常驻规则 vs Skill 的取舍

为什么"不用本机用户名"进 `SOUL.md` 而不进 Skill？

- 它**所有任务都适用**（写文章、写文档、写示例、回消息）
- 只有一句话，常驻成本极低
- 做成 Skill 会有"没触发就违规"的风险

为什么"文章结构"做成 Skill 而不进 `SOUL.md`？

- 只在写教程类任务时需要
- 内容较长（front matter、章节、代码块、验证）
- 常驻会挤占每次会话的上下文

**判断标准很简单：频率与体积。高频且短 → 常驻；任务型且长 → Skill。**

## 验证体系怎么配合

Skill 负责"按规范产出"，[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})负责"机器兜底"：

```text
Skill 输出文章
   ↓
jekyll build           → 语法、日期、 Liquid 错误
htmlproofer            → 死链、缺失资源
grep 检查              → 占位符与用户名约定
人工抽查 + 提交确认    → 内容质量与推送边界
```

Skill 的正文里写清这些验证命令（见[ SKILL.md 结构详解]({{ '/posts/skill-structure/' | relative_url }})），让 Agent 能自己发现红灯并修正，形成[迭代循环]({{ '/posts/vibe-coding-iteration/' | relative_url }})。

## 如果从头设计会怎么调整

| 现状 | 可改进 |
| --- | --- |
| 规则散在每份系列设计文档里 | 抽一份共享的 `references/site-conventions.md` 供各 Skill 引用 |
| 触发用例靠人工试 | 固化成 `evals.yaml` 随 Skill 提交 |
| 经验条目靠人工检索 | 加标签与索引，按场景自动命中 |
| 检查靠手工 grep | 接进本地 pre-commit 或 Actions |

**先跑起来，再按真实摩擦逐步工程化**——这也是本系列一贯的建议。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [发布与团队共享]({{ '/posts/skill-distribution/' | relative_url }}) |
| 卷三 · 本篇 | 实战：把本站工作流沉淀成 Skill 体系 |
| 总览 | [Agent Skill 开发学习路线总览]({{ '/posts/agent-skills-roadmap/' | relative_url }}) |
| 导航页 | [Agent Skill 系列]({{ '/agent-skills/' | relative_url }}) |

> 本篇是「Agent Skill 开发教程系列」最后一期。三卷 9 篇 + 1 篇概念基础，完整闭环。

## 小结

本站的 Skill 体系可以浓缩成四句话：

1. **按频率与体积分层**：高频且短进常驻规则，任务型且长做 Skill，历史经验进记忆
2. **从真实踩坑里长出来**：每条硬约定都对应一次事故，不是凭空设计
3. **正文写清验证方式**：交给构建与链接检查兜底，Agent 能自修
4. **持续提升与清理**：验证过的经验上升为规则，过期的及时归档

配合已完成的 AI 工程、Vibe Coding、软件工程与语言系列，博客已形成从底层原理、工程方法到 Agent 能力工程的完整知识体系。

想深入的话，从这几个地方入手：

- [Agent Skill 开发学习路线总览]({{ '/posts/agent-skills-roadmap/' | relative_url }})
- [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})
- [规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }})
