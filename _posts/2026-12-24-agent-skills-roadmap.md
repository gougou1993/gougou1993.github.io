---
title: Agent Skill 开发学习路线总览
date: 2026-12-24 15:44:00 +0800
categories: [技术教程]
tags: [Agent Skills, 学习路线]
---

这是「Agent Skill 开发教程系列」的总入口。博客之前已有 [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})，讲了概念、发现优先级与加载机制；[规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }}) 也把 Skill 放在了信息分层里。

这套系列往前一步：**怎么动手设计、编写、测试、分发并长期维护一个真正好用的 Skill**。

## Skill 解决什么问题

Agent 有通用能力，却不天然知道你的项目约定、写作规范或发布流程。把稳定且任务型的知识写成 Skill，就能：

- 命中任务时按需加载，不常驻占用上下文
- 让不同会话、不同成员得到一致的执行规范
- 随仓库版本管理，经验可复用、可审查、可回滚

```text
常驻规则（少而硬） + 按需 Skill（任务手册） + 长期记忆（经验条目） + 工具（能力）
```

四者分工不同，Skill 负责"**某类任务具体怎么做**"。

## 与已有系列的关系

| 已有系列 | 关联 |
| --- | --- |
| [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }}) | 概念与加载机制，本系列的基础篇 |
| [上下文工程]({{ '/posts/context-engineering-tutorial/' | relative_url }}) | 渐进式披露的底层原理 |
| [Vibe Coding 系列]({{ '/vibe-coding/' | relative_url }}) | 规则/技能/记忆在工作流里的配合 |
| [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) | Skill 的发现优先级与注册机制（DSH 实现） |

本系列**不重复机制原理**，聚焦设计、编写、评估与工程化。

## 学习路线

```text
卷一 · 基础与设计：第一个 Skill → SKILL.md 结构 → 概念篇（已有）
        ↓
卷二 · 触发、资源与评估：资源组织 → 触发路由 → 测试评估 → 与其他机制边界
        ↓
卷三 · 工程与分发：作用域与安装 → 发布与共享 → 本站体系复盘
```

## 篇目导航

侧栏 [Agent Skill 系列]({{ '/agent-skills/' | relative_url }}) 有完整目录。

### 卷一 · 基础与设计

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [从零写第一个 Agent Skill]({{ '/posts/skill-first/' | relative_url }}) | 已发布 |
| 2 | [SKILL.md 结构详解]({{ '/posts/skill-structure/' | relative_url }}) | 已发布 |
| — | [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }}) | 已有概念篇 |

### 卷二 · 触发、资源与评估

3. [组织 Skill 资源]({{ '/posts/skill-resources/' | relative_url }})
4. [触发与路由设计]({{ '/posts/skill-triggering/' | relative_url }})
5. [测试与评估 Skill]({{ '/posts/skill-evaluation/' | relative_url }})
6. [与规则、记忆、工具的边界]({{ '/posts/skill-boundaries/' | relative_url }})

### 卷三 · 工程与分发

7. [作用域与安装]({{ '/posts/skill-scopes/' | relative_url }})
8. [发布与团队共享]({{ '/posts/skill-distribution/' | relative_url }})
9. [实战：把本站工作流沉淀成 Skill 体系]({{ '/posts/skill-journey/' | relative_url }})

## 怎么读

- **第一次写 Skill**：从卷一动手，照着第 1 篇建一个最小版本
- **Skill 总不触发或老误触发**：读卷二第 4、5 篇
- **要在团队里推广**：读卷三

## 小结

写一个 Skill 不难，难的是**让它被准确触发、内容精炼、可维护、不与其他机制打架**。这套系列把这三件事讲透。

想马上动手，从[第一篇]({{ '/posts/skill-first/' | relative_url }})开始。

> 好 Skill 的标准不是内容多，而是：描述让模型在正确时机想起它，正文让它一次做对，资源按需取用。
