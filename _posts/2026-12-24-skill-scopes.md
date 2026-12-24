---
title: 作用域与安装
date: 2026-12-24 15:44:00 +0800
categories: [技术教程]
tags: [Agent Skills, 作用域]
---

这是「Agent Skill 开发教程系列」卷三第 1 篇。Skill 放哪一层、谁能看见、同名谁赢、改了怎么生效——这些是多人、多项目使用时必须搞清的工程问题。

## 本地发现优先级

以 DSH 安装版 `docs/subsystems/skills.zh.md` 为准，本地提供方按 rank 顺序扫描（数字越小越优先）：

| Rank | 来源 | 根目录 |
| --- | --- | --- |
| 100 | `project-dsh` | `<projectRoot>/.dsh/skills` |
| 200 | `project-agents` | `<projectRoot>/.agents/skills` |
| 300 | `custom` | `Config.customSkillDirs` |
| 400 | `user-dsh` | `<dshHome>/skills` |
| 500 | `user-agents` | `<agentsHome>/skills` |
| 600 | `bundled` | 配置的内置 skill 目录 |

项目根目录是包含 `.git` 的最近祖先目录；找不到时用当前工作目录。

> 具体路径与 rank 以你本机安装版本为准。

## 该放哪一层

| 范围 | 放哪 | 例子 |
| --- | --- | --- |
| 只属于这个项目、随仓库共享 | `<projectRoot>/.dsh/skills` | 本站写作规范、发布流程 |
| 个人在所有项目都要用 | `<dshHome>/skills` | 个人偏好的代码审查清单 |
| 随插件或工具分发 | bundled / 随包提供方 | 某插件配套的操作手册 |

**默认优先项目级**：随 git 版本管理、团队成员自动获得、换机不丢。个人习惯才放用户级。

## 同名冲突

读取时合并全局层与观察 scope 的链，**最近层的同名条目直接胜出**；同一层内再按 rank、提供方顺序裁决。

实际影响：

- 项目级 `blog-post-style` 覆盖用户级同名 Skill
- 团队可以随仓库统一规范，压过个人版本
- 排查"我改了 Skill 却不生效"，先查有没有更高优先级的同名文件

## 生效与热更新

目录发现带缓存，但正文不缓存：

- **改正文**：每次 `get()` 重新读取，下一次调用即生效
- **新增/删除目录**：由文件监视器（Chokidar）检测，通常无需重启
- **改 frontmatter / 权限策略**：可能触发目录更新消息，客户端按新快照呈现
- 监视失败时观测可能不完整，但不隐藏仍可读的候选项

如果改完没反应，先确认路径放对、名字一致、没有同名遮蔽，必要时重启会话。

## 版本管理

Skill 是文本，理应进 git：

```bash
git add .dsh/skills/blog-post-style/
git commit -m "docs: add blog-post-style skill"
```

- 正文、资源与评估用例一起提交
- 改 description 或硬约束时写清原因，便于回溯何时开始误触发
- 与项目约定（`SOUL.md`、`AGENTS.md`）同步审查，避免冲突

## 不适用的场景

- 临时试写的 Skill 别直接放项目目录污染团队，先在本地或分支里试
- 含个人凭据或私有路径的手册不进共享仓库（见[发布与团队共享]({{ '/posts/skill-distribution/' | relative_url }})）
- 只有一个人用的习惯放用户级，别强加给团队

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [与规则、记忆、工具的边界]({{ '/posts/skill-boundaries/' | relative_url }}) |
| 卷三 · 本篇 | 作用域与安装 |
| 卷三 · 下一篇 | [发布与团队共享]({{ '/posts/skill-distribution/' | relative_url }}) |
| 概念基础 | [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }}) |
| 总览 | [Agent Skill 开发学习路线总览]({{ '/posts/agent-skills-roadmap/' | relative_url }}) |
| 导航页 | [Agent Skill 系列]({{ '/agent-skills/' | relative_url }}) |

## 踩坑与最佳实践

**Skill 放错目录导致不发现**。先核对项目根与 rank 表。

**同名 Skill 互相遮蔽**。用更高优先级覆盖，或改名避免歧义。

**改了正文以为要重启**。正文不缓存，下一次调用即生效；目录变动由监视器处理。

**个人习惯塞进项目仓库**。只属于个人的放用户级。

**Skill 不进版本管理**。团队无法同步，改坏了也无法回滚。

## 小结

- 项目级（`.dsh/skills`）随仓库共享、优先级高，是团队规范的首选；个人习惯放用户级
- 同名按分层与 rank 裁决，项目级覆盖用户级
- 正文不缓存、改完下一次调用生效；目录增删由监视器处理
- Skill 与评估用例一起进 git，和项目约定同步审查

下一篇讲发布与团队共享时的安全与治理。

想深入的话，从这几个地方入手：

- [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})
- [发布与团队共享]({{ '/posts/skill-distribution/' | relative_url }})
