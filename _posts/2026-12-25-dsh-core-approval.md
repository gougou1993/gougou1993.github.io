---
title: 审批、权限预设与沙箱
date: 2026-12-25 20:39:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, 安全]
---

这是「DeepSeek Harness 核心教程系列」卷二第 2 篇。按安装版 `docs/subsystems/approval.zh.md`、`permission-presets.zh.md` 与 `sandbox.zh.md`，拆开 DSH 里"谁决定这个具体操作能不能继续"。

## 审批 seam：失败即拒绝

`dsh-user-approval` 回答一个问题：**这个具体操作是否可以继续？** 它拥有：

| 组成 | 作用 |
| --- | --- |
| `ctx.approval` | 分发服务 |
| `approval/request` | 应答者 waterfall（瀑布式事件） |
| `approval/asked` / `approval/decided` | 仅记录日志的审计事件对 |
| 按会话的 `ask` / `never` 策略 | 会话级审批策略 |

`ApprovalOutcome` 是闭合的：

```text
allowed-once   → 仅授权所询问的那一个操作
rejected / cancelled / unavailable → 调用方一律拒绝
```

**关键安全性质**：缺失应答者、不负责该请求、抛异常或不合规的应答者都会产生 `unavailable`，而**不是放行**。每次请求获得全新的 `ApprovalRequestId`，把 asked 与 decided 审计事件配对，且不与工具调用 id 或会话 id 互换。

UI 通道提供人类应答者；ACP 自动化桥接层可为它拥有的 agent 提供一次性机器决策（见[工具流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }})）。

## 两个独立的 enforcement knob

安装版文档特别强调，权限预设层把**两个相互独立**的强制旋钮捆绑成具名预设：

| 旋钮 | 管什么 |
| --- | --- |
| `sandbox/mode` | 文件系统与命令的沙箱边界 |
| `approval/policy` | 是否需要以及怎样询问人 |

`ctx.permissionPresets` 提供客户端单个 Permissions 选择器。默认配置表：

| 预设 | 沙箱 | 审批 |
| --- | --- | --- |
| `workspace-write` | `workspace-write` | `ask` |
| `danger-full-access` | `danger-full-access` | `never` |

`custom` 与 `auto` 是保留名称，不能配置。配置表拥有未来会话默认值；`registerAuto(admit)` 钩子可在 effect 生命周期内发布仅限当前会话的选项。

**权限预设层是可选能力，不拥有执行策略**：实际强制执行由沙箱与审批各自承担，提示词叙述与回放读取各自旋钮的折叠结果。

## 为什么"授权留给人"

[工具安全边界]({{ '/posts/tool-safety/' | relative_url }})与[插件安全]({{ '/posts/dsh-plugin-security/' | relative_url }})反复强调：授权动作本身不做成 Agent 工具，因为**审批者必须是人（或明确受权的机器决策）**。把 `approval` 设计成"失败即拒绝"正是这条原则的机械保证。

## 排障视角

| 现象 | 查什么 |
| --- | --- |
| 工具没执行、没有报错 | `approval/asked` 是否有对应 `approval/decided` |
| 总是弹审批 | 会话 `approval/policy` 与预设表 |
| 切换权限后仍被拦 | 沙箱与审批是两个独立旋钮，是否只改了一个 |
| 命令越界被拒 | 沙箱模式与文件系统守卫（见[工具流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }})） |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [工具执行流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }}) |
| 卷二 · 本篇 | 审批、权限预设与沙箱 |
| 卷二 · 下一篇 | [PTC 与工具集治理]({{ '/posts/dsh-core-ptc/' | relative_url }}) |
| 相关 | [插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }}) · [ADE 沙箱策略]({{ '/posts/ade-sandbox/' | relative_url }}) |
| 总览 | [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }}) |
| 导航页 | [DSH 核心系列]({{ '/dsh-core/' | relative_url }}) |

## 踩坑与最佳实践

**把权限预设当唯一开关**。它只是捆绑展示，真正执行靠沙箱与审批两个旋钮。

**以为审批异常会放行**。任何异常都是 `unavailable` → 拒绝。

**把审批做成 Agent 工具**。授权必须留给人或显式受权决策。

**用 `danger-full-access` 图省事**。仅用于明确可信的环境。

**找不到工具被拒原因**。按 `approval/asked` 与 `approval/decided` 审计事件对查。

## 小结

- 审批 seam 用 `ctx.approval` + `approval/request` waterfall + 审计事件对回答"这个操作能否继续"
- `allowed-once` 仅授权单次；缺失、异常与不合规应答一律 `unavailable` → 拒绝
- 权限预设把 `sandbox/mode` 与 `approval/policy` 两个独立旋钮捆绑成具名选项
- 失败即拒绝 + 授权留人，是 DSH 安全模型的机械基础

下一篇看 PTC 与工具集治理。

想深入的话，从这几个地方入手：

- [插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})
- [工具执行流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }})
