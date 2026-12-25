---
title: 子 Agent、计划与目标
date: 2026-12-25 20:39:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, 子Agent]
---

这是「DeepSeek Harness 核心教程系列」卷二收官篇。按安装版 `docs/subsystems/subagent.zh.md` 等文档，看 DSH 如何管理子 Agent 树、计划与持久目标。

## 统一的 activation API

安装版写明：所有后端都使用 `startActivation`，由 **subagent 树**管理祖先关系、运行归属与通信。

| 能力标记 | 行为 |
| --- | --- |
| `continuable` | 选择本地 Agent 创建，可继续对话 |
| `start` | 选择一次外部执行 |

面向模型的工具采用 `parent` 回传；Workflow 与 code mode 消费者可以等待 caller 结果，不额外向父代理注入消息。

### 目录与归属

- Host 可选指定子级初始 `cwd`；相对路径以父级当前目录为基准解析，省略时在准入阶段捕获
- 面向模型的委派工具不传目录
- 本地子 Session 保留父级原始项目，冷恢复保留其日志中的目录状态
- 历史子会话 descriptor 不可用时，以 `mode: 'unknown'` 保持可发现性，但**不授予继续执行能力**

## 并发容量

`SubagentCapacity` 描述一棵子 Agent 树的当前并发容量：

```text
running : 已占用槽位（含 starting / resident / stopping，不含根）
limit   : 配置上限（调低上限后 running 可能暂时超过 limit）
```

观察容量本身不预留槽位；调度与并发限制由此显式可见（呼应[多 Agent 编排]({{ '/posts/ade-orchestration/' | relative_url }})与[ Multi-Agent 教程]({{ '/posts/multi-agent-tutorial/' | relative_url }})）。

## 计划、目标与工作流

| 子系统 | 职责 |
| --- | --- |
| `goal` | 持久 goal 标识、生命周期快照、激活、变更记录与 Round 归属 |
| `plan` | 当前任务的执行计划与步骤状态 |
| `workflow` | 多步骤、可复用的流程编排 |
| `todo` | 整列表条目类型与持久事件所有权 |

[持久化目录]({{ '/posts/ade-config/' | relative_url }})里讲过"约定随仓库、状态按需持久化"；这些子系统把**长任务的中间状态**变成可恢复、可观测的事实，而不是散落在对话里。

## 与轮次生命周期的衔接

```text
父 Agent 发起 activation
  → 子 Agent 在自己的 Session 中跑轮次（见[轮次生命周期]({{ '/posts/dsh-core-lifecycle/' | relative_url }})）
  → 工具调用仍走同一条[流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }})与审批
  → 结构化摘要回传父级
```

**权限不放大、上下文按需继承、结果摘要回传**，与[运行循环与多 Agent 编排]({{ '/posts/ade-orchestration/' | relative_url }})的通用原则一致。子 Agent 失败不拖垮全部，允许部分结果与人工补位。

## 什么时候不该拆

| 场景 | 判断 |
| --- | --- |
| 单步或线性任务 | 别拆，通信成本大于收益 |
| 几块独立调研 | 并行子 Agent 合适 |
| 实现 vs 审查视角隔离 | 独立上下文更可靠 |
| 需要共享大量隐式上下文 | 先考虑在同一会话内完成 |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [PTC 与工具集治理]({{ '/posts/dsh-core-ptc/' | relative_url }}) |
| 卷二 · 本篇 | 子 Agent、计划与目标 |
| 卷三 · 下一篇 | [能力 Seams 与核心服务]({{ '/posts/dsh-core-seams/' | relative_url }}) |
| 相关 | [多 Agent 与协作]({{ '/posts/multi-agent-tutorial/' | relative_url }}) · [ADE 运行循环]({{ '/posts/ade-orchestration/' | relative_url }}) |
| 总览 | [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }}) |
| 导航页 | [DSH 核心系列]({{ '/dsh-core/' | relative_url }}) |

> 卷二「工具、权限与执行控制」四篇到此完成。卷三进入扩展接缝与运维。

## 踩坑与最佳实践

**把子 Agent 当万能并行**。简单任务拆开反而更慢更贵。

**子 Agent 继承全量权限**。最小权限传递，审批策略一致。

**把子 Agent 全量输出塞回父上下文**。返回结构化摘要。

**忽略 `mode: 'unknown'` 的历史子会话**。可发现但不可继续执行，别误判为可恢复。

**不设并发上限**。用 `SubagentCapacity` 观察并配置 limit。

## 小结

- 子 Agent 通过统一 `startActivation` API 管理，`continuable` 建本地子 Agent，`start` 做一次外部执行
- subagent 树管祖先关系、运行归属与通信，`SubagentCapacity` 暴露并发容量
- `goal` / `plan` / `workflow` / `todo` 让长任务状态可持久、可恢复、可观测
- 子 Agent 仍走同一条工具流水线与审批；能单就不拆

卷三看扩展接缝、Host/Client 网关与升级复盘。

想深入的话，从这几个地方入手：

- [多 Agent 与协作入门与实战]({{ '/posts/multi-agent-tutorial/' | relative_url }})
- [ADE：运行循环与多 Agent 编排]({{ '/posts/ade-orchestration/' | relative_url }})
