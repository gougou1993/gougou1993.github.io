---
title: Agent 轮次与步骤生命周期
date: 2026-12-25 20:39:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, 生命周期]
---

这是「DeepSeek Harness 核心教程系列」卷一第 3 篇。按安装版 `docs/agent-lifecycle.zh.md` 与 `docs/architecture.zh.md#turn-flow`，拆开一轮 Agent 执行：谁参与、事件写在哪里、怎么取消与回放。

## 一轮的参与者

```text
User → Agent → Driver → Hooks → Prompt(ctx.systemPrompt) → LLM(ctx.llm) → Tools(ctx.tools)
                                                                  ↑          │
                                                                  └── 结果回到下一轮
```

| 参与者 | 职责 |
| --- | --- |
| User | 发起任务或继续对话 |
| Agent | 持有会话与轮次状态，协调一次 turn |
| Driver | 驱动步骤执行与调度 |
| Hooks | 监听者，可在关键节点注入/拦截（副作用可逆） |
| Prompt | 组装 `ctx.systemPrompt` 给模型 |
| LLM | `ctx.llm` 流式生成（含工具调用块） |
| Tools | `ctx.tools` 执行工具调用，结果进入下一轮 |

安装版把"持久的回放事实"保存在 `session/event`，把"实时控制与状态"保存在 `agent/*`。**这个分离是理解回放、恢复与并发的关键**：事件日志可重建历史，实时句柄负责当前执行与取消。

## 轮次与步骤

```text
turn（一轮）
  ├─ step：组装 prompt → 调模型
  ├─ step：模型输出含工具调用块 → 记录 tool/call → 执行工具 → 记录 tool/result
  └─ step：结果回到模型 → 继续或结束
```

- **Turn**：从用户发起到 Agent 本轮结束
- **Step**：轮次内的一次模型或工具执行步骤
- **事件**：每一步的关键事实写入 `session/event`（如 `tool/call`、`tool/result`），供 UI 呈现、轨迹回放与评测使用

[工具执行流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }})展开"工具调用块 → 审批 → 执行 → 结果"这段；[会话、上下文与压缩]({{ '/posts/dsh-core-session/' | relative_url }})展开日志如何被压缩与继续。

## 取消与截断

- Agent 句柄支持投递、取消与拦截（见 `subsystems/core.zh.md`）
- 工具执行层负责调度与取消；取消会传播到子进程与命令
- [审批]({{ '/posts/dsh-core-approval/' | relative_url }})被拒时工具体不执行，结果作为拒绝事实进入会话
- 循环上限、预算或无进展检测触发优雅停止（见[运行循环]({{ '/posts/ade-orchestration/' | relative_url }})）

## 与调试轨迹的对应

在工作台或[排障]({{ '/posts/dsh-wb-troubleshooting/' | relative_url }})里看到的一条轨迹，本质就是 `session/event` 的投影：

```text
user/message → llm/stream → tool/call → approval/asked → approval/decided
             → tool/result → llm/stream → assistant/message
```

排查"为什么 Agent 没按预期做"时，按事件顺序定位：

| 位置 | 问什么 |
| --- | --- |
| `user/message` | 输入和上下文是否完整 |
| `llm/stream` | 模型选了什么工具、参数是什么 |
| `tool/call` → `approval/*` | 是否被审批拦住 |
| `tool/result` | 工具返回是否被截断或改写 |
| `assistant/message` | 最终回答依据是否充分 |

## 与[ Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }})的关系

Evals 消费的正是这类可回放事件：给定同一输入与工具环境，比较成功率、轮数与成本。事件日志越规范，回归越可靠（见[评测体系]({{ '/posts/ai-pm-evals/' | relative_url }})）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [DSH 核心架构]({{ '/posts/dsh-core-architecture/' | relative_url }}) |
| 卷一 · 本篇 | Agent 轮次与步骤生命周期 |
| 卷一 · 下一篇 | [会话、上下文与压缩]({{ '/posts/dsh-core-session/' | relative_url }}) |
| 卷二 · 后续 | [工具执行流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }}) |
| 总览 | [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }}) |
| 导航页 | [DSH 核心系列]({{ '/dsh-core/' | relative_url }}) |

## 踩坑与最佳实践

**把实时状态当历史事实**。回放看 `session/event`，别依赖易变的 `agent/*`。

**只看最终回答不看事件链**。定位问题要顺 `tool/call` 与 `approval/*` 逐段查。

**审批拒绝当系统故障**。它是闭合结果，工具体按设计不执行。

**忽略取消传播**。长命令要支持取消，否则轮次停了子进程还在跑。

## 小结

- 一轮由 User → Agent → Driver → Hooks → Prompt → LLM → Tools 协同完成
- `session/event` 保存持久回放事实，`agent/*` 承载实时控制与状态
- 工具调用以 `tool/call` 与 `tool/result` 事件串起，审批、取消都留下事实
- 按事件链排查轨迹，比只看最终回答有效得多

下一篇讲会话日志、上下文组装与压缩。

想深入的话，从这几个地方入手：

- [工具执行流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }})
- [ADE：调试、追踪与可观测性]({{ '/posts/ade-observability/' | relative_url }})
