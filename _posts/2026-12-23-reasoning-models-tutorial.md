---
title: 推理模型与测试时计算入门与实战
date: 2026-12-23 19:14:00 +0800
categories: [技术教程]
tags: [Reasoning, Test-Time Compute, LLM, AI]
---

前面讲 LLM 时说过，模型的三个缩放维度是参数量、训练数据和计算量。过去几年大家主要拼"训练时计算"——模型越做越大、数据越喂越多。但还有一条维度：**在回答问题时多花计算**，也就是测试时计算（Test-Time Compute）。

这两年推理模型（Reasoning Model）的崛起，正把这条维度推到台前：同一个模型，让它"多想一会儿"，在数学、代码、复杂规划上的表现能明显提升。这篇讲清它是什么、怎么工作、怎么用才划算。

## 从"快回答"到"慢思考"

用卡尼曼的双系统类比：

| | 系统 1 | 系统 2 |
| --- | --- | --- |
| 特点 | 快速、直觉 | 缓慢、审慎 |
| 对应 | 普通指令模型直接生成 | 推理模型先展开思考再回答 |
| 优势 | 延迟低、成本低 | 复杂问题准确率高 |
| 劣势 | 容易在多步问题上失误 | 贵、慢、简单题可能过度思考 |

普通指令模型收到问题就直接预测下一个 token；推理模型会先生成一段**内部思考过程**（试探、拆解、纠错、回退），再给出最终答案。

```text
普通模型：  问题 → 答案
推理模型：  问题 → 思考（拆解 → 尝试 → 发现矛盾 → 修正）→ 答案
```

这段思考消耗的是**输出 token**，所以推理模型贵在"想得多"，不是"模型更大"。

## 训练时计算 vs 测试时计算

| | 训练时计算（Pre/Post-training） | 测试时计算（Inference） |
| --- | --- | --- |
| 花在哪 | 训练阶段一次性投入 | 每次请求按需投入 |
| 怎么换能力 | 更大模型、更多数据、RL 训练 | 更多推理 token、多次采样、验证筛选 |
| 更新知识 | 需重训 | 无需重训，按难题动态加预算 |
| 成本特征 | 固定沉没成本 | 按调用量线性增长 |

测试时计算的价值在于**按需分配**：简单问题少花，难题多花。这和 Harness 里"按任务分级"的思路一致。

推理模型通常通过强化学习训练出"会思考"的行为（例如学会检验、回溯、分解），而不是靠人手写思维链模板。

## 测试时计算的几种形式

### 1. 延长思维链

让模型生成更长的推理 token，在内部完成拆解、试错、校验。这是推理模型最直接的方式，常由推理强度参数控制。

### 2. 自我一致性（Self-Consistency）

同一个问题采样多次，对多个答案投票取多数：

```text
问题 → 采样 1 → 答案 A ┐
     → 采样 2 → 答案 A ├─ 多数投票 → A
     → 采样 3 → 答案 B ┘
```

适合有唯一确定答案的任务（数学、选择题、分类），对开放式写作意义不大。

### 3. 搜索与过程奖励

在推理的每一步做束搜索（beam search），用过程奖励模型（PRM）评估"这一步走得对不对"，剪掉坏分支。比纯投票更精细，但实现复杂。

### 4. 生成 → 验证 → 重试

用外部确定性检查器判断答案对不对，不对就带着错误信息重试：

```text
生成答案 → 跑测试 / 校验 schema / 核对来源
              ↓ 不通过
        把错误回灌 → 重新生成
              ↓ 通过
           返回答案
```

这是工程里最实用的一种——**验证器越可靠，测试时计算的收益越大**。写代码有编译器和测试，生成 JSON 有 schema 校验，查资料有原文比对，天然适合。

| 方式 | 额外成本 | 适合任务 |
| --- | --- | --- |
| 延长思维链 | 1~数倍 token | 复杂推理、规划、代码 |
| 自我一致性 | N 倍 | 有唯一答案的题 |
| 搜索 + PRM | 高 | 高价值难题 |
| 生成-验证循环 | 按重试次数 | 有确定性验证器的任务 |

## 实战：调用与自写测试时策略

### 调用推理模型

推理模型通常通过推理强度参数控制"想多久"。以 OpenAI 兼容接口为例：

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])

resp = client.chat.completions.create(
    model="o3-mini",              # 示例推理模型
    messages=[
        {"role": "user", "content": "分析这段并发代码可能的死锁点，并给出修复方案"},
    ],
    reasoning_effort="medium",    # low / medium / high，控制思考预算
)
print(resp.choices[0].message.content)
```

要点：

- 参数名依服务商而异（有的用 `reasoning_effort`，有的用 `thinking` 配置）
- 推理内容通常不直接返回给调用方，只给最终答案和用量统计
- 注意 `usage` 里的推理 token，它是成本大头

### 手写自我一致性

不依赖推理模型，也可以用普通模型实现多数投票：

```python
from collections import Counter
from openai import OpenAI

client = OpenAI()


def ask_once(question: str, n: int = 5) -> list[str]:
    """采样 n 次，返回归一化后的答案。"""
    answers = []
    for _ in range(n):
        resp = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": question}],
            temperature=0.7,
            max_tokens=200,
        )
        answers.append(resp.choices[0].message.content.strip().lower())
    return answers


def majority_vote(question: str, n: int = 5) -> str:
    counts = Counter(ask_once(question, n))
    return counts.most_common(1)[0][0]
```

`temperature` 要 > 0 才有采样多样性；否则五次结果一样，投票没有意义。

### 生成 → 验证循环

工程里更有用的是带验证器的重试：

```python
import json
from openai import OpenAI

client = OpenAI()


def generate_json(prompt: str, schema_keys: set[str], max_retries: int = 3):
    history = [{"role": "user", "content": prompt + "\n只输出 JSON，不要解释。"}]
    for attempt in range(max_retries):
        resp = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=history,
            temperature=0,
        )
        text = resp.choices[0].message.content.strip()
        try:
            data = json.loads(text)
            if set(data.keys()) == schema_keys:
                return data
            error = f"字段不匹配：期望 {schema_keys}，实际 {set(data.keys())}"
        except json.JSONDecodeError as e:
            error = f"JSON 解析失败：{e}"

        # 把错误回灌，让模型修正
        history.append({"role": "assistant", "content": text})
        history.append({"role": "user", "content": f"输出有误：{error}。请修正后只输出合法 JSON。"})
    raise RuntimeError("多次重试后仍未得到合法输出")
```

这就是测试时计算的朴素形态：**用额外调用换正确率**。配合前面 Evals 教程的基准集，可以量化"重试一次"到底把通过率从多少提到了多少。

## 推理模型怎么用才对

### 别再写"请一步步思考"

推理模型内部已经会展开思考，再塞长篇"Let's think step by step"或规定具体推理步骤，反而可能干扰它、增加延迟。

```text
❌ 给推理模型：请按以下五步分析……先列出已知条件，再逐步推导……
✅ 给推理模型：找出这段代码的并发 bug，给出最小修复。约束：不改公共接口。
```

**给它目标和约束，把怎么想交给模型。**

### 分级使用，别全量上

| 任务 | 建议 |
| --- | --- |
| 分类、抽取、改写、简单问答 | 普通模型，低延迟低成本 |
| 多步代码、复杂规划、数学推理 | 推理模型，或提高推理强度 |
| 有确定性验证器的任务 | 普通模型 + 生成-验证循环，有时比推理模型更划算 |

推理模型的 token 成本和延迟可能是普通模型的数倍，默认全量使用会显著推高账单。

### 预算与超时

在 Harness 里给推理任务设上限：思考 token 上限、最大重试次数、整体超时。超预算就返回"未能完成"或降级到普通模型，别无限烧钱。

## 和前面几篇的关系

| 概念 | 关联 |
| --- | --- |
| 提示词工程 | 思维链是"提示词诱导思考"，推理模型是"训练出思考能力" |
| Agent Evals | 验证器是测试时计算的核心，评估集量化收益 |
| Harness 工程 | 负责预算控制、重试循环、模型分级路由 |
| Agent Tools | 工具返回值可作验证信号（测试、编译器、schema） |

测试时计算不是独立的银弹，它要嵌进 Harness 里，由评估告诉它"多花这笔钱值不值"。

## 踩坑与最佳实践

**成本失控**。推理 token 不便宜，高推理强度叠多次采样，账单容易爆炸。先测基准再决定档位。

**延迟过高**。交互式场景可能等不起，用分级策略：简单请求走快模型。

**简单题过度思考**。推理模型在简单任务上可能绕远路甚至答错。按任务难度路由。

**提示词写得过细**。给推理模型规定思考步骤反而帮倒忙，说清目标与约束即可。

**验证器写错**。验证器有 bug 会把正确答案筛掉、把错误答案放过。验证器本身也要测试。

**只靠投票不验证**。多数投票选出的仍可能全是错的；有确定性验证器时优先用验证。

**忽略用量观测**。记录每次请求的推理 token 与成功率，算清"准确率提升 / 成本增加"的性价比。

**以为推理模型不会错**。它只是降低了某些任务的错误率，依然会幻觉，关键事实仍需核对。

## 小结

推理模型与测试时计算的核心，是**把"计算"从只能花在训练阶段，变成每次回答时按需投入**。

三种实用形态：延长思维链、多次采样投票、生成-验证循环。其中**带确定性验证器的重试**在工程里性价比最高——有测试、有 schema、有原文可核对的任务，花几倍调用换正确率通常很值。

用的时候记住三件事：给推理模型目标和约束而不是步骤、按任务难度分级使用、用 Evals 量化"多花的钱换来了多少准确率"。它和提示词、RAG、工具、Harness 组合起来，才构成可靠的推理能力。

想深入的话，从这几个地方入手：

- [Self-Consistency 论文](https://arxiv.org/abs/2203.11171)——多数投票提升推理
- [Chain-of-Thought 论文](https://arxiv.org/abs/2201.11903)——思维链的起点
- [OpenAI Reasoning 指南](https://platform.openai.com/docs/guides/reasoning)
- 本站的 Agent 评估教程与 Harness 工程教程——看验证器与预算控制如何落地

> 最好的练习方式是拿一道有标准答案的题，分别用普通模型、推理模型、普通模型 + 验证器跑一遍，记录正确率、耗时和 token 用量。三组数字摆出来，什么时候该用哪种就一目了然。
