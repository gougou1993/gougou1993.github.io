---
title: 触发与路由设计
date: 2026-12-24 15:44:00 +0800
categories: [技术教程]
tags: [Agent Skills, 路由]
---

这是「Agent Skill 开发教程系列」卷二第 2 篇。一个 Skill 写得再好，如果**该用时没被加载、不该用时被乱加载**，就等于没用。触发设计决定成败。

## 触发的两条路径

1. **模型自动调用**：会话目录里只有 `name` 和 `description`，模型据此判断是否需要 `skill({ name })`
2. **用户显式调用**：从面向用户的命令目录里按名字触发

所以路由设计主要围绕 `description` 与调用策略展开（见[ SKILL.md 结构详解]({{ '/posts/skill-structure/' | relative_url }})）。

## description 的三段式

```markdown
description: 【做什么】在【什么场景】下使用，【边界/区别】。
```

例子：

```markdown
# 教程写作
description: 在本博客新建或修改 _posts/ 下的技术教程、系列总览或 DSH 插件介绍文章时使用，
             规定 front matter、章节结构、占位符约定与构建验证；不用于 README 或 _config.yml。

# 调试手册
description: 排查本博客 Jekyll 构建失败、htmlproofer 死链或 Actions 部署失败时使用，
             提供定位顺序与常见修复；不用于编写新文章。
```

三段齐全，模型既有正向命中依据，也有反向排除依据。

## 提高命中率的技巧

| 技巧 | 例子 |
| --- | --- |
| 用用户真实会说的词 | "写一篇教程""部署失败怎么办" |
| 点明文件与路径 | `_posts/`、`pages-deploy.yml` |
| 列典型任务动词 | 新建、修改、排查、发布 |
| 与相似 Skill 做区分 | "不用于修改导航页" |

**别堆关键词**：把二十个同义词塞进 description 反而稀释语义，选三五个高信号词。

## 防止误触发

误触发常见原因与对策：

| 症状 | 原因 | 对策 |
| --- | --- | --- |
| 改 README 也加载了写作 Skill | description 太宽 | 加"仅 `_posts/`"与"不用于 README" |
| 任何报错都加载调试 Skill | 没限定项目 | 点明"本博客 Jekyll/Actions" |
| 两个 Skill 总抢同一个任务 | 职责重叠 | 拆清边界或在描述里互相排除 |

也可以用显式调用策略收紧：

```yaml
---
name: dangerous-migration
description: 数据库迁移操作手册，包含不可逆步骤。
disable-model-invocation: true
user-invocable: true
---
```

设为仅用户可调用——模型不能自己加载，适合高风险或必须人工发起的流程。

## 同名冲突与优先级

[ Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})讲过 DSH 的本地扫描优先级：

| Rank | 来源 | 根目录 |
| --- | --- | --- |
| 100 | `project-dsh` | `<projectRoot>/.dsh/skills` |
| 200 | `project-agents` | `<projectRoot>/.agents/skills` |
| 300 | `custom` | 配置的自定义目录 |
| 400 | `user-dsh` | `<dshHome>/skills` |
| 500 | `user-agents` | `<agentsHome>/skills` |

**项目级同名 Skill 覆盖用户级**（数字越小越优先）。这使得团队可以随仓库统一规范，覆盖个人习惯。

排查"我改了 Skill 却没生效"时，先确认有没有更高优先级的同名文件在遮蔽它（卷三第 7 篇详讲）。

## whenToUse 与多技能协作

部分实现支持额外的 `whenToUse` 路由提示，可写更细的触发条件：

```yaml
---
name: blog-post-style
description: 在本博客撰写技术教程或插件介绍文章时使用。
whenToUse: 用户要求新建、改写或扩写 _posts/ 下的文章时；
           不涉及纯配置改动或 README 更新。
---
```

复杂任务可能需要多个 Skill 接力（例如"写教程"后"发布索引"），靠各自清晰的边界串行触发，而不是做一个"什么都能干"的巨型 Skill。

## 迭代 description

把触发当成可测试的行为（下一篇专讲）：

```text
正向用例：写一份 CSS 教程、把这篇文章改成系列总览、帮我写插件介绍
负向用例：改 README、改 _config.yml、修 Actions 报错
```

每次测试记录的命中/误命中，直接用来改 description 的措辞——**一次改一处**，才知道哪个词起了作用。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [组织 Skill 资源]({{ '/posts/skill-resources/' | relative_url }}) |
| 卷二 · 本篇 | 触发与路由设计 |
| 卷二 · 下一篇 | [测试与评估 Skill]({{ '/posts/skill-evaluation/' | relative_url }}) |
| 概念基础 | [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }}) |
| 总览 | [Agent Skill 开发学习路线总览]({{ '/posts/agent-skills-roadmap/' | relative_url }}) |
| 导航页 | [Agent Skill 系列]({{ '/agent-skills/' | relative_url }}) |

## 踩坑与最佳实践

**description 写成标题摘要**。写清场景与边界，不写泛泛主题。

**堆一堆同义词**。选高信号词，别稀释语义。

**不写反向排除**。相似的 Skill 容易互相抢任务。

**高风险流程允许模型自动加载**。用 `disable-model-invocation: true` 保留人工发起。

**改了 Skill 不生效就反复重写**。先查同名优先级。

## 小结

- 触发靠 `name` + `description` 的语义路由，descriptions 用"做什么 + 何时用 + 何时别用"三段式
- 用真实用户措辞与文件路径提高命中率，用反向排除降低误触发
- 高风险流程设 `disable-model-invocation: true`，仅用户显式调用
- 同名冲突按 rank 裁决，项目级覆盖用户级
- 把触发当可测试行为，一次改一个变量

下一篇讲怎么系统测试与评估 Skill。

想深入的话，从这几个地方入手：

- [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})
- [Agent 评估（Evals）入门与实战]({{ '/posts/agent-evals-tutorial/' | relative_url }})
