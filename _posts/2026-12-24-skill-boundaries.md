---
title: 与规则、记忆、工具的边界
date: 2026-12-24 15:44:00 +0800
categories: [技术教程]
tags: [Agent Skills, 架构]
---

这是「Agent Skill 开发教程系列」卷二收官篇。同一个需求，写成常驻规则、Skill、记忆条目还是工具，效果与成本差很多。划清边界，是避免"什么都塞进 Skill"的关键。

## 四种机制对比

| 机制 | 回答什么 | 寿命 | 加载方式 | 例子 |
| --- | --- | --- | --- | --- |
| 常驻规则 | 永远要/不要 | 长期稳定 | 每次会话 | 不用本机用户名、不自动推送 |
| Skill | 某类任务怎么做 | 稳定、任务型 | 命中时按需 | 写教程规范、发布流程 |
| 记忆 | 发生过什么、踩过什么坑 | 累积、会过期 | 按场景检索 | 一次纠错记录、项目事实 |
| 工具 | 能执行什么操作 | 能力接口 | 定义常驻、调用按需 | `redis_get`、`sticky_note_add` |

[规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }})与[ Agent 记忆系统]({{ '/posts/agent-memory-tutorial/' | relative_url }})从工作流角度讲过分层，这里给具体判断标准。

## 判断流程

```text
1. 是"执行外部操作的能力"吗？      → 工具
2. 是"少量、永远生效的底线"吗？    → 常驻规则
3. 是"某类任务的详细操作手册"吗？  → Skill
4. 是"历史经验或项目事实"吗？      → 记忆
```

逐条套用：

| 需求 | 归类 | 理由 |
| --- | --- | --- |
| "查询 Redis 某个键的值" | 工具 | 外部能力调用 |
| "生成内容不出现本机用户名" | 常驻规则 | 少量、所有任务都适用 |
| "写一篇符合本站风格的教程" | Skill | 任务型、步骤多、非全程需要 |
| "上次 Liquid 表达式被解析掉了" | 记忆 | 历史纠错，按需检索 |
| "发布插件到索引的完整步骤" | Skill | 低频但流程固定 |
| "本站 URL 是 gougou1993.github.io" | 项目事实/配置 | 放 `_config.yml`，不进任何文本层 |

## 典型错配

| 错配 | 后果 | 正确做法 |
| --- | --- | --- |
| 把十条底线写成 Skill | 不触发时就违规 | 常驻规则 |
| 把长篇发布手册塞进常驻规则 | 上下文臃肿、被忽略 | 做成 Skill |
| 把一次性纠错写进 SKILL.md | Skill 越来越长且失焦 | 记入记忆，验证后提升 |
| 用 Skill 描述工具参数 | 文档与实现不同步 | 工具 schema 自带描述 |
| 把项目配置抄进 Skill | 配置改了 Skill 过期 | 指向配置文件 |

## 提升与降级

信息不是一层不变，可以随验证程度流动：

```text
记忆中的纠错 ──反复验证──> 常驻规则
Skill 中的稳定约定 ──高频且简短──> 常驻规则
常驻规则 ──变长且只在特定任务用──> 下沉为 Skill
Skill 中的历史案例 ──低频──> references/ 或记忆
```

本站就发生过一次真实提升：一条"不要用本机用户名"的 `correction` 记忆，被验证后提升到 `SOUL.md`，原条目标注 `Status: promoted` 并链接过去（见[实战复盘]({{ '/posts/vibe-coding-journey/' | relative_url }})）。

## 同一信息只放一层

重复最伤一致性：规则里说"简洁"，Skill 里说"详细展开"，记忆里还有过时版本，Agent 行为就会飘。

原则：

- **权威来源唯一**：某条约定只在一处定义
- 其他层需要时**引用路径**，不复制内容
- 规则与 Skill 冲突时，明确常驻规则优先（或按实现定义的优先级）

## 与 MCP / 插件的关系

Skill 是"指令"，MCP 与 DSH 插件是"能力"（见[ MCP 入门与实战]({{ '/posts/mcp-tutorial/' | relative_url }})与[ DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }})）：

- 需要新增操作 → 做工具/MCP Server/插件
- 需要教 Agent 怎么把现有能力用对 → 做 Skill
- 两者配合：Skill 正文里说明何时调用哪个工具、遵循什么约束

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [测试与评估 Skill]({{ '/posts/skill-evaluation/' | relative_url }}) |
| 卷二 · 本篇 | 与规则、记忆、工具的边界 |
| 卷三 · 下一篇 | [作用域与安装]({{ '/posts/skill-scopes/' | relative_url }}) |
| 相关 | [规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }}) · [Agent 记忆系统]({{ '/posts/agent-memory-tutorial/' | relative_url }}) |
| 总览 | [Agent Skill 开发学习路线总览]({{ '/posts/agent-skills-roadmap/' | relative_url }}) |
| 导航页 | [Agent Skill 系列]({{ '/agent-skills/' | relative_url }}) |

> 卷二「触发、资源与评估」四篇到此完成。卷三进入工程与分发。

## 踩坑与最佳实践

**什么都做成 Skill**。少量底线该常驻，历史经验该进记忆。

**常驻规则越堆越长**。高频且只在特定任务用的，下沉为 Skill。

**规则、Skill、记忆重复抄同一约定**。权威来源唯一，其余引用。

**用 Skill 代替工具 schema**。参数契约由工具自身维护。

**纠错不提升也不清理**。反复验证的提升为规则，过期的归档。

## 小结

四层分工：**规则管底线、Skill 管任务手册、记忆管经验、工具管能力**。

- 判断顺序：外部能力 → 工具；永远生效的少量底线 → 规则；任务型手册 → Skill；历史经验 → 记忆
- 信息随验证程度在层间提升或降级
- 同一约定只放一层，其余引用路径，避免冲突与过期
- Skill 教"怎么用对"，MCP/插件提供"能做什么"

卷三讲怎么让 Skill 在多人、多环境里稳定分发。

想深入的话，从这几个地方入手：

- [规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }})
- [Agent 记忆系统入门与实战]({{ '/posts/agent-memory-tutorial/' | relative_url }})
- [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})
