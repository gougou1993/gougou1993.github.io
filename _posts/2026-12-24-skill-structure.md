---
title: SKILL.md 结构详解
date: 2026-12-24 15:44:00 +0800
categories: [技术教程]
tags: [Agent Skills, SKILL.md]
---

这是「Agent Skill 开发教程系列」卷一第 2 篇。上一篇写出了一个能跑的 Skill，这篇把 `SKILL.md` 的每一部分拆开，讲清怎么写得既准确又省上下文。

## 整体结构

```markdown
---
name: kebab-case-name
description: 路由描述，决定会不会被加载
disable-model-invocation: false   # 可选，默认允许模型调用
user-invocable: true              # 可选，默认允许用户调用
---

# 标题

## 适用时机
什么时候该用、什么时候别用

## 核心步骤 / 规则
可执行、无歧义的指令

## 验证方式
怎么算做对了

## 参考资源（可选）
指向 references/、scripts/、assets/
```

[Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})讲过：目录里通常只暴露 `name` 和 `description`，**正文只在命中后由 `skill()` 加载**。所以这两块的设计目标完全不同。

## frontmatter 字段

| 字段 | 作用 | 写法要点 |
| --- | --- | --- |
| `name` | 唯一标识 | kebab-case，与文件名/目录名一致 |
| `description` | 路由描述 | 说清"做什么 + 何时用 + 与相似 skill 的区别" |
| `whenToUse` | 可选补充路由提示 | 部分实现支持 |
| `disable-model-invocation` | 禁止模型自动调用 | 仅用户显式触发时用（如危险操作手册） |
| `user-invocable` | 是否出现在用户命令目录 | 设为 `false` 则仅模型可用 |

调用策略可以组合出四种：模型与用户皆可用（默认）、仅模型、仅用户、仅内部受信调用方。

### description 是路由，不是摘要

```markdown
# ❌ 摘要式：模型不知道何时该加载
description: 博客文章写作相关的说明。

# ✅ 路由式：任务类型、场景、边界都清楚
description: 在本博客新建或修改 _posts/ 下的技术教程、系列总览或 DSH 插件介绍文章时使用，
             规定 front matter、章节结构、占位符约定与构建验证；不用于修改 README 或 _config.yml。
```

好 description 回答三个问题：**做什么、什么时候用、什么时候别用**。既提高命中率，也减少误触发。

## 正文：写给执行者的操作手册

### 适用时机

开头用两三行明确边界，避免 Skill 被用在不该用的场景：

```markdown
## 适用时机
- 用：新建或修改 `_posts/` 下的文章
- 不用：改 README、`_config.yml`、导航页（那些有自己的约定）
```

### 规则要可执行

```markdown
# ❌ 空泛
写得专业一点，结构清晰。

# ✅ 可执行
- 每篇以「引言 → 核心概念 → 实战 → 踩坑 → 小结」组织
- 示例路径用 yourusername 等占位符
- 代码块后配一句说明
```

检验标准：**换一个没见过项目的执行者，照着这段能不能做对？**

### 给一个正面样例

正文里放一个最小正确样例，比五段文字描述更有效（少样本原则）。但别把整篇长文贴进正文——那会让 Skill 臃肿；样例放 `references/` 并在正文引用路径。

### 验证方式

写清"做完怎么确认"：

```markdown
## 验证
1. JEKYLL_ENV=production bundle exec jekyll build 无报错
2. bundle exec htmlproofer _site --disable-external 无失败
3. 全文无本机用户名与未来日期
```

这让 Agent 能自我闭环（见[迭代循环]({{ '/posts/vibe-coding-iteration/' | relative_url }})），不必等人肉转述。

## 渐进式披露：把正文写薄

上下文是稀缺资源。Skill 的正文应**薄而准**，详细资料按需解析：

```text
SKILL.md          核心规则 + 路由（常驻于目录，命中后加载）
references/       风格样例、字段参考、检查清单（显式引用时才读）
scripts/          可复用脚本（执行时才用）
assets/           模板与图片资源
```

正文里写：

```markdown
完整字段参考见 `references/frontmatter.md`；
需要生成新文章骨架时执行 `scripts/new_post.py`。
```

目录与工具只**按需解析显式引用的资源**，不会预先枚举整个目录。卷二第 3 篇展开这套组织方式。

## 长度与可维护性

| 信号 | 问题 | 调整 |
| --- | --- | --- |
| 正文超过几百行 | 命中即占大量上下文 | 拆到 `references/` |
| 规则与 `SOUL.md` 重复 | 两处易不一致 | 常驻规则只留一份 |
| 每次都要临时补一句 | 遗漏了稳定约束 | 补进正文并验证 |
| 描述越写越长 | 路由失焦 | 收紧到核心场景 |

**同一条信息只放一层**：常驻规则里写了的，Skill 里用链接引用而非复制。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [从零写第一个 Agent Skill]({{ '/posts/skill-first/' | relative_url }}) |
| 卷一 · 本篇 | SKILL.md 结构详解 |
| 卷二 · 下一篇 | [组织 Skill 资源]({{ '/posts/skill-resources/' | relative_url }}) |
| 概念基础 | [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }}) |
| 总览 | [Agent Skill 开发学习路线总览]({{ '/posts/agent-skills-roadmap/' | relative_url }}) |
| 导航页 | [Agent Skill 系列]({{ '/agent-skills/' | relative_url }}) |

## 踩坑与最佳实践

**description 写成摘要**。写路由：做什么、何时用、何时别用。

**正文塞满长篇参考**。移到 `references/`，按需加载。

**规则全是形容词**。换成输入输出与可核实的约束。

**不写验证方式**。加"跑什么命令、看什么结果"。

**与常驻规则重复抄写**。同一信息只放一层。

## 小结

- `SKILL.md` 分两半：**frontmatter 负责路由，正文负责执行**
- description 说清"做什么 + 何时用 + 何时别用"，比写摘要重要得多
- 正文写可执行规则、适用边界、最小样例与验证方式
- 用渐进式披露把正文写薄，长资料外置到 `references/`
- 同一条约定只放一层，避免与常驻规则冲突

下一篇讲资源怎么组织与按需引用。

想深入的话，从这几个地方入手：

- [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})
- [上下文工程入门与实战]({{ '/posts/context-engineering-tutorial/' | relative_url }})
