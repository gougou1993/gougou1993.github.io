---
title: AI 项目经理岗位学习路线总览
date: 2026-12-24 21:03:00 +0800
categories: [技术教程]
tags: [AI 项目管理, 学习路线]
---

这是「AI 项目经理岗位教程系列」的总入口。博客之前覆盖了完整的技术能力、[FDE 岗位系列]({{ '/fde/' | relative_url }})（驻场落地）与 [Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }})，但**站在"管一个 AI 项目"视角的方法论**还没系统讲过。

## AI 项目经理管什么

AI 项目经理（AI PM）负责**把 AI 能力变成可交付、可验收、可持续迭代的业务结果**：

- 判断什么问题该用 AI、什么不该
- 把模糊业务诉求写成可验证的行为契约
- 建立评测体系，用数据而非演示来决定能不能上线
- 管成本、延迟、风险与合规边界
- 协调算法、工程、FDE、业务方与干系人
- 上线后持续看效果、迭代或止损

和 [FDE]({{ '/posts/fde-intro/' | relative_url }})的关系是**管项目 / 做落地**：FDE 在客户现场把方案跑起来，AI PM 管立项、范围、评测、节奏与结果。

## 为什么需要单独一套方法论

传统软件是**确定性**的：给定输入，输出可预期，测试通过就能上线。AI 项目是**概率性**的：

| 维度 | 传统软件项目 | AI 项目 |
| --- | --- | --- |
| 验收 | 功能对/错 | 准确率、误答率、人工接管率 |
| 需求 | 功能清单 | 输入分布 + 行为契约 + 兜底策略 |
| 回归 | 单元测试 | 基准集 + Evals（见[ Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }})） |
| 失败 | 明确的 bug | 幻觉、漂移、概率性退化 |
| 成本 | 主要是研发与服务器 | token、模型调用、评测与人工复核 |
| 上线 | 灰度看错误率 | 灰度看业务指标与质量指标 |

把普通项目管理模板直接套上来，最容易在"怎么算做完了"上翻车。

## 与已有系列的关系

| 已有系列 | 本系列怎么用 |
| --- | --- |
| [FDE 系列]({{ '/fde/' | relative_url }}) | 交付与现场约束的落地执行方，配套视角 |
| [Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }}) | 第 6 篇评测体系的技术底座 |
| [软件工程]({{ '/se/' | relative_url }}) | 范围、版本、质量门禁、部署回滚的工程底线 |
| [Vibe Coding]({{ '/vibe-coding/' | relative_url }}) | 快速原型与迭代节奏 |
| [Agent Tools / Skills]({{ '/agent-tools/' | relative_url }}) | 能力封装与边界设计 |

本系列**不重复底层技术**，只讲管理判断、口径与协同方法。

## 学习路线

```text
卷一 · 角色与立项：定位 → 角色边界 → 可行性 → 范围定义
        ↓
卷二 · 需求、评测与质量：行为契约 → Evals → 成本三角 → 风险合规
        ↓
卷三 · 交付、运营与职业：协作节奏 → 上线迭代 → 复盘沟通 → 职业路径
```

## 篇目导航

侧栏 [AI 项目管理系列]({{ '/ai-pm/' | relative_url }}) 有完整目录。

### 卷一 · 角色与立项

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [AI 项目经理入门：管确定性软件与管 AI 的区别]({{ '/posts/ai-pm-intro/' | relative_url }}) | 已发布 |
| 2 | [AI PM 与相邻角色的边界]({{ '/posts/ai-pm-roles/' | relative_url }}) | 已发布 |
| 3 | [AI 项目可行性评估]({{ '/posts/ai-pm-feasibility/' | relative_url }}) | 已发布 |
| 4 | [立项与范围定义]({{ '/posts/ai-pm-charter/' | relative_url }}) | 已发布 |

### 卷二 · 需求、评测与质量

5. [写 AI 需求：从功能清单到行为契约]({{ '/posts/ai-pm-requirements/' | relative_url }})
6. [评测体系：Evals 作为项目管理仪表盘]({{ '/posts/ai-pm-evals/' | relative_url }})
7. [成本、延迟与体验的三角权衡]({{ '/posts/ai-pm-tradeoffs/' | relative_url }})
8. [风险、安全与合规门槛]({{ '/posts/ai-pm-risk/' | relative_url }})

### 卷三 · 交付、运营与职业

9. [跨职能协作与节奏]({{ '/posts/ai-pm-collaboration/' | relative_url }})
10. [上线、灰度与持续迭代]({{ '/posts/ai-pm-launch/' | relative_url }})
11. [项目复盘与干系人沟通]({{ '/posts/ai-pm-retrospective/' | relative_url }})
12. [AI PM 职业路径与能力矩阵]({{ '/posts/ai-pm-career/' | relative_url }})

## 怎么读

- **第一次带 AI 项目**：读卷一，先判断可行性、立住范围与验收口径
- **正在做评测与上线**：读卷二，把 Evals 与成本风险纳入管理
- **已交付多个项目**：读卷三，解决协作节奏、复盘与职业成长

## 小结

AI 项目经理的核心不是"会写提示词"，而是**在概率性、高不确定性的条件下，仍能把目标说清、把结果量准、把风险控住、把团队带齐**。

想马上开始，从[第一篇]({{ '/posts/ai-pm-intro/' | relative_url }})读起。

> 一句提醒：AI 项目最难的不是做出一个惊艳的 Demo，而是回答"凭什么说它上线后稳定可用、值这个成本"。
