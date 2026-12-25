---
title: 工具执行流水线
date: 2026-12-25 20:39:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, 工具]
---

这是「DeepSeek Harness 核心教程系列」卷二第 1 篇。按安装版 `docs/tool-execution-pipeline.zh.md`，看一次工具调用从模型输出块到结果返回，中间经过哪些瀑布、守卫与审批。

## 流水线总览

```text
Assistant 消息含工具调用块
  ↓ 先记录 Session 事件 tool/call
UI 呈现 pending card（presentCall(args)）
  ↓
tools/pre-execute 瀑布（hooks、permission、sandbox）
  ↓
单调守卫（deny 或 abstain；identity protected）
  ↓
ctx.approval 一次性提示（缺失或无法应答 → 拒绝）
  ↓
tools/execute 瀑布 → 工具体执行（被拒则跳过）
  ↓
定义拥有的 projectContent → 后置策略
  ↓
finalizeContent → tools/post-execute 瀑布 → tools/result
```

`ctx.tools.execute()` 负责原始批次解析、调度、取消与 Session 调用/结果日志；选中的根注册表只提供调用可以运行的条目。三个瀑布都可以转换调用，而**无需改动 Agent 循环主干**——这也是[一切皆插件]({{ '/posts/dsh-core-architecture/' | relative_url }})的具体体现。

## 为什么先记 tool/call 再执行

`tool/call` 在工具体执行**之前**写入日志，因此：

- 即使被守卫拒绝、审批取消或执行崩溃，轨迹里仍有"曾尝试调用"的事实
- UI 能先呈现待审批卡片，用户不必等工具执行
- 排障时能区分"模型想做什么"与"系统允许了什么"（见[轮次生命周期]({{ '/posts/dsh-core-lifecycle/' | relative_url }})）

## 三段瀑布与单调守卫

| 阶段 | 作用 |
| --- | --- |
| `tools/pre-execute` | 钩子、权限、沙箱检查，可改写调用参数 |
| 单调守卫 | 只做 `deny` 或 `abstain`，身份受保护，不可放松已施加的限制 |
| `tools/execute` / `tools/post-execute` | 执行与结果改写、观测、UI 呈现 |

**单调（monotonic）**是关键安全设计：守卫只能收紧不能放宽，避免后续插件把前面拒绝的操作"救回来"。这与[工具集治理]({{ '/posts/tool-governance/' | relative_url }})里"最小权限"一致。

## 审批处于哪一步

文档写明：`ctx.approval` 一次性提示**缺失或无法应答一律拒绝**，不默认放行；除非结果为 `allowed-once`，否则调用方一律拒绝。详见[审批、权限预设与沙箱]({{ '/posts/dsh-core-approval/' | relative_url }})。

## 内容改写与结果观测

- `projectContent` 由定义拥有，在后置策略之前安装准备好的内容
- `finalizeContent` 与 `tools/result` 在之后执行
- 过长结果可截断或落盘回摘要（见[返回值契约]({{ '/posts/tool-output/' | relative_url }})）

所以你在轨迹里看到的 `tool/result`，未必是工具原始返回值——可能已经过内容改写与策略处理。排查数据差异时要分清"工具返回了什么"与"模型收到了什么"。

## 与插件开发的关系

写工具时（见[插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }})）通常接触的是 `defineTool` 与策略/渲染；流水线本身由宿主与组合提供。理解流水线能回答：

- 为什么参数在工具体里和模型输出不一样（前置瀑布改写）
- 为什么工具体没跑（守卫拒绝或审批未通过）
- 为什么结果比预期短（后置改写与截断）

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [会话、上下文与压缩]({{ '/posts/dsh-core-session/' | relative_url }}) |
| 卷二 · 本篇 | 工具执行流水线 |
| 卷二 · 下一篇 | [审批、权限预设与沙箱]({{ '/posts/dsh-core-approval/' | relative_url }}) |
| 相关 | [DSH 插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }}) · [Agent Tools 返回值契约]({{ '/posts/tool-output/' | relative_url }}) |
| 总览 | [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }}) |
| 导航页 | [DSH 核心系列]({{ '/dsh-core/' | relative_url }}) |

## 踩坑与最佳实践

**只看工具体日志**。先查 `tool/call`、瀑布与守卫，再查工具体。

**以为审批超时会放行**。缺失或无法应答一律拒绝。

**试图在后续插件放宽已拒绝的调用**。守卫是单调的，只能收紧。

**把 `tool/result` 当原始返回**。结果可能已改写或截断。

**在循环里硬编码权限判断**。策略写在瀑布与守卫里，循环保持不变。

## 小结

- `ctx.tools.execute()` 管解析、调度、取消与日志，权限与策略由可组合的瀑布和守卫承担
- `tool/call` 先于执行写入，被拒也有事实可查
- 三段瀑布 + 单调守卫 + 审批构成"只收紧不放宽"的安全链
- `projectContent` / `finalizeContent` / `tools/result` 决定模型最终看到的结果

下一篇细看审批、权限预设与沙箱这三个 enforcement knob。

想深入的话，从这几个地方入手：

- [审批、权限预设与沙箱]({{ '/posts/dsh-core-approval/' | relative_url }})
- [插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})
