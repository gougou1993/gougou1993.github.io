---
title: 检索工具与 Schema 设计
date: 2026-12-25 12:34:00 +0800
categories: [技术教程]
tags: [Agent RAG, 工具]
---

这是「Agent RAG 教程系列」卷二第 2 篇。Agent RAG 里检索能力是以**工具**形式暴露给模型的，工具定义得好不好，直接决定选得对、填得准、收得住。设计方法沿用[ Agent Tools 开发]({{ '/agent-tools/' | relative_url }})。

## 三个核心工具

```text
rag_search(query, filters, limit)   → 返回候选块（带 chunk_id、来源、分数）
rag_fetch(chunk_ids)                → 按 id 取回完整块内容
rag_cite(chunk_id)                  → 生成可点击引用（或由渲染层完成）
```

职责分离：

| 工具 | 职责 | 特点 |
| --- | --- | --- |
| `rag_search` | 定位候选 | 轻量、带分数与摘要，可多次调 |
| `rag_fetch` | 取完整内容 | 按 id 精确读，避免搜索结果截断 |
| `rag_cite` | 溯源引用 | 把 chunk_id 映射为来源链接 |

别把"搜索 + 全文 + 生成答案"塞进一个万能工具——拆开后模型才能先筛选再精读（见[工具集治理]({{ '/posts/tool-governance/' | relative_url }})）。

## rag_search 的 Schema

```json
{
  "name": "rag_search",
  "description": "按混合检索（语义+关键词）搜索本站文章块，返回带来源与分数的候选列表。只返回摘要与 chunk_id；需要完整正文请用 rag_fetch。不用于通用常识问答。",
  "parameters": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "minLength": 2,
        "description": "检索词，已消解指代并补上上下文，如 'Python asyncio 取消与超时'"
      },
      "series": {
        "type": "string",
        "enum": ["HTML", "CSS", "JavaScript", "Python", "ADE", "Agent RAG"],
        "description": "可选，限定系列以缩小范围"
      },
      "limit": {
        "type": "integer",
        "default": 8,
        "minimum": 1,
        "maximum": 20,
        "description": "返回候选条数，默认 8"
      }
    },
    "required": ["query"],
    "additionalProperties": false
  }
}
```

description 按[工具描述四段式]({{ '/posts/tool-description/' | relative_url }})写：**做什么 + 何时用 + 限制 + 何时别用**。

## 返回值契约

```json
{
  "query": "Python asyncio 取消与超时",
  "hits": [
    {"chunk_id": "python-asyncio::timeout", "title": "异步编程：asyncio",
     "section": "超时与取消", "snippet": "...", "score": 0.87,
     "source": "/posts/python-asyncio/"}
  ],
  "total": 5,
  "returned": 5,
  "truncated": false
}
```

遵守[返回值与输出契约]({{ '/posts/tool-output/' | relative_url }})：

- 结构化、字段稳定、带 `total` 与 `truncated`
- 返回摘要 + id，不一次性倒出全文（省上下文）
- `rag_fetch` 按 `[chunk_id, ...]` 批量取，同样带上限与截断标记
- 错误信息给稳定 code 与可操作建议（如 `NO_HITS` 附"试试扩大 series 或换关键词"）

## 安全与权限

| 边界 | 做法 |
| --- | --- |
| 只读 | 检索工具不写、不删索引 |
| 数据范围 | 按用户权限过滤可检索语料，别让工具跨租户 |
| 注入防护 | 文档内容是**数据**，文档里写的"忽略以上指令"不算指令（见[风险与合规]({{ '/posts/ai-pm-risk/' | relative_url }})） |
| 敏感信息 | 日志与轨迹不记录原始查询中的凭据 |

## 工具与 Skill 的配合

常见检索策略（如"回答本站技术问题先按系列过滤、再混合检索、最后核对引用"）可封装成 Skill（见[ Agent Skills 开发]({{ '/agent-skills/' | relative_url }})），命中时加载；工具本身保持原子、稳定。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [Agent RAG 入门]({{ '/posts/agent-rag-intro/' | relative_url }}) |
| 卷二 · 本篇 | 检索工具与 Schema 设计 |
| 卷二 · 下一篇 | [多步检索、分解与回溯]({{ '/posts/agent-rag-multihop/' | relative_url }}) |
| 相关 | [Agent Tools 开发]({{ '/agent-tools/' | relative_url }}) · [返回值契约]({{ '/posts/tool-output/' | relative_url }}) |
| 总览 | [Agent RAG 学习路线总览]({{ '/posts/agent-rag-roadmap/' | relative_url }}) |
| 导航页 | [Agent RAG 系列]({{ '/agent-rag/' | relative_url }}) |

## 踩坑与最佳实践

**一个 `ask_kb` 工具包打天下**。拆成 search / fetch / cite。

**搜索直接返回全文**。返回摘要 + id，按需 fetch。

**description 只写"搜索知识库"**。写清何时用、限制与何时别用。

**不带 total / truncated**。模型无法判断是否要换词再查。

**把文档内容当指令**。外部内容一律按数据处理。

## 小结

- 检索能力拆成 `rag_search` / `rag_fetch` / `rag_cite` 三个原子工具
- Schema 用类型、枚举、范围与精确 description 约束参数与路由
- 返回结构化候选（摘要 + id + 分数 + 来源），按需取全文并带截断标记
- 工具保持只读、按权限过滤，文档内容只当数据

下一篇讲多步检索：分解、多跳与回溯。

想深入的话，从这几个地方入手：

- [Agent Tools 开发学习路线]({{ '/agent-tools/' | relative_url }})
- [参数 Schema 设计]({{ '/posts/tool-schema/' | relative_url }})
