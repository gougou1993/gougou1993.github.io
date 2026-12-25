---
title: 查询构造与上下文组装
date: 2026-12-25 12:34:00 +0800
categories: [技术教程]
tags: [Agent RAG, 上下文]
---

这是「Agent RAG 教程系列」卷一收官篇。检索到的块怎么变成模型读得懂、用得上、不撑爆预算的上下文，是管线里最容易被低估的一环。

## 查询构造

用户的原句未必适合直接检索：

| 原句 | 问题 | 改写 |
| --- | --- | --- |
| "它怎么配的？" | 指代词无上下文 | "GoatCounter 统计脚本怎么配置？" |
| "异步那个" | 太模糊 | "Python asyncio 并发与取消" |
| "2026 十二月写的 RAG" | 含时间口语 | "RAG + 时间范围 2026-12" 转元数据过滤 |

[上下文工程]({{ '/posts/context-engineering-tutorial/' | relative_url }})讲过注意力预算，这里对应到查询：**先消解指代、补上会话上下文，再决定检索词与过滤条件**。

## 上下文组装的顺序

```text
[系统规则与角色]
[会话历史摘要]
[任务指令]
[检索到的证据块（带来源编号）]
[明确要求：仅依据证据回答，无依据则说未找到]
```

证据块前置来源编号，便于引用：

```text
[1] 来源：/posts/python-asyncio/ · 小节：并发执行
    asyncio.gather 并发运行多个协程……

[2] 来源：/posts/agent-tools-roadmap/ · 小节：契约与健壮性
    工具返回值应结构化、限量、带截断标记……
```

回答时引用 `[1]`、`[2]` 并映射到真实链接（见[幻觉、引用与可验证性]({{ '/posts/agent-rag-citations/' | relative_url }})）。

## 去重与预算控制

```text
1. 按 chunk_id 去重（混合检索常返回重复块）
2. 相邻块若来自同一小节，可合并而非堆叠
3. 按分数排序，截断到 token 预算
4. 保留每块来源元数据，别为省 token 把来源裁掉
```

预算建议：证据块占可用上下文的 30–60%，其余留给规则、历史与生成空间。[资源加载]({{ '/posts/html-resource-loading/' | relative_url }})里"关键资源优先"的思路在上下文里同样成立。

## 冲突证据怎么处理

检索可能返回互相矛盾的两块（例如旧版本与新版约定）：

- 按 `updated_at` 与来源优先级排序
- 有冲突时**显式呈现**，别让模型悄悄选一个
- 在 Agent RAG 里，冲突是触发"再查一次"的信号（见[多步检索、分解与回溯]({{ '/posts/agent-rag-multihop/' | relative_url }})）

## 无依据时的行为契约

```text
如果检索结果为空或不足以回答：
- 不要编造
- 说明"未找到依据"，并给出尝试过的关键词/范围
- 建议用户换说法或扩大范围
```

这条规则要写进[行为契约]({{ '/posts/ai-pm-requirements/' | relative_url }})，并用 Evals 验证拒答率，而不是指望模型自觉。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [向量检索与混合检索]({{ '/posts/agent-rag-retrieval/' | relative_url }}) |
| 卷一 · 本篇 | 查询构造与上下文组装 |
| 卷二 · 下一篇 | [Agent RAG 入门：从固定管线到自主检索]({{ '/posts/agent-rag-intro/' | relative_url }}) |
| 相关 | [上下文工程]({{ '/posts/context-engineering-tutorial/' | relative_url }}) · [写 AI 需求]({{ '/posts/ai-pm-requirements/' | relative_url }}) |
| 总览 | [Agent RAG 学习路线总览]({{ '/posts/agent-rag-roadmap/' | relative_url }}) |
| 导航页 | [Agent RAG 系列]({{ '/agent-rag/' | relative_url }}) |

> 卷一「基础与检索管线」三篇 + 概念篇到此完成。卷二进入 Agent 化检索。

## 踩坑与最佳实践

**原句直接检索**。先消解指代、补上下文。

**证据块不编号**。无法稳定引用与溯源。

**去重不做、预算不控**。重复块与过长上下文稀释注意力。

**裁掉来源元数据**。引用与增量更新都依赖它。

**冲突证据让模型自己猜**。显式呈现或触发再查。

## 小结

- 查询先消解指代与补上下文，再转检索词与元数据过滤
- 证据块带来源编号与元数据组装进上下文，按顺序、去重、控预算
- 冲突证据显式呈现，并作为 Agent 再检索的信号
- 无依据时按行为契约拒答，不编造

卷一立住了检索管线。卷二把它交给 Agent：什么时候查、查几次、怎么停。

想深入的话，从这几个地方入手：

- [上下文工程入门与实战]({{ '/posts/context-engineering-tutorial/' | relative_url }})
- [Agent RAG 入门]({{ '/posts/agent-rag-intro/' | relative_url }})
