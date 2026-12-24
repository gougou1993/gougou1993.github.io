---
title: 实战：以 DSH 为例拆解一套 ADE
date: 2026-12-24 21:17:00 +0800
categories: [技术教程]
tags: [ADE, DSH, 实战复盘]
---

这是「ADE 智能体开发环境教程系列」卷三收官篇，也是整个系列的收官。前面十一篇讲了 ADE 的通用组成，这一篇用本站真实使用的 DeepSeek Harness（DSH）逐项对照，并给出自建路线。

## 组件对照表

| ADE 组成 | DSH 中的对应 | 已有文章 |
| --- | --- | --- |
| 工作区与会话 | 会话目录、交接摘要、项目根发现 | [DeepSeek Harness]({{ '/posts/deepseek-harness-tutorial/' | relative_url }}) |
| 模型与 Provider | LLM 适配器、自定义适配器 | [DSH 自定义 LLM 适配器]({{ '/posts/llm-adapter/' | relative_url }}) |
| 配置与持久化 | Schemastery 配置、插件数据持久化 | [配置与持久化]({{ '/posts/dsh-plugin-config/' | relative_url }}) |
| 工具与 MCP | `defineTool`、策略与渲染、MCP 连接 | [插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }}) |
| 技能与规则 | Skill 发现与 rank、SOUL.md | [Agent Skills 入门]({{ '/posts/agent-skills-tutorial/' | relative_url }}) |
| 记忆 | dsh-memory-evolve、`.learnings/` | [Agent 记忆系统]({{ '/posts/agent-memory-tutorial/' | relative_url }}) |
| 沙箱与审批 | 沙箱策略、Approval、授权留人 | [插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }}) |
| 运行与编排 | Cordis 服务/事件、子 Agent、PTC | [Cordis 框架]({{ '/posts/cordis-fundamentals/' | relative_url }})、[多 Agent]({{ '/posts/multi-agent-tutorial/' | relative_url }}) |
| 调试与可观测 | 日志、Inspector、轨迹 | [调试与可观测性]({{ '/posts/dsh-debugging/' | relative_url }}) |
| 分发与团队 | Profile、Bundle、插件索引、engines.dsh | [打包与安装]({{ '/posts/dsh-bundle-package/' | relative_url }})、[引擎兼容]({{ '/posts/engine-dsh-compatibility/' | relative_url }}) |

这套对照说明：**ADE 不是凭空造出来的概念，而是对一套成熟 Agent 环境的组成拆解**。

## 本站的真实装配

```text
SOUL.md                     常驻行为底线（不用本机用户名、先提交不推送）
.learnings/LEARNINGS.md     纠错与经验条目（带 promoted 提升）
docs/superpowers/specs/     系列设计文档（任务级上下文）
.dsh/skills/                项目级 Skill（本系列写作规范等）
.github/workflows/          构建与链接检查门禁
_posts/ + _tabs/            内容资产与侧栏共识
```

一次典型的系列交付流程：

```text
侦察现有文章 → 出 A/B/C 方案 → 写设计文档
   → 分批写文章 → jekyll build + htmlproofer
   → 提交（不推送）→ 用户确认后推送 → 线上抽查
   → 约定沉淀进 SOUL.md / .learnings/
```

对应本系列各篇：会话与上下文（卷一 2）、规则与记忆（卷二 6）、沙箱与审批（卷二 7）、Evals 与门禁（卷三 10）、共识沉淀（卷三 11）。

## 三个值得借鉴的设计

### 1. 约束分层而非堆满提示词

"不用本机用户名"从一次纠错提升到 `SOUL.md` 常驻，再配提交前 grep 检查。**纠错 → 记忆 → 常驻规则 → 自动化核查**，是[技能、规则与记忆]({{ '/posts/ade-skills-memory/' | relative_url }})的现实落地。

### 2. 权限与能力可插拔

数据库工具只读、便签软删除可恢复、授权动作留给用户手点——[工具安全边界]({{ '/posts/tool-safety/' | relative_url }})不是写在提示词里，而是做进工具定义与宿主策略（见[ Host 服务 + Client UI 组合]({{ '/posts/host-ui-tools/' | relative_url }})）。

### 3. 质量门禁自动化

`jekyll build` + `htmlproofer` 在部署前拦死链与 Liquid 错误，把"检查一下"变成不可绕过的[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})。这也是[ Evals 与回归]({{ '/posts/ade-evals/' | relative_url }})里"门禁接入 CI"的轻量版本。

## 自建 ADE 的路线

不一定要从零写运行时，按投入从低到高：

```text
L1 用现成 ADE + 项目约定：SOUL.md / AGENTS.md / 文档 / 检查脚本
L2 加项目级 Skill 与评估用例：固化重复流程与回归
L3 接入自定义工具 / MCP：把内部系统能力暴露给 Agent
L4 定制 Provider 与编排：模型路由、子 Agent、成本策略
L5 自建 Harness 运行时：仅在强合规或特殊架构下才值得
```

**大多数团队停在 L2–L3 就有很高收益**，别一上来就 L5。

## 如果重新设计会补什么

| 现状 | 可改进 |
| --- | --- |
| 检查靠每次手工 grep | 接进 pre-commit 或 CI（见[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})） |
| 回归用例散在各系列 | 汇成统一的环境级基准集并版本化 |
| 规则散在多份设计文档 | 抽共享 `references/site-conventions.md` |
| 会话摘要靠人工写 | 固化为环境级的交接模板 |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [环境分发与团队协作]({{ '/posts/ade-distribution/' | relative_url }}) |
| 卷三 · 本篇 | 实战：以 DSH 为例拆解一套 ADE |
| 总览 | [ADE 智能体开发环境学习路线总览]({{ '/posts/ade-roadmap/' | relative_url }}) |
| 导航页 | [ADE 系列]({{ '/ade/' | relative_url }}) |

> 本篇是「ADE 智能体开发环境教程系列」最后一期。三卷 12 篇从环境基础、能力装配到调试评测与分发，完整闭环。

## 小结

- DSH 是一套真实 ADE，本系列每一章都能在其中找到对应组件
- 本站的装配亮点是**约束分层、权限可插拔、门禁自动化**
- 自建 ADE 按 L1→L5 渐进投入，多数团队停在 L2–L3 即可
- 好环境的标志不是功能多，而是**约定清晰、边界硬、反馈快、可验证、可分发**

至此，ADE 系列与 [Agent Tools]({{ '/agent-tools/' | relative_url }})、[Agent Skills]({{ '/agent-skills/' | relative_url }})、[Vibe Coding]({{ '/vibe-coding/' | relative_url }})、[FDE]({{ '/fde/' | relative_url }})、[AI 项目管理]({{ '/ai-pm/' | relative_url }}) 一起，构成从底层组件到环境工程与真实交付的完整知识体系。

想深入的话，从这几个地方入手：

- [ADE 学习路线总览]({{ '/posts/ade-roadmap/' | relative_url }})
- [DeepSeek Harness 入门与实战]({{ '/posts/deepseek-harness-tutorial/' | relative_url }})
- [插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})
