---
title: 会话、上下文与压缩
date: 2026-12-25 20:39:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, 会话, 上下文]
---

这是「DeepSeek Harness 核心教程系列」卷一收官篇。按安装版 `docs/subsystems/compaction.zh.md` 等文档，讲清会话事件如何成为模型上下文、以及上下文过长时压缩 seam 怎么工作。

## 会话日志与 Surface

`session/event` 是追加式的事件日志；其中**产生消息的事件**构成模型可见的 surface，而许多控制与审计事件（如 `compaction/start`、`approval/asked`）只写日志、不进入 surface。

```text
session/event（全部事实：消息 + 审批 + 压缩 + 用量…）
        ↓ 投影
surface（进入模型上下文的消息序列）
```

[轮次生命周期]({{ '/posts/dsh-core-lifecycle/' | relative_url }})里讲的回放事实就来自这份日志；[工作台会话管理]({{ '/posts/dsh-wb-workspace/' | relative_url }})看到的界面也是它的投影。

## 上下文由什么组成

```text
system prompt（规则、工具与技能目录、能力说明）
+ 长期约定（SOUL.md / 项目规则）
+ 会话 surface（历史消息与工具结果）
+ 本轮输入
```

| 组成 | 对应机制 |
| --- | --- |
| 系统指令 | `ctx.systemPrompt`，可通过组合贡献/替换 |
| 技能 | 目录只暴露 name/description，命中后加载正文（见[技能与记忆加载]({{ '/posts/ade-skills-memory/' | relative_url }})） |
| 工具结果 | `tool/result`，过长时截断或落盘回摘要（见[返回值契约]({{ '/posts/tool-output/' | relative_url }})） |
| 用量 | `token-meter` 记录标量与位置回放度量 |

[上下文工程]({{ '/posts/context-engineering-tutorial/' | relative_url }})讲的是通用原理，这里对应到 DSH 的具体接线。

## 压缩（Compaction）：可选能力 Seam

安装版文档明确：压缩是**能力 seam**，由 Service Definition（`ctx.compaction`）、Service Provider（如 `dsh-compaction-basic` 后端）与 Consumer（如 `/compact` 命令）组成，**不属于 agent loop 主干**，可换实现或禁用。

三种日志事件括住一次压缩：

| 事件 | 作用 |
| --- | --- |
| `compaction/start` | 获取日志记录锁；`turn` 为数字表示自动轮次，`null` 表示独立手动尝试 |
| `compaction/summary` | 记录安全摘要投影、被遮蔽的 surface 范围与 seq、估算 token 数、provider/model/usage |
| `compaction/end` | 用相同归属值释放锁 |

摘要本身通过一条带 `surfaceOp: { op: 'replace', startSeq, endSeq }` 的 `user/message` 进入 surface；下一次模型尝试用普通 `system/message` 替换操作合并当前系统指令。

### 锁的意义

`start` 与 `end` 括住整个操作：先写 start，再生成摘要、写 summary 与替换，最后写 end。**中途崩溃会留下"有 start 无 end"的可检测遗留锁**，而不是虚假声称压缩完成；活动的未匹配 start 会阻塞所有压缩入口点。

这与[数据一致性]({{ '/posts/se-data-modeling/' | relative_url }})里"用明确状态机避免半完成"的思路一致。

## 用量与成本可观测

`token-meter` 提供不可变的标量与位置回放度量，附带已消费日志修订号。结合[用量报表]({{ '/posts/ade-models/' | relative_url }})与[可观测性]({{ '/posts/se-observability/' | relative_url }})，可以回答：

- 哪一轮上下文膨胀最快
- 工具结果是否占了大头
- 压缩后是否真的省了 token

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [Agent 轮次与步骤生命周期]({{ '/posts/dsh-core-lifecycle/' | relative_url }}) |
| 卷一 · 本篇 | 会话、上下文与压缩 |
| 卷二 · 下一篇 | [工具执行流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }}) |
| 相关 | [上下文工程]({{ '/posts/context-engineering-tutorial/' | relative_url }}) · [ADE：会话管理]({{ '/posts/ade-session/' | relative_url }}) |
| 总览 | [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }}) |
| 导航页 | [DSH 核心系列]({{ '/dsh-core/' | relative_url }}) |

> 卷一「运行模型与架构」三篇 + 概念篇到此完成。卷二进入工具、权限与执行控制。

## 踩坑与最佳实践

**把全部事件当模型上下文**。只有产生消息的事件组成 surface，控制事件只写日志。

**以为压缩是内核固定行为**。它是可替换的能力 seam，分 Definition/Provider/Consumer。

**压缩中途崩溃后不查遗留锁**。有 `compaction/start` 无 `compaction/end` 就是残留。

**不量 token 就调上下文策略**。用 token-meter 与事件位置定位膨胀点。

**工具结果原样回灌**。截断或落盘回摘要，见[返回值契约]({{ '/posts/tool-output/' | relative_url }})。

## 小结

- `session/event` 是追加式事实日志，surface 是其中进入模型上下文的消息投影
- 上下文由 system prompt、规则、技能目录、会话 surface 与本轮输入组装
- 压缩是可替换 seam，用 `compaction/start|summary|end` 与锁保护一致性
- `token-meter` 提供可回放度量，支撑成本与上下文优化

卷二拆开最影响可控性的部分：工具怎么被审批、守卫与沙箱拦住。

想深入的话，从这几个地方入手：

- [工具执行流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }})
- [上下文工程入门与实战]({{ '/posts/context-engineering-tutorial/' | relative_url }})
