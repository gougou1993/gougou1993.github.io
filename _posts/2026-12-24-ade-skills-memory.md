---
title: 技能、规则与记忆的加载机制
date: 2026-12-24 21:17:00 +0800
categories: [技术教程]
tags: [ADE, 技能, 记忆]
---

这是「ADE 智能体开发环境教程系列」卷二第 2 篇。上一讲工具，这一讲知识：ADE 如何把**常驻规则、按需技能、长期记忆**分层加载，让 Agent 每次都带着恰好够用的约定。

## 四层知识

| 层 | 内容 | 加载时机 | 例子 |
| --- | --- | --- | --- |
| 常驻规则 | 少量硬约束 | 每次会话 | `SOUL.md`、`AGENTS.md` |
| 按需技能 | 任务型操作手册 | 命中时加载正文 | [Agent Skills]({{ '/agent-skills/' | relative_url }}) |
| 项目文档 | 设计、决策、接口 | 按需读取 | ADR、设计文档 |
| 长期记忆 | 纠错与项目事实 | 按场景检索 | `.learnings/` |

[规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }})讲分工，本篇讲**ADE 层面的发现、优先级与加载机制**。

## 发现与作用域

以 DSH 的 Skill 发现为例（详见[ Agent Skills 入门]({{ '/posts/agent-skills-tutorial/' | relative_url }})与[作用域与安装]({{ '/posts/skill-scopes/' | relative_url }})）：

| Rank | 来源 |
| --- | --- |
| 100 | `project-dsh`（`<projectRoot>/.dsh/skills`） |
| 200 | `project-agents` |
| 300 | 自定义目录 |
| 400 | `user-dsh` |
| 500 | `user-agents` |
| 600 | bundled |

**项目级覆盖用户级**，便于团队随仓库统一规范。目录发现带缓存但正文不缓存：改正文下一次调用生效，增删目录由监视器处理。

> 具体路径与 rank 以你本机安装版本为准。

## 渐进式披露

```text
目录阶段：只暴露 name + description（轻量）
命中阶段：skill() 加载 SKILL.md 正文
引用阶段：按需解析 references/、scripts/、assets/
```

[SKILL.md 结构详解]({{ '/posts/skill-structure/' | relative_url }})与[组织 Skill 资源]({{ '/posts/skill-resources/' | relative_url }})给出了写作规范；ADE 的职责是**把这套加载流程自动化且可见**。

## 常驻规则与记忆的边界

| 信息 | 放哪 | 理由 |
| --- | --- | --- |
| 所有任务都适用的短约束 | 常驻规则 | 不触发也要遵守 |
| 某类任务的详细流程 | Skill | 命中才加载，省上下文 |
| 一次纠错经验 | 记忆条目 | 按需检索，验证后提升 |
| 架构取舍 | ADR | 可追溯、可审查 |
| 密钥与隐私 | 都不放 | 走密钥服务 |

**同一信息只放一层**，并在规则与记忆之间建立提升/降级路径（见[与规则、记忆、工具的边界]({{ '/posts/skill-boundaries/' | relative_url }})）。

## 冲突与优先级

```text
用户本轮指令 > 常驻规则 > 项目级 Skill > 用户级 Skill > 长期记忆
```

实现上要避免：

- 规则与 Skill 抄同一约定，改一处忘了另一处
- 过期记忆覆盖当前规则
- Skill description 太宽导致频繁误加载

ADE 应提供**可见性**：能看到当前会话加载了哪些规则、技能、记忆条目，便于排查"为什么它没遵守约定"。

## 记忆写入与遗忘

- 被纠正时记为 `correction`，带来源与 Pattern-Key
- 反复验证有效后提升到常驻规则，原条目标注 `promoted`
- 过期条目归档或撤销，避免误导
- 密钥、隐私、临时输出不进记忆

[Agent 记忆系统]({{ '/posts/agent-memory-tutorial/' | relative_url }})详述了四动作（写入、组织、检索、遗忘），ADE 把它们固化成工作流。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [工具与 MCP 治理]({{ '/posts/ade-tools-mcp/' | relative_url }}) |
| 卷二 · 本篇 | 技能、规则与记忆的加载机制 |
| 卷二 · 下一篇 | [沙箱、权限与审批策略]({{ '/posts/ade-sandbox/' | relative_url }}) |
| 相关 | [Agent Skills 开发]({{ '/agent-skills/' | relative_url }}) · [规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }}) |
| 总览 | [ADE 智能体开发环境学习路线总览]({{ '/posts/ade-roadmap/' | relative_url }}) |
| 导航页 | [ADE 系列]({{ '/ade/' | relative_url }}) |

## 踩坑与最佳实践

**什么都塞常驻规则**。短而硬才常驻，任务型沉淀为 Skill。

**Skill 目录不分层**。项目级覆盖用户级，团队规范才统一。

**纠错只记不提升**。反复验证后提升为规则，原条目归档。

**看不到当前加载了什么**。环境需提供规则/技能可见性。

**记忆里放过期或敏感内容**。定期复核、遗忘与脱敏。

## 小结

- 知识分四层：常驻规则、按需技能、项目文档、长期记忆
- 发现按 rank 裁决，项目级优先；正文不缓存、目录由监视器更新
- 渐进式披露：目录只暴露 name/description，命中后加载正文与引用资源
- 同一信息只放一层，规则/Skill/记忆之间有提升与降级路径
- 环境提供加载可见性，便于排查约定未生效

下一篇讲安全的硬边界：沙箱、权限与审批策略。

想深入的话，从这几个地方入手：

- [Agent Skills 开发学习路线]({{ '/agent-skills/' | relative_url }})
- [Agent 记忆系统入门与实战]({{ '/posts/agent-memory-tutorial/' | relative_url }})
