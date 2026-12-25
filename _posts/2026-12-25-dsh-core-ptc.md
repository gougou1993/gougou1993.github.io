---
title: PTC 与工具集治理
date: 2026-12-25 20:39:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, PTC, 工具]
---

这是「DeepSeek Harness 核心教程系列」卷二第 3 篇。按安装版 `docs/subsystems/ptc-runtime.zh.md`，看 PTC（Programmatic Tool Calling）如何把大量工具收进一个按需调用的执行面，以及它与工具集治理的关系。

## PTC 是什么

PTC 执行能力 seam 通过 `ctx.ptcRuntime` 提供：**针对 Host 绑定运行一个程序，报告输出、失败与适用的沙箱事实**。

安装版文档明确两点：

- **PTC 是可选能力，不属于 Agent 循环主干**
- 相关职责拆分：`dsh-ptc-runtime` 提供执行 seam，`dsh-tool-registry-ptc` 负责注册表呈现，`tools` 包负责规范工具返回值，Node 提供方负责已发布的执行提供方

## 请求与执行

```text
PtcRunRequest（程序、绑定、取消、可选执行选择）
   ↓ provider.resolve() 验证支持的选择，应用部署默认值
PtcRunSpec（目录与截止选择明确）
   ↓ provider.run()
输出 / 失败 / 沙箱事实
```

- 省略 `timeout` 使用提供方默认值；数值请求封顶经过时间预算，`null` 请求不设经过时间截止
- 提供方在执行前拒绝不支持的选择
- 取消与沙箱事实一并报告，便于上层审计与展示

## 为什么需要它

工具多到一定规模后，把全部工具定义塞进系统提示词会带来三个问题（见[工具集治理]({{ '/posts/tool-governance/' | relative_url }})）：

| 问题 | PTC 的缓解 |
| --- | --- |
| 上下文预算被工具定义占满 | 暴露一个统一执行面，按需在程序里调用 |
| 模型选错工具或填错参数 | 程序内可组合、循环与处理返回值，减少轮次 |
| 权限面过大 | 仍在 Host 绑定与沙箱事实约束下运行 |

典型形态是让模型写一段受约束的程序，在程序里调用已注册的工具，再把结构化结果返回给循环（见[ Agent Tools 高级编排]({{ '/posts/ade-orchestration/' | relative_url }})里的分层暴露）。

## 与会话级工具可见性的配合

[会话工具治理]({{ '/posts/ade-tools-mcp/' | relative_url }})讲的是"基础工具常驻 + 会话按需启用 + 长尾工具间接调用"；PTC 属于第三层的实现之一。两者共同目标：**最小上下文 + 最小权限**，而不是把所有工具一次性摊开。

## 安全边界

- PTC 程序在 Host 绑定上运行，输出与失败受规范返回值约束
- 沙箱事实与超时由提供方强制执行，不依赖提示词自觉
- 工具执行仍走[工具流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }})的守卫与审批，不因换了调用入口而绕过

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [审批、权限预设与沙箱]({{ '/posts/dsh-core-approval/' | relative_url }}) |
| 卷二 · 本篇 | PTC 与工具集治理 |
| 卷二 · 下一篇 | [子 Agent、计划与目标]({{ '/posts/dsh-core-subagents/' | relative_url }}) |
| 相关 | [工具集治理]({{ '/posts/tool-governance/' | relative_url }}) · [ADE 工具与 MCP]({{ '/posts/ade-tools-mcp/' | relative_url }}) |
| 总览 | [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }}) |
| 导航页 | [DSH 核心系列]({{ '/dsh-core/' | relative_url }}) |

## 踩坑与最佳实践

**以为 PTC 是 Agent 循环主干**。它是可选能力 seam，可替换或不用。

**把 PTC 当绕过审批的捷径**。工具仍走同一条流水线与守卫。

**不给执行设超时**。用提供方默认或显式时间预算。

**工具少也强行上 PTC**。工具集不大时直接暴露更简单（KISS）。

**忽略沙箱事实**。执行报告里的沙箱信息是审计依据。

## 小结

- PTC 通过 `ctx.ptcRuntime` 针对 Host 绑定运行程序，报告输出、失败与沙箱事实
- 它是可选能力 seam，不属于 Agent 循环主干；注册表、返回值与执行提供方各司其职
- 主要价值是工具集膨胀时收窄上下文与权限面，减少模型选错工具的轮次
- 不绕过工具流水线的安全链

下一篇看子 Agent、计划与目标如何协作。

想深入的话，从这几个地方入手：

- [工具集治理与选择机制]({{ '/posts/tool-governance/' | relative_url }})
- [ADE：工具与 MCP 治理]({{ '/posts/ade-tools-mcp/' | relative_url }})
