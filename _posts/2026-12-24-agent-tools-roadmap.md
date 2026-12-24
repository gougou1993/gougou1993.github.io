---
title: Agent Tools 开发学习路线总览
date: 2026-12-24 15:57:00 +0800
categories: [技术教程]
tags: [Agent Tools, 学习路线]
---

这是「Agent Tools 开发教程系列」的总入口。博客之前已有 [Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }})（设计六原则）、[DSH 插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }})（DSH 实现）和 [MCP 入门与实战]({{ '/posts/mcp-tutorial/' | relative_url }})（协议）。

这套系列补上**跨框架的通用开发方法论**：怎么把一个能力设计成模型能选对、填对、用得安全的工具，并测试与治理一整套工具集。

## 工具在 Agent 里的位置

```text
LLM（推理） + 上下文（信息） + Tools（执行能力） + 循环（迭代）
```

工具是 Agent 的"手"。没有工具，模型只能说；有了工具，它能查数据、改文件、调接口。但**工具定义本身就是上下文的一部分**——名字、描述、schema 都会进入系统提示词，直接决定模型会不会选对。

[ Agent Skills]({{ '/agent-skills/' | relative_url }})教"某类任务怎么做"，[MCP]({{ '/posts/mcp-tutorial/' | relative_url }})管"工具怎么标准化接入"，本系列管"**每个工具本身怎么设计好**"。

## 与已有文章的关系

| 已有文章 | 关联 |
| --- | --- |
| [Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }}) | 概念与设计六原则，本系列基础篇 |
| [DSH 插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }}) | `defineTool` 与策略钩子，DSH 具体实现 |
| [MCP 入门与实战]({{ '/posts/mcp-tutorial/' | relative_url }}) | 工具跨客户端接入协议 |
| [Host 服务 + Client UI 组合]({{ '/posts/host-ui-tools/' | relative_url }}) | 一个操作、两个调用方 |
| [Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }}) | 工具选择准确率与回归方法 |

本系列**不重复 DSH 与 MCP 的实现细节**，聚焦可移植的设计与治理方法。

## 学习路线

```text
卷一 · 设计基础：第一个工具 → 工具描述 → 概念篇（已有）
        ↓
卷二 · 契约与健壮性：参数 Schema → 返回值 → 错误设计 → 幂等与安全
        ↓
卷三 · 测试与治理：测试评估 → 工具集治理 → 本站工具集复盘
```

## 篇目导航

侧栏 [Agent Tools 系列]({{ '/agent-tools/' | relative_url }}) 有完整目录。

### 卷一 · 设计基础

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [从零设计第一个 Agent Tool]({{ '/posts/tool-first/' | relative_url }}) | 已发布 |
| 2 | [工具描述：写给模型的 API 文档]({{ '/posts/tool-description/' | relative_url }}) | 已发布 |
| — | [Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }}) | 已有概念篇 |

### 卷二 · 契约与健壮性

3. [参数 Schema 设计]({{ '/posts/tool-schema/' | relative_url }})
4. [返回值与输出契约]({{ '/posts/tool-output/' | relative_url }})
5. [错误设计与可恢复性]({{ '/posts/tool-errors/' | relative_url }})
6. [幂等、副作用与安全边界]({{ '/posts/tool-safety/' | relative_url }})

### 卷三 · 测试、治理与分发

7. [测试与评估工具]({{ '/posts/tool-evaluation/' | relative_url }})
8. [工具集治理与选择机制]({{ '/posts/tool-governance/' | relative_url }})
9. [实战：本站工具集的设计复盘]({{ '/posts/tool-journey/' | relative_url }})

## 怎么读

- **第一次设计工具**：从卷一动手，照着第 1 篇做一个最小定义
- **工具总被调错**：读卷二第 2、3 篇（描述与 schema）
- **担心线上出事**：读卷二第 5、6 篇与卷三第 7 篇
- **工具越加越多**：读卷三第 8 篇

## 小结

设计一个好工具的核心不是"把函数暴露出去"，而是**为模型定义一个清晰、可控、可恢复的能力接口**。

想马上动手，从[第一篇]({{ '/posts/tool-first/' | relative_url }})开始。

> 一句提醒：给模型一个工具，等于给它一只手。先想清楚这只手能碰到什么，再决定要不要接。
