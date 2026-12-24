---
title: 从零写第一个 Agent Skill
date: 2026-12-24 15:44:00 +0800
categories: [技术教程]
tags: [Agent Skills, 实战]
---

这是「Agent Skill 开发教程系列」卷一第 1 篇。不谈原理，直接动手：给本站写一个 `blog-post-style` Skill，让 Agent 写新教程时自动遵守既定风格。

机制背景（目录、优先级、会话目录）见[ Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})，本篇只管写出来、跑起来。

## 第 1 步：选一个真实且重复的痛点

本站每写一篇教程都要重复强调：front matter 格式、章节结构、代码块风格、占位符约定、系列导航、构建验证。这些规则适合固化成 Skill——**稳定、任务型、每次都要用**。

不适合做 Skill 的：一次性的临时要求、需要实时数据的信息、只有一句话的禁忌（那该进常驻规则）。

## 第 2 步：建目录

```text
.dsh/skills/blog-post-style/SKILL.md
```

- 名称 `blog-post-style` 必须是 kebab-case
- 放在项目根 `.dsh/skills/` 下，属于项目级 Skill，随仓库版本管理
- 也可以平铺成 `.dsh/skills/blog-post-style.md`，目录包形式更便于放资源文件（卷二第 3 篇）

## 第 3 步：写 SKILL.md

````markdown
---
name: blog-post-style
description: 在本博客撰写技术教程或 DSH 插件介绍文章时使用，规定 front matter、章节结构、代码块风格与占位符约定。
---

# 博客文章写作规范

## 适用时机
新建或修改 `_posts/` 下的文章时使用本技能。

## Front matter
```yaml
---
title: 清晰的中文标题
date: YYYY-MM-DD HH:MM:00 +0800   # 必须早于当前时间
categories: [技术教程]             # 或 [DSH插件]
tags: [主题, 相关技术]
---
```

## 正文结构（教程类）
1. 引言：解决什么痛点，与已有文章的关系
2. 核心概念：表格或纯文本流程图
3. 实战：优先用本站真实配置举例
4. 命令速查表
5. 踩坑与最佳实践
6. 小结与学习资源

## 硬性约定
- 中文撰写，代码块配一句说明
- 示例路径与用户名一律用通用占位符，不出现本机用户名
- 展示 Liquid 或 Actions 表达式时用 `raw` 保护
- 嵌套代码块用四反引号，避免提前闭合
- 末尾加「系列导航」块
- 写完后运行 `JEKYLL_ENV=production bundle exec jekyll build` 与 `htmlproofer`
````

注意外层用四反引号：因为正文里要展示三反引号的代码块，外层必须更长才不会提前闭合（这本身也是本站踩过的坑）。

## 第 4 步：验证触发

新建对话，说：

```text
写一篇「X 工具入门与实战」的教程
```

观察 Agent 是否加载了 `blog-post-style`：如果输出符合 front matter 格式、章节结构、占位符约定与系列导航，说明 description 路由成功。

再试一个不该触发的场景：

```text
帮我改一下 README 里的安装命令
```

如果 Agent 也套用了教程结构，说明 description 太宽，需要收紧（卷二第 4 篇专讲）。

## 第 5 步：迭代

把实际输出里不符合预期的地方补进正文，或调整 description 的路由措辞：

- **内容没遵守** → 正文规则不够具体，补例子或明确约束
- **该触发没触发** → description 缺少任务关键词
- **不该触发却触发** → description 范围过宽，加限定条件
- **太长导致上下文吃紧** → 把详细参考移到 `references/` 按需加载（卷二第 3 篇）

## 一个最小可用 Skill 的检查清单

```markdown
- [ ] 名称 kebab-case，与文件名一致
- [ ] description 说清"做什么 + 什么时候用"
- [ ] 正文有明确触发时机与可执行规则
- [ ] 有验证方式（怎么算做对了）
- [ ] 不含密钥、隐私或本机特定路径
- [ ] 触发测试：该命中的命中，不该命中的不命中
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 本篇 | 从零写第一个 Agent Skill |
| 卷一 · 下一篇 | [SKILL.md 结构详解]({{ '/posts/skill-structure/' | relative_url }}) |
| 概念基础 | [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }}) |
| 总览 | [Agent Skill 开发学习路线总览]({{ '/posts/agent-skills-roadmap/' | relative_url }}) |
| 导航页 | [Agent Skill 系列]({{ '/agent-skills/' | relative_url }}) |

## 踩坑与最佳实践

**description 写得含糊**。"帮助写东西"永远不会准确触发，写清任务类型与场景。

**正文塞进所有细节**。保持精炼，详细资料外置按需加载。

**用四反引号包展示三反引号的示例**。外层不更长会提前闭合。

**不放验证方式**。加一句"写完跑什么命令"，让 Agent 能自证。

**把密钥或本机绝对路径写进 Skill**。会随仓库分发，严格禁止。

## 小结

从零写 Skill 的五步：**选痛点 → 建目录 → 写 SKILL.md → 验证触发 → 迭代**。

最小可用 Skill 只需要一段准确的 description 和一份可执行的正文。先跑通，再按真实反馈逐步加资源与约束。

下一篇把 `SKILL.md` 的每个部分拆开细讲。

想深入的话，从这几个地方入手：

- [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})
- [SKILL.md 结构详解]({{ '/posts/skill-structure/' | relative_url }})
