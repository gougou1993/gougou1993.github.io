---
title: 常用内置面板实操
date: 2026-12-24 21:56:00 +0800
categories: [技术教程]
tags: [DSH 工作台, 面板]
---

这是「DSH 工作台教程系列」卷二第 2 篇。把站内已介绍的几个常用插件面板串起来，讲清"面板操作"与"对话里让 Agent 做"怎么配合。

## 面板一览

| 面板 | 用途 | 详细教程 |
| --- | --- | --- |
| 便签 | 快速记录、归档、软删除 | [便签]({{ '/posts/dsh-sticky-notes/' | relative_url }}) |
| 文件管理 | 浏览、整理工作区文件 | [文件管理]({{ '/posts/dsh-file-manager/' | relative_url }}) |
| JSON 编辑器 | 查看与编辑 JSON | [JSON 编辑器]({{ '/posts/dsh-json-editor/' | relative_url }}) |
| 个税计算器 | 专项计算 | [个税计算器]({{ '/posts/dsh-income-tax/' | relative_url }}) |
| Redis 客户端 | 只读查询键与信息 | [Redis 客户端]({{ '/posts/dsh-redis-client/' | relative_url }}) |
| MySQL 客户端 | 只读 SQL 查询、库表浏览 | [MySQL 客户端]({{ '/posts/dsh-mysql-client/' | relative_url }}) |

各面板的安装步骤、索引源与权限说明见[ DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})，这里不重复。

## 人机双入口的典型用法

同一个 Host 服务，面板给人点、工具给 Agent 调：

```text
场景：排查一次缓存异常
1. 在 Redis 面板点开连接，看 key 分布
2. 对话中让 Agent 用 redis_keys / redis_get 精确查某类键
3. 需要删键时回面板手动操作（工具保持只读）
```

这套分工来自[工具安全边界]({{ '/posts/tool-safety/' | relative_url }})：**只读能力给 Agent，破坏性操作留给人**。

数据库面板同理：面板里可以写 SQL、管库管用户，但 `mysql_query` 工具只接受只读 SQL（见[插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})）。

## 便签与上下文配合

便签适合放**跨会话要记住的小事**：

- 在面板里记一条"下次注意：链接用绝对站点路径"
- 对话中让 Agent 列出便签，作为本轮上下文
- 归档与软删除保证误操作可恢复（[便签教程]({{ '/posts/dsh-sticky-notes/' | relative_url }})）

长期约定仍应进 `SOUL.md` / Skill，便签更适合临时提醒；边界见[规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }})。

## 文件管理与 JSON 编辑器

| 面板 | 适合人做 | 适合交给 Agent |
| --- | --- | --- |
| 文件管理 | 目视确认目录结构、手动整理 | 批量扫描、按规则重命名 |
| JSON 编辑器 | 检查单个配置文件、格式校验 | 批量更新字段、生成结构化输出 |

用关键词代替 id（如 `sticky_note_archive("购物清单")`）能让 Agent 少查一轮，见[工具集设计复盘]({{ '/posts/tool-journey/' | relative_url }})。

## 面板安全习惯

- 数据库、Redis 连接凭据由客户/本机密钥管理，不贴进对话
- 面板里的写操作看清影响范围再点确认
- 不用的面板及时禁用，减少侧栏噪音与权限面（见[插件市场]({{ '/posts/dsh-wb-plugins/' | relative_url }})）

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [插件市场与侧栏面板]({{ '/posts/dsh-wb-plugins/' | relative_url }}) |
| 卷二 · 本篇 | 常用内置面板实操 |
| 卷二 · 下一篇 | [自动电脑操作与权限申请]({{ '/posts/dsh-wb-computer-use/' | relative_url }}) |
| 相关 | [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }}) · [工具安全边界]({{ '/posts/tool-safety/' | relative_url }}) |
| 总览 | [DSH 工作台使用教程总览]({{ '/posts/dsh-wb-roadmap/' | relative_url }}) |
| 导航页 | [DSH 工作台系列]({{ '/dsh-workbench/' | relative_url }}) |

## 踩坑与最佳实践

**面板和对话各干各的**。它们共享 Host 服务，可配合排查。

**让 Agent 直接删键/写库**。破坏性操作回面板手动做。

**把连接密码贴进对话**。凭据走设置与密钥管理。

**所有面板全开**。按需启用，减少噪音与权限面。

## 小结

- 常用面板包括便签、文件管理、JSON 编辑器、个税计算器、Redis 与 MySQL 客户端
- 面板与 Agent 工具共享 Host 服务，适合"人看面板、Agent 做精确查询、人做破坏性操作"
- 便签适合临时提醒，长期约定进规则或 Skill
- 按需启用面板，凭据不进对话

下一篇讲自动电脑操作与系统权限申请。

想深入的话，从这几个地方入手：

- [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})
- [Host 服务 + Client UI 组合]({{ '/posts/host-ui-tools/' | relative_url }})
