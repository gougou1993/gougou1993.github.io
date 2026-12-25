---
title: 能力 Seams 与核心服务
date: 2026-12-25 20:39:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, 架构]
---

这是「DeepSeek Harness 核心教程系列」卷三第 1 篇。按安装版 `docs/capability-seams.zh.md` 与 `docs/subsystems/README.zh.md`，看 DSH 怎么把"能力"定义成可替换的接缝，而不是写死的实现。

## 什么是能力 Seam

安装版把服务分为几类：

| 类别 | 含义 |
| --- | --- |
| 核心主干服务 | Agent 循环等主干依赖的 `ctx.*` |
| **可替换的能力 seam** | Service Definition + 一个或多个 Provider + Consumer |
| 组合包 / 组合点 | 按 profile 叠加、可被上层 patch |
| 独立服务 | 相对独立的能力 |

典型 seam 的结构：

```text
Service Definition（ctx.xxx 的契约与词汇）
   ├─ Service Provider A（默认实现）
   └─ Service Provider B（可替换实现）
Consumer（命令 / UI / Agent 工具）
```

[压缩]({{ '/posts/dsh-core-session/' | relative_url }})就是标准例子：`dsh-compaction` 定义 `ctx.compaction`，`dsh-compaction-basic` 提供后端，`/compact` 是消费者；基于 tokenizer 或模板的后端是实现同一接口的兄弟包。

## 为什么这样设计

| 收益 | 说明 |
| --- | --- |
| 可替换 | 换模型适配器、压缩后端、bash 实现不用改主干 |
| 可独立演进 | Definition 稳定，Provider 各自迭代 |
| 可组合 | 不同 profile 选不同 Provider，仍共享同一契约 |
| 可测试 | 针对 Definition 写契约测试，替身实现易构造 |

这和[依赖倒置原则]({{ '/posts/se-design-principles/' | relative_url }})与[工具契约]({{ '/posts/agent-rag-tools/' | relative_url }})一脉相承：**高层依赖抽象，具体实现由组合决定**。

## 子系统目录怎么用

`docs/subsystems/README.zh.md` 给出每个子系统的负责内容与接线：它是什么、操作哪些数据结构、由哪个 `ctx` 服务或事件作用域支撑，以及生成的 Cordis API 参考。常见类别：

| 类别 | 子系统示例 |
| --- | --- |
| 循环与会话 | `core`、`llm-streaming`、`session`、`conversation`、`compaction`、`token-meter` |
| 工具与执行 | `tools`、`sandbox`、`approval`、`permission-presets`、`shell`、`filesystem`、`subprocess`、`ptyrt` |
| 编排与状态 | `subagent`、`plan`、`goal`、`workflow`、`todo`、`schedule`、`jobs` |
| 上下文与能力 | `system-prompt`、`skills`、`workspace`、`scope`、`blob`、`storage` |
| 网关与客户端 | `typert`、`web-client`、`web-server`、`commands`、`slots`、`client-modules` |

**查法**：先按职责找到子系统名，再看它拥有哪个 `ctx` 服务与哪些事件，最后确认它是主干还是可选 seam。这与[ DSH 核心架构]({{ '/posts/dsh-core-architecture/' | relative_url }})的"最终配置树"配合，能定位"到底是谁提供了这个能力"。

## 与插件开发的关系

- 写新 Provider → 实现已有 Definition 的契约，通过 patch 替换或并存（见[第一个 DSH 插件]({{ '/posts/first-dsh-plugin/' | relative_url }})）
- 写新能力 → 先定义 seam，再提供默认实现，别直接改主干
- 换实现 → 看[版本兼容]({{ '/posts/engine-dsh-compatibility/' | relative_url }})与[ API Gateway]({{ '/posts/dsh-core-gateway/' | relative_url }})的边界

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [子 Agent、计划与目标]({{ '/posts/dsh-core-subagents/' | relative_url }}) |
| 卷三 · 本篇 | 能力 Seams 与核心服务 |
| 卷三 · 下一篇 | [API Gateway 与 Typert]({{ '/posts/dsh-core-gateway/' | relative_url }}) |
| 相关 | [Cordis 框架入门]({{ '/posts/cordis-fundamentals/' | relative_url }}) · [设计原则]({{ '/posts/se-design-principles/' | relative_url }}) |
| 总览 | [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }}) |
| 导航页 | [DSH 核心系列]({{ '/dsh-core/' | relative_url }}) |

## 踩坑与最佳实践

**直接改主干实现**。先查有没有现成 seam，写 Provider 替换。

**Definition 与 Provider 混在一个包里**。契约与实现分离，才能独立替换。

**把可选 seam 当主干依赖**。如压缩、PTC 都可缺，消费方要能降级。

**凭名字猜子系统职责**。按子系统目录查它拥有的服务与事件。

**为一次性需求造新 seam**。先用现有扩展点，等多方需要再抽象。

## 小结

- 能力 Seam = Service Definition + Provider(s) + Consumer，是 DSH 可替换性的基本单元
- 服务分核心主干、可替换 seam、组合点与独立服务，子系统目录提供权威接线
- 压缩、PTC、审批、bash 等都用同一模式，理解一次即可迁移
- 扩展优先实现或替换 seam，不直接改主干

下一篇看 Host 与 Client 之间的 RPC 边界。

想深入的话，从这几个地方入手：

- [Cordis 框架入门]({{ '/posts/cordis-fundamentals/' | relative_url }})
- [API Gateway 与 Typert]({{ '/posts/dsh-core-gateway/' | relative_url }})
