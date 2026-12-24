---
title: FDE 岗位学习路线总览
date: 2026-12-24 17:19:00 +0800
categories: [技术教程]
tags: [FDE, 学习路线]
---

这是「FDE 岗位教程系列」的总入口。博客之前已经覆盖了完整的**技术能力**：[软件工程]({{ '/se/' | relative_url }})、[AI 工程]({{ '/posts/llm-tutorial/' | relative_url }})、[Vibe Coding]({{ '/vibe-coding/' | relative_url }})、[Agent Tools]({{ '/agent-tools/' | relative_url }})、[Agent Skills]({{ '/agent-skills/' | relative_url }}) 与 [DeepSeek Harness 插件]({{ '/plugins/' | relative_url }})。

这套系列补上另一半：**把这些能力带到客户真实环境里，交付出对方用得起来的结果**。

## 什么是 FDE

FDE（Forward Deployed Engineer，前置部署工程师）指**驻场到客户侧、把产品与平台落地到真实业务场景的工程师**。它介于研发、解决方案架构与实施之间：

- 不是纯写功能，而是**把通用产品适配成客户能用的方案**
- 不是纯交付文档，而是**自己下场写代码、接数据、调系统、排故障**
- 不是一次性外包，而是**把现场需求带回产品，让下一次交付更轻**

用一句话概括：**带着工程能力走进业务现场，对结果负责，并把经验沉淀回产品。**

## 为什么现在值得单独讲

AI 时代这类岗位变多，原因很具体：

1. 模型与 Agent 能力通用，但**客户的数据、流程、权限、合规各不相同**
2. 产品团队不可能为每个客户做定制，需要有人在前线做"最后一公里"集成
3. [Vibe Coding]({{ '/posts/vibe-coding-intro/' | relative_url }})与 [Agent Tools]({{ '/posts/agent-tools-roadmap/' | relative_url }})让单人交付效率大幅提升，小团队也能进现场
4. 现场反馈直接决定产品演进方向，FDE 是产品与真实业务之间的传感器

## 与已有系列的关系

| 已有系列 | FDE 怎么用 |
| --- | --- |
| [软件工程]({{ '/se/' | relative_url }}) | 现场代码同样要测试、审查、可回滚 |
| [Vibe Coding]({{ '/vibe-coding/' | relative_url }}) | 快速出原型、按约束迭代 |
| [Agent Tools / Skills]({{ '/agent-tools/' | relative_url }}) | 把能力封装成客户可调用的工具与流程 |
| [DSH 插件]({{ '/plugins/' | relative_url }}) | 现场落地形态之一：给客户装插件、配环境 |
| [可观测性]({{ '/posts/se-observability/' | relative_url }}) | 受限环境里排故障的基础 |

本系列**不重复技术语法**，只讲角色判断、交付节奏与现场取舍。

## 学习路线

```text
卷一 · 角色与交付基础：是什么 → 角色边界 → 需求澄清 → 范围与预期
        ↓
卷二 · 现场工程实践：环境数据 → Demo 到交付 → 遗留集成 → 调试故障
        ↓
卷三 · 交付、沉淀与职业：文档交接 → 产品反馈 → 复用方案化 → 职业路径
```

## 篇目导航

侧栏 [FDE 系列]({{ '/fde/' | relative_url }}) 有完整目录。

### 卷一 · 角色与交付基础

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [FDE 是什么：前置部署工程师入门]({{ '/posts/fde-intro/' | relative_url }}) | 已发布 |
| 2 | [FDE 与相邻角色的边界]({{ '/posts/fde-roles/' | relative_url }}) | 已发布 |
| 3 | [第一次客户现场：需求澄清与问题定义]({{ '/posts/fde-discovery/' | relative_url }}) | 已发布 |
| 4 | [范围与预期管理]({{ '/posts/fde-scope/' | relative_url }}) | 已发布 |

### 卷二 · 现场工程实践

5. [环境与数据接入]({{ '/posts/fde-environment/' | relative_url }})
6. [从 Demo 到可交付]({{ '/posts/fde-demo-to-production/' | relative_url }})
7. [遗留系统集成]({{ '/posts/fde-integration/' | relative_url }})
8. [现场调试与故障处置]({{ '/posts/fde-incidents/' | relative_url }})

### 卷三 · 交付、沉淀与职业

9. [交付文档与知识转移]({{ '/posts/fde-handover/' | relative_url }})
10. [把现场需求带回产品]({{ '/posts/fde-feedback/' | relative_url }})
11. [多客户复用与方案化]({{ '/posts/fde-reuse/' | relative_url }})
12. [FDE 职业路径与 AI 时代的变化]({{ '/posts/fde-career/' | relative_url }})

## 怎么读

- **想了解这个岗位**：读卷一，先弄清职责边界与进场方法
- **马上要进客户现场**：重点读卷二，照着清单做环境与集成
- **做过几单想系统化**：读卷三，解决复用、交接与成长问题

## 小结

FDE 的核心不是"什么都会一点"，而是**能在约束很强的真实环境里，把技术变成可被使用的结果，并让下一次交付更省力**。

想马上开始，从[第一篇]({{ '/posts/fde-intro/' | relative_url }})读起。

> 一句提醒：现场没有干净的示例代码，只有历史遗留、权限审批和说不清的真实需求。能把这种环境理顺，才是 FDE 的价值。
