---
title: Agent RAG 学习路线总览
date: 2026-12-25 12:34:00 +0800
categories: [技术教程]
tags: [Agent RAG, 学习路线]
---

这是「Agent RAG 教程系列」的总入口。博客之前有 [RAG 入门与实战]({{ '/posts/rag-tutorial/' | relative_url }})（传统管线）和完整的 [Agent Tools]({{ '/agent-tools/' | relative_url }})、[Agent Skills]({{ '/agent-skills/' | relative_url }})、[Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }})、[ADE]({{ '/ade/' | relative_url }}) 系列。

这套系列补上交叉点：**让 Agent 自主使用检索，把 RAG 从一条固定管线变成可控的能力循环**。

## 传统 RAG 与 Agent RAG

| | 传统 RAG | Agent RAG |
| --- | --- | --- |
| 流程 | 查询 → 检索 → 生成（固定） | Agent 决定何时检索、检索什么、是否继续 |
| 查询 | 用户原句直接检索 | 可改写、分解、多跳、回溯 |
| 检索次数 | 通常一次 | 按需多次，直到信息足够或达上限 |
| 失败处理 | 返回"未找到"或硬答 | 换关键词、换数据源、或明确拒答 |
| 复杂度 | 低、可预测 | 高、可控性依赖工具与循环设计 |

一句话：**传统 RAG 是管道，Agent RAG 是带检索工具的 Agent**。

## 什么时候需要 Agent RAG

| 适合 | 更适合传统 RAG |
| --- | --- |
| 多跳问题（需串联多处资料） | 单轮事实查询 |
| 需要先判断"要不要查" | 每次都必须查同一类资料 |
| 来源异构（文档 + 数据库 + API） | 单一语料库 |
| 答案需要交叉验证 | 对延迟与成本极敏感 |

别为了"先进"上 Agent RAG：多一轮模型决策就多一份延迟、成本与失控风险（见[运行循环与多 Agent 编排]({{ '/posts/ade-orchestration/' | relative_url }})）。

## 与已有系列的关系

| 已有系列 | 本系列怎么用 |
| --- | --- |
| [RAG 入门与实战]({{ '/posts/rag-tutorial/' | relative_url }}) | 传统管线概念，本系列基础篇 |
| [Agent Tools 开发]({{ '/agent-tools/' | relative_url }}) | 检索工具与输出契约的设计方法 |
| [Agent Skills]({{ '/agent-skills/' | relative_url }}) | 检索策略可按场景封装成 Skill |
| [Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }}) | 检索层与生成层分离评测 |
| [上下文工程]({{ '/posts/context-engineering-tutorial/' | relative_url }}) | 上下文预算、去重与组装 |

## 学习路线

```text
卷一 · 基础与检索管线：概念篇（已有）→ 切分索引 → 混合检索 → 查询与上下文
        ↓
卷二 · Agent 化检索：自主检索 → 检索工具 → 多步回溯 → 记忆分工
        ↓
卷三 · 评测与落地：检索评测 → 引用可验证 → 成本缓存 → 本站实战
```

## 篇目导航

侧栏 [Agent RAG 系列]({{ '/agent-rag/' | relative_url }}) 有完整目录。

### 卷一 · 基础与检索管线

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [RAG 入门与实战]({{ '/posts/rag-tutorial/' | relative_url }}) | 已有概念篇 |
| 2 | [文档切分与索引构建]({{ '/posts/agent-rag-chunking/' | relative_url }}) | 已发布 |
| 3 | [向量检索与混合检索]({{ '/posts/agent-rag-retrieval/' | relative_url }}) | 已发布 |
| 4 | [查询构造与上下文组装]({{ '/posts/agent-rag-context/' | relative_url }}) | 已发布 |

### 卷二 · Agent 化检索

5. [Agent RAG 入门：从固定管线到自主检索]({{ '/posts/agent-rag-intro/' | relative_url }})
6. [检索工具与 Schema 设计]({{ '/posts/agent-rag-tools/' | relative_url }})
7. [多步检索、分解与回溯]({{ '/posts/agent-rag-multihop/' | relative_url }})
8. [记忆、上下文与 Agent RAG]({{ '/posts/agent-rag-memory/' | relative_url }})

### 卷三 · 评测、优化与工程落地

9. [检索评测：Recall、MRR 与端到端质量]({{ '/posts/agent-rag-evals/' | relative_url }})
10. [幻觉、引用与可验证性]({{ '/posts/agent-rag-citations/' | relative_url }})
11. [成本、延迟与缓存策略]({{ '/posts/agent-rag-cost/' | relative_url }})
12. [实战：给本站 200+ 篇文章做一个 Agent RAG]({{ '/posts/agent-rag-journey/' | relative_url }})

## 怎么读

- **先补检索基础**：读卷一，理解切分、检索与上下文组装
- **再做 Agent 化**：读卷二，把检索封装成工具并控制循环
- **要上线**：读卷三，建评测、引用与成本门禁

## 小结

Agent RAG 的核心不是"多查几次"，而是**让 Agent 在明确边界与评测约束下，自主决定检索策略并对结果负责**。

想马上开始，从[切分与索引]({{ '/posts/agent-rag-chunking/' | relative_url }})读起，或直接回看[传统 RAG 概念篇]({{ '/posts/rag-tutorial/' | relative_url }})。

> 一句提醒：每多一次自主检索，就多一次成本、延迟与跑偏的可能。先问"固定管线够不够"，再决定要不要交给 Agent。
