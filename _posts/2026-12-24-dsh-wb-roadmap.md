---
title: DSH 工作台使用教程总览
date: 2026-12-24 21:56:00 +0800
categories: [技术教程]
tags: [DSH 工作台, 学习路线]
---

这是「DeepSeek Harness 工作台教程系列」的总入口。博客之前写了 [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }})（面向插件开发者）和 [ADE 智能体开发环境系列]({{ '/ade/' | relative_url }})（面向环境工程），但**站在工作台使用者角度、把界面与功能完整走一遍**的教程还没有。

## 三个系列怎么分工

| 系列 | 视角 | 适合 |
| --- | --- | --- |
| 本系列 · DSH 工作台 | 使用者：怎么操作与用好界面 | 日常使用、上手、运维 |
| [DSH 插件系列]({{ '/plugins/' | relative_url }}) | 开发者：怎么装插件、写插件、发布 | 扩展能力 |
| [ADE 系列]({{ '/ade/' | relative_url }}) | 环境工程：通用方法论 + DSH 拆解 | 装配与治理环境 |

本篇系列以安装版 `docs/user/guide/` 用户指南为依据，覆盖从安装启动、配置模型、管理工作区与会话，到面板插件、自动电脑操作、定时提醒、代理部署与排障的完整路径。

> 界面与设置项以你本机安装版本为准；本系列按安装版用户指南写作，不假定所有版本完全一致。

## 学习路线

```text
卷一 · 上手与核心操作：入门 → 模型配置 → 工作区与会话 → 第一个任务
        ↓
卷二 · 功能全景：插件市场 → 内置面板 → 电脑操作 → 会话互通/导入/定时
        ↓
卷三 · 进阶配置与运维：代理部署 → 排障 → 卸载迁移 → 完整工作流复盘
```

## 篇目导航

侧栏 [DSH 工作台系列]({{ '/dsh-workbench/' | relative_url }}) 有完整目录。

### 卷一 · 上手与核心操作

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [DSH 工作台入门：安装、启动与界面总览]({{ '/posts/dsh-wb-intro/' | relative_url }}) | 已发布 |
| 2 | [配置模型与多 Provider]({{ '/posts/dsh-wb-models/' | relative_url }}) | 已发布 |
| 3 | [工作区与会话管理]({{ '/posts/dsh-wb-workspace/' | relative_url }}) | 已发布 |
| 4 | [第一个真实任务：从提问到验证]({{ '/posts/dsh-wb-first-task/' | relative_url }}) | 已发布 |

### 卷二 · 工作台功能全景

5. [插件市场与侧栏面板]({{ '/posts/dsh-wb-plugins/' | relative_url }})
6. [常用内置面板实操]({{ '/posts/dsh-wb-panels/' | relative_url }})
7. [自动电脑操作与权限申请]({{ '/posts/dsh-wb-computer-use/' | relative_url }})
8. [会话互通、对话导入与定时任务]({{ '/posts/dsh-wb-sessions/' | relative_url }})

### 卷三 · 进阶配置与运维

9. [代理、网络与公网部署]({{ '/posts/dsh-wb-network/' | relative_url }})
10. [工作台排障与可观测性]({{ '/posts/dsh-wb-troubleshooting/' | relative_url }})
11. [卸载清理与配置迁移]({{ '/posts/dsh-wb-cleanup/' | relative_url }})
12. [实战：用工作台跑通一套完整工作流]({{ '/posts/dsh-wb-journey/' | relative_url }})

## 怎么读

- **第一次打开工作台**：按卷一顺序走一遍，先把模型和 workspace 配好
- **想摸清都能干什么**：读卷二，按需要启用面板与功能
- **要部署、排障或迁移**：读卷三

## 小结

DSH 工作台把模型、文件、命令、插件面板与自动化能力放在同一个界面里。**先把模型和工作区配对，再逐步启用能力，并理解每一步的审批边界**，就能用得顺手又安全。

想马上开始，从[第一篇]({{ '/posts/dsh-wb-intro/' | relative_url }})读起。

> 一句提醒：工作台里很多能力默认关闭（如自动电脑操作、自定义插件索引、跨 Session 消息），按需开启比一次全开更稳。
