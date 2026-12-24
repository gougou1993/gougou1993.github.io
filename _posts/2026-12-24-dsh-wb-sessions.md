---
title: 会话互通、对话导入与定时任务
date: 2026-12-24 21:56:00 +0800
categories: [技术教程]
tags: [DSH 工作台, 会话]
---

这是「DSH 工作台教程系列」卷二收官篇。按安装版 `session-control.zh.md` 与 `docs/user/guide/` 整理三项偏高阶的会话能力。

## 跨 Session 发消息

安装版指南说明：`session_send_message` 默认关闭，用于让 Agent 向另一个普通 Session 发送指令或发现，接收方可属于其他 Workspace 或目录。

要点：

- 需要包含 `@deepseek-ai/dsh-web-app` bundle 的 profile（如 `web`），以及目标 Session id
- `headless`、`sdk`、`sdk-minimal`、`acp` profile 没有该工具
- 启用方式是在对应 Web profile 的 `$DSH_HOME/profiles/<profile>/cordis.patch.yml` 追加 patch（保留已有条目；未设 `DSH_HOME` 时默认 `~/.dsh`）
- 启用后，能看到该工具的 Agent（含 subagent）可向 Web Session 控制器能打开的任意普通 Session 发消息
- 发送后要检查回执，注意投递限制

**安全提醒**：该工具默认关闭是有原因的——开启后作用范围可跨 Workspace，只应在明确需要时启用（见[会话控制]({{ '/posts/ade-session/' | relative_url }})与[沙箱策略]({{ '/posts/ade-sandbox/' | relative_url }})）。

## 导入 DeepSeek 对话

按安装版 `deepseek-chat-import.zh.md`：

1. 打开**设置 → 通用设置**
2. 在**数据管理**分组找到**导入 DeepSeek 会话**，点击**导入**
3. 两种方式，结果相同：
   - **从账号导入**：在 DSH 登录 DeepSeek 账号，由 DSH 取回聊天记录（大多数情况）
   - **上传 ZIP**：官网导出聊天记录后上传（不想登录或已有导出文件）
4. 选择**导入到**的工作区，完成后每段对话成为该工作区中的一个会话，保留原标题与时间

适合把官网上的历史讨论带入工作台继续推进。

## Schedule 定时提醒

按安装版 `schedule.zh.md`：

```text
在对话里请模型创建 / 列出 / 查看 / 修改 / 暂停 / 恢复 / 删除提醒
```

| 要点 | 说明 |
| --- | --- |
| 前提 | 先配置模型 provider；Web profile 自带宿主 Schedule 服务与自动化任务页面 |
| 工具 | `standard` / `cordis` / `ptc` preset 声明四个提醒工具；`minimal` / `chat` 不声明 |
| 规则 | 名称、指令、UTC 或 IANA 时区开始时间、RFC 5545 重复规则 |
| 投递 | 当前对话、首次投递新建的对话、或每次投递新建对话 |
| 限制 | 被委派的 subagent 能看到四个工具，但调用会被拒绝 |
| 管理 | 自动化任务页面可创建、修改、运行、暂停、恢复、删除 |

示例请求：

```text
每天 Asia/Shanghai 时区 23:00 提醒我查看当天的构建与部署结果。
```

回复下方的卡片显示名称与频率，点**打开**在右侧栏看详情。检查频率是否符合预期（例如"每天 23:00 重复"而非"仅一次"）。

## 三项能力的分工

| 能力 | 解决什么 |
| --- | --- |
| 跨 Session 消息 | 多个并行 Agent/会话之间传递结果 |
| 对话导入 | 把外部历史带入工作台 |
| 定时提醒 | 周期性或一次性自动触发任务 |

对应[运行循环与多 Agent 编排]({{ '/posts/ade-orchestration/' | relative_url }})里的编排与[会话与上下文]({{ '/posts/ade-session/' | relative_url }})里的交接机制。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [自动电脑操作与权限申请]({{ '/posts/dsh-wb-computer-use/' | relative_url }}) |
| 卷二 · 本篇 | 会话互通、对话导入与定时任务 |
| 卷三 · 下一篇 | [代理、网络与公网部署]({{ '/posts/dsh-wb-network/' | relative_url }}) |
| 相关 | [ADE：会话与上下文]({{ '/posts/ade-session/' | relative_url }}) · [多 Agent 编排]({{ '/posts/ade-orchestration/' | relative_url }}) |
| 总览 | [DSH 工作台使用教程总览]({{ '/posts/dsh-wb-roadmap/' | relative_url }}) |
| 导航页 | [DSH 工作台系列]({{ '/dsh-workbench/' | relative_url }}) |

> 卷二「工作台功能全景」四篇到此完成。卷三进入进阶配置与运维。

## 踩坑与最佳实践

**找不到 `session_send_message`**。默认关闭，需按安装版指南追加 patch 且使用含 web-app bundle 的 profile。

**开了跨 Session 消息却不限范围**。只按明确任务启用，留意可跨 Workspace。

**导入后找不到会话**。确认导入到的工作区是否正确。

**提醒只执行一次**。创建后在详情里核对重复规则与频率。

**让 subagent 管提醒**。安装版明确拒绝 subagent 调用提醒工具。

## 小结

- 跨 Session 消息默认关闭，需 profile patch 启用，可跨 Workspace，务必谨慎
- DeepSeek 对话可从账号或 ZIP 导入，落到选定工作区并保留标题与时间
- Schedule 用自然语言创建/管理，支持 IANA 时区与 RFC 5545 规则，投递到现有或新建对话
- 三项能力分别服务并行协作、历史迁移与周期自动化

卷二铺完功能全景，卷三讲网络部署、排障与清理。

想深入的话，从这几个地方入手：

- [ADE：工作区、会话与上下文管理]({{ '/posts/ade-session/' | relative_url }})
- [ADE：运行循环与多 Agent 编排]({{ '/posts/ade-orchestration/' | relative_url }})
