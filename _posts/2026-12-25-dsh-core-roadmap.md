---
title: DeepSeek Harness 核心教程总览
date: 2026-12-25 20:39:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, 学习路线]
---

这是「DeepSeek Harness 核心教程系列」的总入口。博客之前写了 [DSH 工作台使用教程]({{ '/dsh-workbench/' | relative_url }})（怎么用界面）、[DSH 插件系列]({{ '/plugins/' | relative_url }})（怎么开发扩展）与 [ADE 系列]({{ '/ade/' | relative_url }})（通用环境工程），这套系列补上**内核机制与架构**：DSH 自己是怎么运转的。

## 四套系列的分工

| 系列 | 回答什么 |
| --- | --- |
| [DSH 工作台]({{ '/dsh-workbench/' | relative_url }}) | 界面上怎么配模型、管工作区、用面板 |
| [DSH 插件]({{ '/plugins/' | relative_url }}) | 怎么 `defineTool`、配持久化、打包发布 |
| **本系列 · DSH 核心** | **Agent 循环怎么跑、工具怎么被审批执行、扩展接缝在哪** |
| [ADE]({{ '/ade/' | relative_url }}) | 通用智能体开发环境的组成与治理 |

一句话：**用工作台 → 写插件 → 懂内核 → 泛化到 ADE**。

## 最该先理解的两件事

1. **一切皆插件**：Cordis 是底层框架，模型适配器、工具注册表、会话日志、Agent loop 本身都是插件；不存在需要打补丁的特权内核，所有注册都是插件卸载时撤销的副作用。
2. **回放事实与实时控制分离**：`session/event` 保存持久回放事实，`agent/*` 承载实时控制与状态。

抓住这两点，工具流水线、审批、PTC、能力 Seams 都有了一致的理解框架。

> 本系列机制类事实以安装版 `docs/architecture.zh.md`、`agent-lifecycle.zh.md`、`tool-execution-pipeline.zh.md` 与 `subsystems/*.zh.md` 为依据，具体 API 与分层优先级**以你本机安装版本为准**。

## 学习路线

```text
卷一 · 运行模型：概览（已有）→ 核心架构 → 轮次生命周期 → 会话上下文压缩
        ↓
卷二 · 执行控制：工具流水线 → 审批权限沙箱 → PTC → 子Agent/计划/目标
        ↓
卷三 · 扩展与运维：能力 Seams → API Gateway/Typert → 升级与轨迹复盘
```

## 篇目导航

侧栏 [DSH 核心系列]({{ '/dsh-core/' | relative_url }}) 有完整目录。

### 卷一 · 运行模型与架构

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [DeepSeek Harness 入门与实战]({{ '/posts/deepseek-harness-tutorial/' | relative_url }}) | 已有概念篇 |
| 2 | [DSH 核心架构：Cordis、Profile 与组合树]({{ '/posts/dsh-core-architecture/' | relative_url }}) | 已发布 |
| 3 | [Agent 轮次与步骤生命周期]({{ '/posts/dsh-core-lifecycle/' | relative_url }}) | 已发布 |
| 4 | [会话、上下文与压缩]({{ '/posts/dsh-core-session/' | relative_url }}) | 已发布 |

### 卷二 · 工具、权限与执行控制

5. [工具执行流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }})
6. [审批、权限预设与沙箱]({{ '/posts/dsh-core-approval/' | relative_url }})
7. [PTC 与工具集治理]({{ '/posts/dsh-core-ptc/' | relative_url }})
8. [子 Agent、计划与目标]({{ '/posts/dsh-core-subagents/' | relative_url }})

### 卷三 · 扩展接缝与运维

9. [能力 Seams 与核心服务]({{ '/posts/dsh-core-seams/' | relative_url }})
10. [API Gateway 与 Typert]({{ '/posts/dsh-core-gateway/' | relative_url }})
11. [版本升级与一次完整轨迹复盘]({{ '/posts/dsh-core-upgrade/' | relative_url }})

## 怎么读

- **想理解整体**：读卷一，先建立插件树与轮次循环的心智
- **排查权限或工具行为**：读卷二
- **做架构扩展或升级**：读卷三，并结合[插件开发系列]({{ '/plugins/' | relative_url }})

## 小结

DSH 的设计可以浓缩成一句话：**用 Cordis 的组合与可逆副作用组织一切能力，用事件日志与分层流水线驱动 Agent 循环**。

想马上开始，从[核心架构]({{ '/posts/dsh-core-architecture/' | relative_url }})读起。

> 一句提醒：内核文档描述的是机制与接缝，不是产品功能清单；读它最好的方式是配着一次真实会话轨迹对照。
