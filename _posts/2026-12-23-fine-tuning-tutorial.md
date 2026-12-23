---
title: 微调（Fine-tuning）入门与实战
date: 2026-12-23 19:10:00 +0800
categories: [技术教程]
tags: [Fine-tuning, LoRA, LLM, AI]
---

前面讲 RAG 时做过一张对比表：微调改的是"模型会什么"，RAG 改的是"模型能看到什么"。RAG 那篇已经展开，这篇把另一半补上——**微调（Fine-tuning）**。

微调指在一个预训练模型的基础上，用特定数据继续训练，调整它的权重，让它在某类任务上更稳定、更符合预期。它和提示词、RAG 不是竞争关系，而是三种不同层级的手段。

## 微调是什么

预训练模型学到了通用语言与知识，但不一定按你的格式、语气、领域习惯回答。微调就是拿一批"输入 → 期望输出"的样例，继续更新模型参数，把它往你要的行为上推。

三种手段的分工：

| 手段 | 改什么 | 生效方式 | 适合 |
| --- | --- | --- | --- |
| 提示词工程 | 不改模型 | 每次请求带指令 | 快速验证、任务常变 |
| RAG | 不改模型 | 检索资料拼进上下文 | 知识常更新、需溯源 |
| 微调 | 改模型权重 | 训练后永久生效 | 固定风格/格式、领域习惯 |

一个常见误区是**把微调当成"给模型灌知识"**。事实性知识更新，RAG 更便宜、更可溯源、随时可改；微调擅长的是**行为与风格的内化**——让模型稳定输出某种格式、说某种术语、按某种推理习惯做事。

## 全量微调 vs 参数高效微调

**全量微调**更新模型所有参数。效果上限高，但显存、算力、存储成本巨大，大模型个人基本玩不动。

**参数高效微调（PEFT）**只训练少量新增参数，冻结原模型权重。最流行的是 **LoRA**：

```text
原始权重 W（冻结，不动）
        +
低秩增量 ΔW = B × A（只训练 A 和 B 两个小矩阵）
```

LoRA 的直觉：模型适应新任务所需的改动，本质上是"低秩"的，用两个很小的矩阵相乘就能近似，不必动几十亿个原参数。

| 方案 | 训练参数量 | 显存需求 | 特点 |
| --- | --- | --- | --- |
| 全量微调 | 100% | 极高 | 上限高、成本极高 |
| LoRA | 通常 <1% | 中 | 性价比最高，主流选择 |
| QLoRA | <1%（4-bit 量化基座） | 低 | 消费级显卡也能跑 |

LoRA 训练完还能把 `B×A` 合并回原权重，导出一个普通模型，推理时没有额外开销；也可以保留多个适配器，按任务切换。

## 什么时候该微调

| 场景 | 首选 |
| --- | --- |
| 任务简单、需求常变 | 提示词工程 |
| 需要最新事实、私有文档、可溯源 | RAG |
| 输出格式严格固定（如特定 JSON、结构化报告） | 微调 |
| 领域术语、行文风格、推理习惯需稳定内化 | 微调 |
| 高并发、对延迟和 token 成本敏感 | 微调小模型 |
| 数据隐私要求高、需本地部署 | 本地模型 + 微调 |

大多数真实项目是**组合使用**：提示词定当前任务，RAG 提供最新事实，微调让模型稳定遵守格式与风格。

> 判断顺序：先试提示词，不够再上 RAG，仍然在格式/风格/成本上过不去，才考虑微调。反过来做，往往花大钱解决了一个改两行提示词就能解决的问题。

## 数据准备

微调的成败，**七成在数据**。

### 数据格式

指令微调（SFT）常用"消息列表"格式：

```json
{
  "messages": [
    {"role": "system", "content": "你是博客写作助手，按本站规范撰写中文教程。"},
    {"role": "user", "content": "写一篇 Agent Skills 入门与实战教程"},
    {"role": "assistant", "content": "---\ntitle: Agent Skills 入门与实战\n..."}
  ]
}
```

训练时只对 `assistant` 部分计算损失——让模型学会"看到这类输入，就该这样输出"。

### 用本站内容做例子

本站已有三十多篇风格统一的文章，天然是一套训练样本：

- `user`：文章标题或写作需求
- `assistant`：对应完整文章正文
- `system`：写作规范（章节结构、代码块、占位符约定）

这样训出来的模型，在写同类文章时更容易稳定遵守格式，不用每次在提示词里重复长篇规范。

### 数据质量清单

- **清洗**：去乱码、去残缺、去无关内容
- **去重**：近似重复会放大 biases
- **去敏感信息**：密钥、隐私、内部路径一律剔除
- **分布均衡**：别让某类样本占九成
- **划分训练集与验证集**：验证集绝不参与训练，防泄漏
- **规模**：LoRA 做风格/格式对齐，几百到几千条高质量样本往往就够；别迷信"越多越好"

## 实战：用 LoRA 微调一个小模型

沿用前面 uv 教程的方式建环境：

```bash
uv init lora-demo
cd lora-demo
uv add torch transformers peft datasets trl accelerate
```

准备 `train.jsonl`，每行一条上面那种 `messages` 格式样本。

最小训练脚本：

```python
import json
from datasets import Dataset
from transformers import AutoModelForCausalLM, AutoTokenizer, TrainingArguments
from peft import LoraConfig, get_peft_model
from trl import SFTTrainer

BASE = "Qwen/Qwen2.5-1.5B-Instruct"   # 示例小模型，按需求替换

tokenizer = AutoTokenizer.from_pretrained(BASE)
model = AutoModelForCausalLM.from_pretrained(BASE, dtype="auto")

rows = [json.loads(line) for line in open("train.jsonl", encoding="utf-8")]
dataset = Dataset.from_list(rows)

lora_config = LoraConfig(
    r=8,                      # 低秩维度
    lora_alpha=16,            # 缩放系数
    lora_dropout=0.05,
    target_modules=["q_proj", "v_proj"],
    task_type="CAUSAL_LM",
)
model = get_peft_model(model, lora_config)

args = TrainingArguments(
    output_dir="./out",
    num_train_epochs=3,
    per_device_train_batch_size=2,
    learning_rate=2e-4,
    logging_steps=10,
    save_strategy="epoch",
)

trainer = SFTTrainer(
    model=model,
    args=args,
    train_dataset=dataset,
    processing_class=tokenizer,
)
trainer.train()

# 合并适配器并保存为普通模型
merged = model.merge_and_unload()
merged.save_pretrained("./merged")
tokenizer.save_pretrained("./merged")
```

关键超参数怎么调：

| 参数 | 起点 | 说明 |
| --- | --- | --- |
| `r`（rank） | 8 或 16 | 越大表达力越强、显存越多；风格对齐 8 足够 |
| `lora_alpha` | 2×r | 控制增量缩放 |
| `learning_rate` | 1e-4 ~ 3e-4 | LoRA 比全量微调可稍大 |
| `num_train_epochs` | 2~3 | 过多易过拟合 |
| `target_modules` | `q_proj,v_proj` | 也可加 `k_proj,o_proj` 等，覆盖更全 |

硬件：1.5B 模型 LoRA 在消费级显卡（约 8–12GB 显存）上可跑；更小的模型甚至能在 CPU 上慢慢训。QLoRA 能进一步压低显存。

> 上面是最小骨架，省略了验证集评估、梯度累积、checkpoint 恢复等生产要素。跑通后再逐步补齐。

## 评估与验证

**别只看 training loss**。loss 下降只说明模型在拟合训练数据，不代表任务变好。

用前面 Agent Evals 教程的方法做前后对比：

1. 准备 20–30 条**未见过的**测试输入，覆盖正常与边界
2. 同一组输入分别跑基线模型和微调模型
3. 用确定性断言判格式合规（front matter 是否合法、结构是否齐全、有无违规占位符）
4. 用模型裁判或人工评风格与准确性
5. 对比成功率、幻觉率、平均 token 与延迟

如果微调后格式更稳、但事实性下降或风格变僵，说明数据太窄或过拟合，需要回退或调整数据分布。

## 踩坑与最佳实践

**拿微调灌知识**。事实更新用 RAG，别指望训练记忆，既贵又容易过时且无法溯源。

**数据质量差**。垃圾样本训出垃圾行为，清洗的收益远大于调超参。

**过拟合**。训练轮数过多、数据量太小，模型死记硬背、泛化变差。留出验证集盯紧。

**灾难性遗忘**。只喂单一任务数据，模型丢掉原有通用能力。混入少量通用样本可缓解。

**忽视许可与隐私**。基座模型的许可证是否允许商用、训练数据是否含敏感信息，开工前确认。

**不做基线对比**。没跑过基线就微调，无法证明到底有没有变好。

**一开始就全量微调**。先 LoRA 试水，确有必要再升级。

**微调后忘了版本管理**。适配器、训练数据、超参配置要一起纳入版本管理，否则结果不可复现。

## 小结

微调的核心不是"让模型记住更多"，而是**用特定数据把模型的行为、格式与风格内化到权重里**。

三个要点：

- **先分清手段**：提示词改指令，RAG 给知识，微调改行为；按顺序试，别一上来就训练
- **数据决定上限**：高质量、去重、去敏、划分验证集，比调参重要
- **LoRA 是默认起点**：只训低秩增量，成本低、可合并、可切换，配合 Evals 做前后对比

本站这套风格统一的教程文章，本身就是一个很好的微调语料示例。把它和前面的 RAG、Agent Evals 教程连起来看：一个管"给什么资料"，一个管"怎么验证变好了"，本篇管"怎么把行为固化进模型"。

想深入的话，从这几个地方入手：

- [LoRA 论文](https://arxiv.org/abs/2106.09685)——低秩适配的原理
- [Hugging Face PEFT 文档](https://huggingface.co/docs/peft)
- [TRL SFT 文档](https://huggingface.co/docs/trl/sft_trainer)
- 本站的 RAG 教程与 Agent 评估教程——对照"知识注入"与"效果验证"

> 最好的起步方式是挑一个小模型、准备几十条格式统一的样例，用 LoRA 跑一轮，再把微调前后的输出并排对比。跑通一次，微调到底是什么就再也不抽象了。
