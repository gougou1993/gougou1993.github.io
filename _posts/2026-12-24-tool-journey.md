---
title: 实战：本站工具集的设计复盘
date: 2026-12-24 15:57:00 +0800
categories: [技术教程]
tags: [Agent Tools, 实战复盘]
---

这是「Agent Tools 开发教程系列」卷三收官篇，也是整个系列的收官。本站的 DSH 插件文章里介绍过一批真实工具，用前面的原则逐条对照，看一套好工具集是怎么落地的。

## 本站工具集一览

| 工具 | 来自插件 | 职责 |
| --- | --- | --- |
| `redis_ping` / `redis_info` / `redis_keys` / `redis_get` | Redis 客户端 | 只读查询 Redis |
| `mysql_databases` / `mysql_tables` / `mysql_describe` / `mysql_indexes` / `mysql_query` / `mysql_info` / `mysql_users` | MySQL 客户端 | 只读查询 MySQL |
| `sticky_note_add` / `list` / `archive` / `unarchive` / `delete` / `restore` | 便签 | 可逆便签操作 |
| HTTP / Shell / 文件 / 搜索 / 任务 / 协作工具 | DSH 本体 | 通用开发与执行能力 |

完整说明见[插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})与各插件文章。

## 逐条对照设计原则

| 原则 | 本站实践 |
| --- | --- |
| 动作清晰 | `redis_keys` 扫键名、`redis_get` 读值、`mysql_describe` 看字段，职责单一 |
| 描述即提示词 | 每个工具在文章中都明确"能做什么、参数是什么、有什么限制" |
| 最小权限 | 数据库工具**全部只读**；`mysql_query` 只接受 SELECT/SHOW/EXPLAIN/DESCRIBE |
| 可逆优先 | 便签删除是移到废纸篓，可放回；归档可取消 |
| 人机都好用 | 找便签可传标题关键词，不必记 id；斜杠命令与 AI 工具语义一致 |
| 双调用方共享 | 面板与 AI 工具调同一份 Host 服务方法（见[ Host 服务 + Client UI 组合]({{ '/posts/host-ui-tools/' | relative_url }})） |

这些不是事后补齐的规范，而是插件设计时就定下的边界。

## 三个值得细看的决定

### 1. 数据库工具为什么坚持只读

面板里可以写 SQL、删键、管用户，但暴露给 AI 的能力刻意收窄为只读：

- 避免模型误删数据或执行写操作
- 写操作留给人手动完成，且面板带确认提示
- 即使出现提示词注入，AI 也摸不到破坏性能力

这正是[幂等、副作用与安全边界]({{ '/posts/tool-safety/' | relative_url }})里"读/写分离 + 授权留人"的现实落地，也呼应[插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})。

### 2. 为什么用关键词代替 id

`sticky_note_archive("购物清单")` 比 `sticky_note_archive("note-8f3a2c")` 对模型友好得多：

- 用户本来就是用标题说话，模型不必凭空猜或先查 id
- 减少一轮"先 list 拿 id、再 archive"的调用
- 参数错误率下降（详见[参数 Schema 设计]({{ '/posts/tool-schema/' | relative_url }})）

### 3. 为什么错误与结果都能直接消费

工具把只读能力做扎实，返回清晰结果；遇到非法连接或参数时给明确提示，让模型能自修（见[错误设计与可恢复性]({{ '/posts/tool-errors/' | relative_url }})）。同时批操作在面板里带确认，形成"AI 提效、人守边界"的分工。

## 如果重新设计会补什么

| 现状 | 可改进 |
| --- | --- |
| 能力说明散在各插件文章 | 汇总一份统一工具契约表与错误码表 |
| 没有专门的触发/参数用例集 | 按[测试与评估工具]({{ '/posts/tool-evaluation/' | relative_url }})补评估用例 |
| 返回值未在文章中给出完整 schema | 补结构化输出示例与截断说明 |
| 仅靠文档约束调用 | 加契约测试与调用轨迹审计（见[工具集治理]({{ '/posts/tool-governance/' | relative_url }})） |

**先安全可用，再逐步工程化**——这套工具集的价值恰恰在于边界一开始就没放松。

## 全系列回顾

```text
卷一 设计基础：第一个工具 → 工具描述 → 概念篇
卷二 契约与健壮性：Schema → 返回值 → 错误设计 → 幂等与安全
卷三 测试与治理：评估 → 工具集治理 → 本站复盘
```

配合已完成的 [Agent Skill 开发]({{ '/agent-skills/' | relative_url }})、[Vibe Coding]({{ '/vibe-coding/' | relative_url }})、[软件工程]({{ '/se/' | relative_url }})、[MCP]({{ '/posts/mcp-tutorial/' | relative_url }})与[DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }})，博客已形成从底层原理、工程方法到 Agent 能力设计的完整体系。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [工具集治理与选择机制]({{ '/posts/tool-governance/' | relative_url }}) |
| 卷三 · 本篇 | 实战：本站工具集的设计复盘 |
| 总览 | [Agent Tools 开发学习路线总览]({{ '/posts/agent-tools-roadmap/' | relative_url }}) |
| 导航页 | [Agent Tools 系列]({{ '/agent-tools/' | relative_url }}) |

> 本篇是「Agent Tools 开发教程系列」最后一期。三卷 9 篇 + 1 篇概念基础，完整闭环。

## 小结

本站工具集的三个关键词：**只读、可逆、人机共享**。

- 数据库工具全部只读，破坏性操作留给人手动确认
- 便签操作软删除、可归档可恢复，降低误操作代价
- 一个操作、两个调用方，面板与 AI 工具共享同一份逻辑
- 用标题关键词代替 id，让模型填参更自然

好工具集不是功能最多，而是**边界最清楚、模型最难用错**。

想深入的话，从这几个地方入手：

- [Agent Tools 开发学习路线总览]({{ '/posts/agent-tools-roadmap/' | relative_url }})
- [插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})
- [DSH 插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})
