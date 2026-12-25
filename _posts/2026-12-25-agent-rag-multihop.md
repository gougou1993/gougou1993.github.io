---
title: 多步检索、分解与回溯
date: 2026-12-25 12:34:00 +0800
categories: [技术教程]
tags: [Agent RAG, 多步检索]
---

这是「Agent RAG 教程系列」卷二第 3 篇。Agent RAG 真正比固定管线强的地方，是能**把复杂问题拆开、按顺序查、查不到就换路**。

## 查询分解

```text
问题：「Python 异步教程里讲的取消机制，和 JavaScript 的 AbortController 有什么异同？」

拆成：
  1. 查 Python asyncio 的取消与 CancelledError
  2. 查 JavaScript 的 AbortController 与取消
  3. 对比两者并给出各自来源
```

每步都能用[检索工具]({{ '/posts/agent-rag-tools/' | relative_url }})独立完成，最后汇总时带双方引用。

## 多跳检索

```text
第 1 跳：找到「FDE 岗位教程」里提到"知识转移"的块
第 2 跳：用该块里的线索（runbook、交接清单）去查具体章节
第 3 跳：核对交付文档清单是否完整
```

后一跳的查询依赖前一跳的结果——这是固定单次检索做不到的。

## 回溯与改写

命中不佳时，按策略换路而不是硬答：

| 失败模式 | 回溯动作 |
| --- | --- |
| `NO_HITS` | 去掉过窄过滤、缩短关键词、换同义词 |
| 命中但分数低 | 换检索词，或从命中块里提取术语再查 |
| 证据冲突 | 按时间/来源排序，或专门查 newer 版本 |
| 结果重复 | 换维度（按系列、按小节、按代码符号） |
| 两轮无新信息 | 停止，说明已尝试什么、建议用户补充 |

**每轮换词要有明确依据**，别随机试词刷轮数。

## 自评与停止

每一轮结束用可核查判据自评（见[信息是否足够的判据]({{ '/posts/agent-rag-intro/' | relative_url }})）：

```markdown
- [ ] 子问题是否都有证据
- [ ] 是否出现新的 chunk_id（无新增 = 无进展）
- [ ] 冲突是否已解决
- [ ] 是否达到轮数/预算上限
```

[迭代循环]({{ '/posts/vibe-coding-iteration/' | relative_url }})里"每轮必须有新信息"在这里变成**每轮必须有新 chunk 或新判断**，否则就该停。

## 防循环失控

```text
max_search_rounds = 3 或 5
max_tool_calls = 10
no_progress_limit = 2（连续两轮无新 chunk 即停）
token / cost budget
```

达上限时**优雅汇报**：已找到什么、还缺什么、建议怎么继续。别硬编一个看起来完整的答案。

## 与多 Agent 的关系

复杂调研可把不同子问题交给[子 Agent]({{ '/posts/multi-agent-tutorial/' | relative_url }})并行检索，每个子 Agent 有独立上下文与相同上限，主 Agent 只收结构化摘要与引用列表。原则是"能单就不拆"，别为了两个查询起三个 Agent。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [检索工具与 Schema]({{ '/posts/agent-rag-tools/' | relative_url }}) |
| 卷二 · 本篇 | 多步检索、分解与回溯 |
| 卷二 · 下一篇 | [记忆、上下文与 Agent RAG]({{ '/posts/agent-rag-memory/' | relative_url }}) |
| 相关 | [迭代循环]({{ '/posts/vibe-coding-iteration/' | relative_url }}) · [ADE 运行循环]({{ '/posts/ade-orchestration/' | relative_url }}) |
| 总览 | [Agent RAG 学习路线总览]({{ '/posts/agent-rag-roadmap/' | relative_url }}) |
| 导航页 | [Agent RAG 系列]({{ '/agent-rag/' | relative_url }}) |

## 踩坑与最佳实践

**一上来就多跳**。先判断单检索够不够。

**无脑重试同一查询**。换词、去过滤或换维度，要有依据。

**不设无进展检测**。连续两轮无新 chunk 就停。

**达上限硬编答案**。诚实说明缺口与已尝试动作。

**简单问题拆多 Agent**。通信成本常大于收益。

## 小结

- 复杂问题先分解，按顺序检索并汇总各自引用
- 多跳检索的下一轮依赖上一轮线索
- 命中不佳时按明确策略回溯（去过滤、换词、换维度、查冲突）
- 自评判据 + 轮数/预算/无进展上限，保证循环可控
- 达上限优雅汇报缺口，不硬编

下一篇讲记忆与外部检索怎么分工。

想深入的话，从这几个地方入手：

- [Agent RAG 入门]({{ '/posts/agent-rag-intro/' | relative_url }})
- [迭代循环：生成、运行、反馈、修正]({{ '/posts/vibe-coding-iteration/' | relative_url }})
