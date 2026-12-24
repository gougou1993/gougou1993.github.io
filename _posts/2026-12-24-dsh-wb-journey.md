---
title: 实战：用工作台跑通一套完整工作流
date: 2026-12-24 21:56:00 +0800
categories: [技术教程]
tags: [DSH 工作台, 实战复盘]
---

这是「DSH 工作台教程系列」卷三收官篇，也是整个系列的收官。用本站的内容生产流程做一次完整对照，把前面十一篇的操作串成日常节奏。

## 工作流全景

```text
1. 打开工作台，选中博客工作区（卷一 3）
2. 核对模型可用、项目约定已加载（卷一 2、ADE 技能与记忆）
3. 提出需求：规划某教程系列 → 侦察 → A/B/C 方案 → 设计文档
4. 分批写文章：总览与卷次，每批跑构建与链接检查
5. 用面板辅助：便签记临时提醒、文件管理核对目录（卷二 6）
6. 审批与提交：写操作确认范围，可运行节点提交（卷一 4）
7. 用户确认后推送，Actions 部署，线上抽查
8. 沉淀约定：SOUL.md / .learnings/（ADE 拆解）
```

每步对应的系列篇目：

| 步骤 | 对应篇目 |
| --- | --- |
| 选工作区、会话 | [工作区与会话管理]({{ '/posts/dsh-wb-workspace/' | relative_url }}) |
| 模型可用 | [配置模型与多 Provider]({{ '/posts/dsh-wb-models/' | relative_url }}) |
| 提问与迭代 | [第一个真实任务]({{ '/posts/dsh-wb-first-task/' | relative_url }}) |
| 面板辅助 | [常用内置面板实操]({{ '/posts/dsh-wb-panels/' | relative_url }}) |
| 自动化提醒 | [会话互通、导入与定时任务]({{ '/posts/dsh-wb-sessions/' | relative_url }}) |
| 验证与交付 | [Vibe Coding 复盘]({{ '/posts/vibe-coding-journey/' | relative_url }}) |
| 环境层面 | [ADE：DSH 拆解]({{ '/posts/ade-dsh-case/' | relative_url }}) |

## 一次真实交互切片

```text
人：「规划 X 教程系列」
Agent：侦察现有文章 → 给 A/B/C 方案
人：「1-B，标签用 X，建导航页」
Agent：写设计文档 → 提交 → 分批写文章
       → JEKYLL_ENV=production bundle exec jekyll build
       → bundle exec htmlproofer _site --disable-external
人：确认后说「推送」
Agent：git push → 等部署 → 线上抽查
```

这里面工作台承担了三件事：

1. **把文件、终端、审批放在同一界面**，减少来回切换
2. **审批弹窗守住边界**，推送、删除等高风险动作留给人
3. **会话轨迹可回看**，出错能定位是哪一步偏了（见[排障与可观测性]({{ '/posts/dsh-wb-troubleshooting/' | relative_url }})）

## 约定是怎么沉淀的

本站的几条长期约定都来自真实踩坑：

```text
纠错 → .learnings/ 条目 → 反复验证 → 提升到 SOUL.md → 提交前检查
```

例如"生成内容不出现本机用户名""写完先提交、推送单独等指令""侧栏按认知路径排序"——这些不是每次对话临时叮嘱，而是写进工作区文件、随会话自动加载（见[规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }})与[ ADE 技能与记忆加载]({{ '/posts/ade-skills-memory/' | relative_url }})）。

## 哪些能力按需开启

本站日常用到的组合比较克制：

| 能力 | 状态 | 原因 |
| --- | --- | --- |
| 模型配置 | 常开 | 基础 |
| 插件面板（便签/文件/JSON/数据库） | 按需 | 排查特定问题时启用 |
| 自定义插件索引 | 按需 | 装新插件时开启 |
| 自动电脑操作 | 默认关闭 | 需要系统级授权，只在明确任务时开 |
| 跨 Session 消息 | 默认关闭 | 作用范围可跨 Workspace |
| 定时提醒 | 按需 | 周期性任务才需要 |

**默认关闭 + 按需启用**，是工作台最稳的使用姿势（见[插件市场]({{ '/posts/dsh-wb-plugins/' | relative_url }})与[电脑操作]({{ '/posts/dsh-wb-computer-use/' | relative_url }})）。

## 如果重新开始会怎么配

```text
1. 先选一个练习工作区，配好模型，跑通只读任务
2. 把项目约定写进 SOUL.md / AGENTS.md，再开始真实工作
3. 只启用当下需要的面板，别一次全开
4. 每次可运行节点提交，留回退点
5. 配好代理与排障清单，再考虑公网部署
6. 迁移时只带约定与 Profile，密钥重新注入
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [卸载清理与配置迁移]({{ '/posts/dsh-wb-cleanup/' | relative_url }}) |
| 卷三 · 本篇 | 实战：用工作台跑通一套完整工作流 |
| 总览 | [DSH 工作台使用教程总览]({{ '/posts/dsh-wb-roadmap/' | relative_url }}) |
| 导航页 | [DSH 工作台系列]({{ '/dsh-workbench/' | relative_url }}) |

> 本篇是「DeepSeek Harness 工作台教程系列」最后一期。三卷 12 篇从上手、功能全景到进阶运维，完整闭环。

## 小结

- 工作台把模型、文件、终端、审批与面板收进同一界面，适合"人定目标、Agent 执行、人把关"
- 约定写进工作区文件随会话加载，比每次重复叮嘱可靠
- 能力默认关闭、按需启用，高风险动作留人工审批
- 可运行节点及时提交，线上抽查与轨迹回看兜底

至此，[DSH 工作台]({{ '/dsh-workbench/' | relative_url }})、[DSH 插件开发]({{ '/plugins/' | relative_url }})与[ADE 环境工程]({{ '/ade/' | relative_url }})三套系列形成互补：用工作台、写插件、懂环境，各自成体系又彼此衔接。

想深入的话，从这几个地方入手：

- [DSH 工作台使用教程总览]({{ '/posts/dsh-wb-roadmap/' | relative_url }})
- [ADE：实战拆解 DSH]({{ '/posts/ade-dsh-case/' | relative_url }})
- [插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})
