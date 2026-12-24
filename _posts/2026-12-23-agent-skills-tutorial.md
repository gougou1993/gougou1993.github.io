---
title: Agent Skills 入门与实战
date: 2026-12-23 12:42:00 +0800
categories: [技术教程]
tags: [Agent Skills, Agent, LLM, AI]
---

前面几篇讲了提示词工程、上下文工程、RAG、MCP、Agent Tools、Harness 工程和 DeepSeek Harness。还有一块拼图没单独讲：**Agent Skills（技能）**。

如果你用过支持技能的 Agent 工具，大概见过这种体验：平时对话里干干净净，一旦要做某类特定任务，Agent 会自动加载一份对应的"操作手册"，然后按手册的规范来做。这份手册，就是 Skill。

本篇基于 DSH 安装版的 `docs/subsystems/skills.zh.md`（写作时版本 `0.3.0-rc.2`），讲清 Skill 是什么、怎么发现、怎么写，并给本站写一个真实可用的例子。

> 本篇是 [Agent Skill 开发教程系列]({{ '/agent-skills/' | relative_url }}) 的概念基础篇；动手设计、触发、评估与分发见[系列总览]({{ '/posts/agent-skills-roadmap/' | relative_url }})。

## Skill 是什么

Skill 是**按需加载的指令包**——一个 Markdown 文件，告诉 Agent"做某类任务时该怎么做得更好"。

它和相邻概念的区别：

| 概念 | 是什么 | 加载时机 |
| --- | --- | --- |
| 系统提示词 | 全程生效的基础规则 | 每次会话常驻 |
| Tool（工具） | 可执行的外部能力 | 定义常驻，调用按需 |
| Skill（技能） | 某类任务的详细操作手册 | 目录常驻，正文按需加载 |

关键在**渐进式披露（progressive disclosure）**：

```text
平时上下文里只有目录：
  skill-a: 做 X 事时使用
  skill-b: 做 Y 事时使用
       ↓ 任务命中，Agent 调用 skill({ name })
正文才被加载进上下文
```

为什么这么设计：把所有手册常驻会撑爆上下文、稀释注意力；完全不提供又会让 Agent 不知道规范。先给一份轻量目录，命中时再取正文，正好平衡。

这是上下文工程"按需选取"策略的一个典型落地。

## SKILL.md 格式

Skill 的名称必须是 kebab-case（`^[a-z0-9]+(?:-[a-z0-9]+)*$`）。本地发现支持两种形式：

```text
目录包：  <name>/SKILL.md
平铺文件：<name>.md
```

一个最小的 `SKILL.md`：

```markdown
---
name: blog-post-style
description: 写一篇技术教程或插件介绍文章时使用，涵盖 front matter、章节结构与占位符约定。
---

# 博客文章写作规范

## 结构
1. 引言：用一句话说清主题和适用场景
2. 核心概念：表格或对比
3. 实战：用本站真实配置举例
4. 踩坑与最佳实践
5. 小结：学习资源

## 约定
- 中文撰写，代码块配说明
- 示例路径用 yourusername 等通用占位符
- 开头带 YAML front matter：title、date、categories、tags
```

frontmatter 的关键字段：

| 字段 | 作用 |
| --- | --- |
| `name` | kebab-case 标识符，与文件名一致 |
| `description` | 路由描述，**决定 Agent 会不会加载它** |
| `disable-model-invocation` | 设为 `true` 则禁止模型调用；默认省略即允许模型调用 |
| `user-invocable` | 是否出现在面向用户的命令目录；默认省略即允许 |

两个调用控制字段是独立的，可以组合出四种策略：模型可调用、用户可调用、两者皆可、两者皆不可（只能由受信的内部调用方读取）。

> `description` 是整个 Skill 最关键的字段。目录里通常只暴露 `name` 和 `description`，正文不会预先给模型看到。描述写得含糊，技能就永远不会被触发。

## 发现与加载机制

### 本地扫描优先级

DSH 的本地提供方按 rank 顺序扫描这些根目录，数字越小优先级越高：

| Rank | 来源 | 根目录 |
| --- | --- | --- |
| 100 | `project-dsh` | `<projectRoot>/.dsh/skills` |
| 200 | `project-agents` | `<projectRoot>/.agents/skills` |
| 300 | `custom` | `Config.customSkillDirs` |
| 400 | `user-dsh` | `<dshHome>/skills` |
| 500 | `user-agents` | `<agentsHome>/skills` |
| 600 | `bundled` | 配置的内置 skill 目录 |

项目根目录是包含 `.git` 的最近祖先目录；找不到时用当前工作目录。

这意味着**项目级 skill 可以覆盖用户级和内置的同名 skill**——团队可以把规范随仓库一起提交，进到这个项目就自动生效。

### 分层注册表

`ctx.skills` 是"宿主层 + 按 scope 分层"的注册表：

- 全局插件落入全局层，agent preset 常驻挂载的插件落入对应 preset 的层
- 读取时合并全局层与观察 scope 的链，**最近层的同名条目直接胜出**
- 同一层内再按 rank、提供方顺序裁决

注册表复合本地、内嵌、远程等提供方；提供方的目录发现结果会缓存，但**完整正文不缓存**——每次 `get()` 都重新读取，所以改了 SKILL.md 正文，下一次调用立即生效。

### 会话目录与按需加载

会话目录与工具约定大致是：

1. 会话首次观察到可用 skill 时，注入一条持久的 `<system-reminder>` 目录，**只包含 name 和 description**
2. 每个模型步骤前对比当前目录与最新目录消息，有变化就更新
3. 模型判断需要时调用 `skill({ name })`，加载完整正文
4. 正文里的相对资源（脚本、参考资料）只在显式引用时才解析，不预先枚举整个目录

文件监视（Chokidar）会跟踪根目录的增删与变更，Agent 自身的文件写入也会让目录失效，所以新建或修改 skill 通常无需重启。

## 实战：给本站写一个 Skill

假设希望 Agent 在这个博客里写新文章时自动遵守既定风格。在项目根目录建：

```text
<projectRoot>/.dsh/skills/blog-post-style/SKILL.md
```

内容：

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
date: YYYY-MM-DD HH:MM:00 +0800   # 必须早于当前时间，否则 Jekyll 跳过
categories: [技术教程]             # 或 [DSH插件]
tags: [主题, 相关技术]
---
```

## 正文结构（教程类）
1. 引言：解决什么痛点，和已有哪些文章的关系
2. 核心概念：表格或纯文本流程图
3. 实战：优先用本站真实配置举例
4. 命令速查表
5. 踩坑与最佳实践
6. 小结与学习资源

## 硬性约定
- 中文撰写；代码块配一句说明
- 示例中的用户名、路径一律用 yourusername 等占位符
- 展示 Liquid 或 GitHub Actions 表达式时，用 `raw` 标签保护
- 嵌套代码块用四反引号，避免提前闭合
- 写完后运行 `bundle exec jekyll build` 与 `htmlproofer` 验证
````

放好后，会话目录里会出现 `blog-post-style` 及其描述。当请求"写一篇 X 教程"时，Agent 就会加载这份规范再动笔。

### 验证与覆盖

- 改了正文，下一次 `skill` 调用就能读到新内容（正文不缓存）
- 如果在 `<dshHome>/skills/` 也放了一个同名 `blog-post-style`，项目级（rank 100）会赢过用户级（rank 400）
- 如果只想让人手动调用、不让模型自动加载，在 frontmatter 加 `disable-model-invocation: true`；反之用 `user-invocable: false` 设为仅模型可用

> 把 skill 放在 `.dsh/skills/` 并随仓库提交，团队或另一台机器上打开同一项目就能自动获得同样的写作规范——这就是"项目级上下文"的价值。

## 它在体系里的位置

| 层次 | 解决什么 | 加载方式 |
| --- | --- | --- |
| 系统提示词 | 全程基础规则 | 常驻 |
| Skill | 某类任务的详细手册 | 目录常驻，正文按需 |
| RAG | 外部知识检索 | 检索后拼入 |
| MCP / Tools | 外部能力接入 | 定义常驻，调用按需 |

Skill 补的是"**稳定但不必全程常驻的流程规范**"这个空档：比系统提示词更具体，比对话历史更可控，比工具更偏"怎么做"而非"能做什么"。

在 Harness 视角下，Skill 是上下文工程"按需选取"策略的标准实现；在 DSH 里，它由 `ctx.skills` 注册表、`dsh-skill-filesystem` 提供方与 `skill` 工具三者协作完成。

## 设计最佳实践

**description 是路由，认真写**。说清"做什么、什么时候用、与其他 skill 的区别"。模型只靠它决定要不要加载。

**一个 skill 一件事**。别把写作规范、部署流程、代码审查塞进一个文件，拆成多个更容易被准确命中。

**正文精炼、可执行**。写具体规则和步骤，少写"要专业""要用心"这类空话。

**资源外置**。模板、脚本、参考文档放在 skill 目录下，正文里引用相对路径，按需加载，别把所有参考资料堆进正文。

**用项目级覆盖做团队规范**。放 `.dsh/skills/` 随仓库走；个人偏好放用户级目录。

**控制调用面**。不希望模型自动触发的流程（如危险操作手册）设 `disable-model-invocation: true`，只由用户显式调用。

## 踩坑与最佳实践

**命名不合规范**。必须是 kebab-case，且与 frontmatter 的 `name` 一致，否则候选会被判为无效定义。

**description 太泛**。"帮助处理文件"这种描述既容易误触发，也可能在真正需要时不被选中。

**同名冲突**。记住"最近层胜出、rank 小者优先"，排查时先看项目级目录有没有覆盖掉用户级的同名技能。

**目录噪音**。skill 装太多会让目录本身变长，定期清理不用的。

**别写敏感信息**。skill 正文会进入上下文，API key、密码绝不能写进去。

**注意执行宿主差异**。当工作区在远程或非本地执行宿主上时，项目级 skill 从那个宿主的文件系统读取，宿主安装的 skill 仍留在本地宿主——写跨平台共享的 skill 时注意路径不要写死。

**修改正文无需重启，但新增/删除目录靠监视器**。极少数情况下监视失败，可触发一次目录失效或重启会话。

## 小结

Agent Skill 的本质是**按需加载的指令包**：目录常驻、正文按需、资源显式引用，把"某类任务该怎么做"沉淀成可版本管理、可跨项目共享的文件。

它的三个关键点：

- **格式**：`SKILL.md` + kebab-case 命名 + 写好 `description`
- **优先级**：项目级（rank 100）> 用户级 > 内置；分层注册表中最近层胜出
- **加载**：目录注入 → 模型判断 → `skill({ name })` 取正文 → 按需解析资源

本站的 `.dsh/skills/blog-post-style` 例子，就是把这个机制落到真实工作流上——把反复强调的写作约定固化成一份文件，进到这个项目自动生效。

想深入的话，从这几个地方入手：

- DSH 安装版 `docs/subsystems/skills.zh.md`——注册表、优先级、会话目录的完整规范
- 本机 `dsh-doc` skill 与 `writing-skills` skill——关于编写与验证 skill 的实践
- 本站的 Harness 工程、DeepSeek Harness 教程——看 Skill 在整个框架中的位置

> 最好的练习方式是给自己的项目写一个 skill：把每天都要重复解释一遍的规范写进去，然后观察 Agent 在命中任务时是否自动加载、输出是否真的更一致。
