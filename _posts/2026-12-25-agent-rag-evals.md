---
title: 检索评测：Recall、MRR 与端到端质量
date: 2026-12-25 12:34:00 +0800
categories: [技术教程]
tags: [Agent RAG, 评估]
---

这是「Agent RAG 教程系列」卷三第 1 篇。Agent RAG 出问题，先分清是**没查到**、**查到了没用上**，还是**用上了却答错**。把检索层与生成层分开评测，才能对症下药。

## 两层分离评测

```text
问题 + 标准答案/标准证据 → 检索层评测 → 生成层评测 → 端到端评测
```

| 层 | 测什么 | 指标 |
| --- | --- | --- |
| 检索层 | 该找的块找到了吗 | Recall@K、MRR、NDCG |
| 生成层 | 给定正确证据，答对了吗 | 忠实度、准确率、引用正确率 |
| 端到端 | 整条链路解决用户问题了吗 | 任务成功率、拒答准确率、成本/轮数 |

**检索没召回，调提示词没用；证据对了还答错，调检索没用。**

## 核心指标

| 指标 | 含义 | 怎么算 |
| --- | --- | --- |
| Recall@K | Top-K 中命中所有相关块的比例 | 相关块命中数 / 相关块总数 |
| Precision@K | Top-K 中相关块的比例 | 相关块命中数 / K |
| MRR | 第一个相关结果排名的倒数均值 | 1 / 第一个相关块排名 |
| 忠实度 | 答案是否只依据证据 | 逐句核对来源，或裁判模型 |

经验起点：**Recall@10 ≥ 0.85**，先保召回再提精度；生成层要求高风险误答 = 0（见[行为契约]({{ '/posts/ai-pm-requirements/' | relative_url }})）。

## 基准集怎么建

```yaml
cases:
  - id: rag-001
    question: "Python asyncio 如何取消任务？"
    expected_chunks: ["python-asyncio::cancellation"]
    expected_points: ["CancelledError", "wait_for 超时会取消", "finally 清理"]
    must_cite: ["/posts/python-asyncio/"]
    category: single-hop

  - id: rag-042
    question: "对比 Python asyncio 与 JS AbortController 的取消机制"
    expected_chunks: ["python-asyncio::cancellation", "javascript-event-loop::cancellation"]
    category: multi-hop
```

覆盖：

| 类型 | 例子 |
| --- | --- |
| 单跳事实 | 具体配置、命令、API |
| 多跳对比 | 跨文章组合 |
| 精确词 | 错误码、版本号、ID |
| 无依据 | 知识库里确实没有的问题（测拒答） |
| 冲突/过期 | 新旧约定并存的场景 |

**从真实问题抽样，冻结版本**，与[评测体系]({{ '/posts/ai-pm-evals/' | relative_url }})一致。

## Agent RAG 特有指标

固定管线只看单次检索；Agent RAG 还要看：

| 指标 | 为什么 |
| --- | --- |
| 平均检索轮数 | 是否过度检索 |
| 工具选择准确率 | 该查时查、不该查时不查 |
| 改写有效率 | 换词后是否真的带来新 chunk |
| 无进展中止率 | 循环控制是否生效 |
| 单问全成本 | token + 检索 + 重排总和 |

这些指标与[测试与评估工具]({{ '/posts/tool-evaluation/' | relative_url }})和[ Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }})一脉相承。

## 回归门禁

```text
改切分 → 跑检索层指标
改检索/重排 → 跑检索层 + 端到端
改提示词/工具描述 → 跑端到端 + 轮数/成本
换模型 → 全量 + 成本基线
```

接进 CI，和[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})一样：**不跑不合并**。线上失败案例脱敏后补入下一版基准集。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [记忆、上下文与 Agent RAG]({{ '/posts/agent-rag-memory/' | relative_url }}) |
| 卷三 · 本篇 | 检索评测：Recall、MRR 与端到端质量 |
| 卷三 · 下一篇 | [幻觉、引用与可验证性]({{ '/posts/agent-rag-citations/' | relative_url }}) |
| 相关 | [Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }}) · [评测体系]({{ '/posts/ai-pm-evals/' | relative_url }}) |
| 总览 | [Agent RAG 学习路线总览]({{ '/posts/agent-rag-roadmap/' | relative_url }}) |
| 导航页 | [Agent RAG 系列]({{ '/agent-rag/' | relative_url }}) |

## 踩坑与最佳实践

**只看最终答案准确率**。分开检索层与生成层，才能定位。

**基准集只放能答对的题**。必须包含无依据与多跳题。

**召回与送入混为一谈**。Recall@K 看召回，忠实度看生成。

**不测轮数与成本**。Agent RAG 可能"答对了但贵得离谱"。

**改完不跑回归**。冻结基准集接进门禁。

## 小结

- 检索层、生成层、端到端三层分离评测，先定位问题再优化
- 核心指标：Recall@K、MRR、忠实度，起点先保召回
- 基准集覆盖单跳、多跳、精确词、无依据与冲突
- Agent RAG 额外测轮数、工具选择、改写有效率与单问全成本
- 按变更范围跑回归并接进 CI，线上失败回流成新用例

下一篇讲幻觉与引用：怎么让答案可验证。

想深入的话，从这几个地方入手：

- [Agent 评估（Evals）入门与实战]({{ '/posts/agent-evals-tutorial/' | relative_url }})
- [AI 项目管理：评测体系]({{ '/posts/ai-pm-evals/' | relative_url }})
