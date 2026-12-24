---
title: Python 学习路线总览
date: 2026-12-24 13:41:00 +0800
categories: [技术教程]
tags: [Python, 学习路线]
---

这是「Python 教程系列」的总入口。博客之前已经写了 [uv 入门与实战]({{ '/posts/uv-tutorial/' | relative_url }})，AI 工程系列里也有多篇用 Python 做示例（LLM、RAG、微调、Evals、MCP 等）。这篇把 Python 本身的学习路径铺开，方便按顺序读或按需查。

## 为什么系统学 Python

Python 是脚本、自动化、数据处理和 AI 开发的默认语言。它上手快，但"能写"和"写得好"之间有段距离：

- 动态类型灵活，但大型项目需要类型注解与静态检查兜底
- 可变对象、默认参数、作用域等细节容易埋坑
- 生成器、装饰器、上下文管理器是地道 Python 的关键
- 异步、测试、打包、项目结构决定代码能不能进生产

这套系列想把"会写几行脚本"提升到"能写清晰、可测、可维护的 Python 项目"。

## 学习路线

```text
工具链（已有）：uv
        ↓
卷一 · 语言核心：语法 → 数据结构 → 控制流与函数 → 模块 → 面向对象 → 异常
        ↓
卷二 · 进阶特性：推导式与生成器 → 装饰器与上下文 → 类型注解 → asyncio
        ↓
卷三 · 标准库与工程：文件与路径 → 标准库 → pytest → 打包发布
        ↓
卷四 · 实战方向：HTTP/API → 数据处理 → AI 小工具
```

卷一、卷二是地基；卷三面向工程化；卷四把前面的内容用起来，并衔接已有的 AI 工程系列。

## 篇目导航

侧栏 [Python 系列]({{ '/python/' | relative_url }}) 有完整目录。

### 卷一 · 语言核心

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [Python 入门与实战：变量、类型与基本语法]({{ '/posts/python-basics/' | relative_url }}) | 已发布 |
| 2 | [数据结构：列表、元组、字典与集合]({{ '/posts/python-data-structures/' | relative_url }}) | 已发布 |
| 3 | [控制流与函数]({{ '/posts/python-control-flow/' | relative_url }}) | 已发布 |
| 4 | [模块、包与导入机制]({{ '/posts/python-modules/' | relative_url }}) | 已发布 |
| 5 | [面向对象编程]({{ '/posts/python-oop/' | relative_url }}) | 已发布 |
| 6 | [异常处理与调试]({{ '/posts/python-errors/' | relative_url }}) | 已发布 |

### 卷二 · 进阶特性

7. [推导式、生成器与迭代器]({{ '/posts/python-generators/' | relative_url }})
8. [装饰器与上下文管理器]({{ '/posts/python-decorators/' | relative_url }})
9. [类型注解与静态检查]({{ '/posts/python-typing/' | relative_url }})
10. [异步编程：asyncio]({{ '/posts/python-asyncio/' | relative_url }})

### 卷三 · 标准库与工程

11. [文件、路径与编码]({{ '/posts/python-files-paths/' | relative_url }})
12. [标准库精选]({{ '/posts/python-stdlib/' | relative_url }})
13. [测试：pytest 入门]({{ '/posts/python-pytest/' | relative_url }})
14. [打包与项目结构]({{ '/posts/python-packaging/' | relative_url }})

已有工具链：[uv 入门与实战]({{ '/posts/uv-tutorial/' | relative_url }})

### 卷四 · 实战方向

15. [HTTP 与 API 实战]({{ '/posts/python-http-api/' | relative_url }})
16. [数据处理实战]({{ '/posts/python-data-processing/' | relative_url }})
17. [用 Python 写一个 AI 小工具]({{ '/posts/python-ai-tool/' | relative_url }})

## 怎么学这套教程

- **每篇都能直接跑**：例子优先用 Python 标准库，不依赖复杂环境；需要第三方包时用 `uv` 建环境
- **按顺序读卷一和卷二**：数据结构、函数、模块、生成器是后面所有内容的前置
- **边读边敲**：`python` 交互式解释器或脚本文件都能即时验证
- **配合 Evals 思维**：写完小工具给它加几条确定性断言（见 [Agent 评估入门与实战]({{ '/posts/agent-evals-tutorial/' | relative_url }})）

## 和其他系列的关系

| 已有系列 | 关联 |
| --- | --- |
| [JavaScript 教程系列]({{ '/js/' | relative_url }}) | 同为语言+工程化系列，可对照两种生态的设计取舍 |
| [uv]({{ '/posts/uv-tutorial/' | relative_url }}) | Python 包与项目管理，卷三的配套工具 |
| [LLM]({{ '/posts/llm-tutorial/' | relative_url }}) / [RAG]({{ '/posts/rag-tutorial/' | relative_url }}) / [MCP]({{ '/posts/mcp-tutorial/' | relative_url }}) | AI 工程系列默认用 Python 实现，卷四第 17 篇会串联 |
| [Linux]({{ '/posts/linux-tutorial/' | relative_url }}) / [Git]({{ '/posts/git-tutorial/' | relative_url }}) | 命令行与版本控制基础 |

## 小结

这套系列想把 Python 从"零散会用"讲成"有完整工程能力"：先装好工具，再吃透语言核心与进阶特性，然后进入标准库、测试与实战。

想马上动手，从[第一篇]({{ '/posts/python-basics/' | relative_url }})开始；想先看模块机制，直接点上面对应的链接。

> 最好的学习方式是每读完一篇，用自己的话把核心机制复述一遍，再写个小例子验证。Python 语法不多，但每个细节都值得亲手试。
