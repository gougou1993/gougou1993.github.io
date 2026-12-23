---
title: LLM 入门与实战
date: 2026-12-23 12:28:00 +0800
categories: [技术教程]
tags: [LLM, Transformer, AI]
---

前面七篇依次讲了提示词工程、上下文工程、RAG、MCP、Agent Tools、Harness 工程、DeepSeek Harness。它们都建立在一个底座上——**大语言模型（LLM）**。这篇回到底座，把模型本身讲清楚，再把整个 AI 工程体系串成一条线。

理解 LLM 不需要先啃完论文，但搞清楚"它到底在做什么、能做什么、不能做什么"，后面所有工程决策都会更有把握。

## LLM 是什么

LLM（Large Language Model，大语言模型）是一个用海量文本训练出来的神经网络，核心能力是**根据前面的文本预测下一个 token**。

把这句话展开：

```text
输入：「今天天气」 → 模型输出概率分布：「很」0.62 / 「不」0.21 / 「真」0.09 / ...
选中一个 token → 拼回输入 → 再预测下一个 → 循环直到结束
```

看上去只是"接龙"，但当参数规模、训练数据和计算量都足够大时，这个接龙过程涌现出了理解语义、逻辑推理、写代码、翻译、总结等能力。

它在整个 AI 工程体系里的位置：

```text
LLM（能力底座）
  ↓ 怎么问
提示词工程
  ↓ 给什么信息
上下文工程
  ↓ 外部知识
RAG
  ↓ 外部能力
MCP + Agent Tools
  ↓ 怎么可靠地跑起来
Harness 工程（DSH 等）
```

前七篇是上面这条链，这篇讲最底下那一层。

## 核心原理

### Transformer 与自注意力

现代 LLM 基本都基于 Transformer 架构。它最关键的是**自注意力机制（Self-Attention）**：处理一个词时，能同时"看到"句子里其他所有词，并判断哪些更相关。

例如理解这句话：

```text
「那只猫没抓到老鼠，因为它太慢了」
```

模型要通过注意力把"它"和"老鼠"关联起来，才能判断"太慢"说的是老鼠而不是猫。自注意力让这种长距离依赖能被直接建模，而不像早期 RNN 那样必须一步步传递。

Transformer 还天然适合并行计算，这才让大规模训练成为可能。

### 训练两阶段

| 阶段 | 做什么 | 得到什么 |
| --- | --- | --- |
| 预训练 | 在海量文本上做"预测下一个 token" | 语言能力、世界知识、代码能力 |
| 后训练 | 指令微调（SFT）+ 对齐（RLHF / RLVR 等） | 听懂指令、按人类偏好回答、学会推理 |

预训练是把知识"压"进参数里；后训练是把一个"续写机器"调教成"能对话、能干活的助手"。两者缺一不可——只有预训练的模型会接着你的话往下编，而不是回答你。

### 参数、token、上下文

- **参数量**：模型内部的权重数量，常见的有 7B、32B、70B 等（B = 十亿）。大致决定能力上限，但不是唯一因素，训练数据和架构同样重要
- **token**：模型读写的最小单位，不等于字或词
- **上下文窗口**：单次请求能容纳的输入 + 输出 token 总量，超出会被截断或报错

这三者共同决定了"能给它多少信息、能花多少钱、能跑多快"。

## 关键概念

### Token 与分词

模型不直接看文字，而是先看 token。分词器把文本切成 token 序列：

- 英文大致一个常见词 1 个 token，长词会拆成几段
- 中文通常一个字或几个字 1 个 token，不同模型差异较大
- 代码、标点、空白也都占 token

API 通常按输入和输出 token 分别计费。算成本时别只看字数，要看实际 token 数——中文、代码、表格往往比想象中贵。

### 采样参数

| 参数 | 作用 | 怎么设 |
| --- | --- | --- |
| temperature | 随机性，越低越确定 | 代码/抽取用 0~0.2，创意写作可 0.7+ |
| top_p | 只从累计概率前 p 的 token 里选 | 一般与 temperature 调一个即可 |
| max_tokens | 最大输出长度 | 按任务设上限，防止跑飞 |
| stop | 停止序列 | 生成结构化文本时有用 |

> 同一个提示词，temperature 不同结果会波动。需要稳定输出（如代码、JSON）就调低，甚至设 0。

### 上下文窗口与注意力预算

上下文窗口是硬上限，但"装得下"不等于"用得好"。信息太多时，模型对中间部分的关注度会下降，这就是前面上下文工程讲的"注意力预算"：精准比堆满重要。

### 幻觉

幻觉指模型**自信地编造不存在的事实**——不存在的函数名、API 参数、论文链接、日期。

成因很直接：模型优化的目标是"生成概率最高的合理续写"，而不是"核实事实"。当它不知道答案时，续写一个看起来像答案的句子，概率往往比说"我不知道"更高。

应对方式在前面几篇里都出现过：RAG 提供真实资料、提示词要求"资料不足就说未提及"、工具调用后核对结果、关键事实人工验证。

### 知识截止与无状态

- **知识截止**：预训练数据有时间点，之后发生的事模型默认不知道（除非通过检索或工具提供）
- **无状态**：模型本身不记得上一轮对话，所谓"记忆"都是 Harness 把历史重新送进上下文的结果

理解"无状态"，就理解了为什么会话管理、持久化、记忆分层是 Harness 的核心工作。

## 实战：调用 LLM API

用前面 uv 教程的方式建环境：

```bash
uv init llm-demo
cd llm-demo
uv add openai
```

API key 通过环境变量传入，不写进代码：

```bash
export OPENAI_API_KEY="你的密钥"
```

### 最小对话示例

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])

resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "你是一位简洁的 Python 助手。"},
        {"role": "user", "content": "用一行代码把列表去重并保持顺序"},
    ],
    temperature=0,
    max_tokens=100,
)
print(resp.choices[0].message.content)
print("用量：", resp.usage)
```

几个要点：

- `system` 消息就是系统提示词，定义角色与规则
- `temperature=0` 让输出更稳定
- `resp.usage` 给出 prompt_tokens / completion_tokens，用来算成本

### 流式输出

交互场景要边生成边显示，用 `stream=True`：

```python
stream = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "解释一下什么是注意力机制"}],
    stream=True,
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

### 兼容 OpenAI 格式的端点

很多模型服务（包括 DeepSeek）提供 OpenAI 兼容接口，只需改 `base_url`：

```python
client = OpenAI(
    api_key=os.environ["DEEPSEEK_API_KEY"],
    base_url="https://api.deepseek.com",
)
resp = client.chat.completions.create(
    model="deepseek-chat",
    messages=[{"role": "user", "content": "你好"}],
)
```

这也是为什么前面的教程里工具调用、Agent 循环的代码结构可以复用在不同模型上——接口约定是通用的。

### 成本估算

```python
price_in = 0.15 / 1_000_000     # 示例单价，实际以服务商为准
price_out = 0.60 / 1_000_000
cost = resp.usage.prompt_tokens * price_in + resp.usage.completion_tokens * price_out
```

成本意识在 Agent 场景尤其重要：一个任务跑十轮，每轮都带全量上下文，token 消耗会成倍放大。这正是上下文工程要解决的问题。

## 模型选型

| 维度 | 怎么考虑 |
| --- | --- |
| 任务难度 | 复杂推理、长代码用强模型；分类、抽取用轻量模型 |
| 上下文长度 | 要读长文档就选长窗口模型 |
| 成本与延迟 | 高频调用优先便宜、快的模型 |
| 工具调用 | 需要 Agent 就选函数调用支持稳定的模型 |
| 部署方式 | 云端 API 省事；隐私要求高可本地部署 |

云端 API 和本地模型（如 Ollama、llama.cpp 跑开源权重）的取舍：

| | 云端 API | 本地模型 |
| --- | --- | --- |
| 上手 | 开箱即用 | 需下载权重、配硬件 |
| 能力 | 通常更强 | 受显卡和模型规模限制 |
| 隐私 | 数据出网 | 数据留在本地 |
| 成本 | 按量付费 | 硬件投入 + 电费 |
| 离线 | 不支持 | 支持 |

> 实际项目里常见混合策略：敏感数据走本地，复杂推理走云端。

## AI 工程体系总览

把这一系列串起来，每一层解决一个具体问题：

| 层次 | 解决什么 | 典型手段 |
| --- | --- | --- |
| LLM | 提供基础理解与生成能力 | 模型选型、参数调节 |
| 提示词工程 | 让指令说清楚 | 角色、示例、格式约束 |
| 上下文工程 | 让模型看到恰好够用的信息 | 写入、选取、压缩、隔离 |
| RAG | 接入私有与最新知识 | 分块、向量化、检索、重排 |
| MCP | 标准化接入工具与数据 | Host / Client / Server 协议 |
| Agent Tools | 让工具好用、可控 | 描述、schema、权限、返回控制 |
| Harness 工程 | 把一切组装成可靠系统 | 循环、审批、记忆、评估 |

从下往上，离"能稳定完成真实任务"越来越近；从上往下，离"模型本身的原理"越来越近。这套博客里的 DSH 相关文章，对应的是最上面两层。

## 踩坑与最佳实践

**别把 LLM 当数据库**。精确查找、数值计算、事实核验，交给代码和数据库，别让模型"凭记忆"给答案。

**幻觉必须验证**。涉及 API、版本号、命令参数、引用来源，一律核对原文或跑一遍。

**上下文不是越长越好**。精准的信息比堆满的窗口更有效，也更省成本。

**成本要可观测**。记录每次调用的 token 用量，Agent 循环设上限，避免失控。

**密钥不进代码**。用环境变量或密钥管理服务，别硬编码、别提交到仓库。

**隐私边界要清楚**。敏感数据发给第三方 API 前确认合规要求，必要时用本地模型。

**输出要结构化**。需要程序处理时要求 JSON 或固定格式，并做 schema 校验，别靠正则猜文本。

**模型会变**。换模型或升级后，提示词和工具调用表现可能变化，用基准用例回归测试。

## 小结

LLM 的核心一句话：**基于海量文本训练出的、预测下一个 token 的大模型，经后训练后能听懂指令、完成推理与生成**。

它强在语言理解、语义归纳、代码生成和灵活推理；弱在精确事实、必然正确和持久记忆。前面七篇教程里的所有工程手段——提示词、上下文、RAG、MCP、工具、Harness——本质上都是在**放大它的强项、兜住它的弱项**。

想深入的话，从这几个地方入手：

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)——Transformer 原论文
- [OpenAI API 文档](https://platform.openai.com/docs/)
- [DeepSeek API 文档](https://api-docs.deepseek.com/)
- [Hugging Face LLM 课程](https://huggingface.co/learn/llm-course)
- 本站的提示词工程、上下文工程、RAG、MCP、Agent Tools、Harness 工程教程——从原理到落地

> 最好的学习方式是直接调一次 API，改改 temperature 和提示词，观察输出怎么变；再故意问一个它不知道的事实，亲眼看看幻觉长什么样。动手两小时，比读十篇概念文更有体感。
