---
title: 规则、技能与记忆
date: 2026-12-24 15:27:00 +0800
categories: [技术教程]
tags: [Vibe Coding, 规则, 记忆]
---

这是「Vibe Coding 教程系列」卷二第 2 篇。上一篇讲"给项目上下文"，这篇讲**信息的寿命与加载时机**：什么该每次都说、什么该按需加载、什么该沉淀成经验。

## 三层信息

| 层次 | 例子 | 特点 | 加载时机 |
| --- | --- | --- | --- |
| 规则（Rules） | 行为准则、项目约定、禁忌 | 稳定、简短 | 每次会话常驻 |
| 技能（Skills） | 写教程规范、发布流程、调试手册 | 任务型、较详细 | 命中任务时按需加载 |
| 记忆（Memory） | 纠错记录、项目事实、经验条目 | 累积、会过期 | 按场景检索 |

把三者混在一起，要么规则臃肿、要么技能找不到、要么经验没人用。分层是[ Agent 记忆系统]({{ '/posts/agent-memory-tutorial/' | relative_url }})的核心，也是 Vibe Coding 长期顺畅的前提。

## 规则：少而硬

规则回答"**永远要 / 永远不要**"：

```markdown
# SOUL.md（行为准则）
- 生成内容用通用占位符，不出现本机用户名
- 写完先提交，推送单独等指令

# AGENTS.md（项目约定）
- 文章统一 categories: [技术教程] + 主题标签
- 每篇提交前跑 jekyll build 与 htmlproofer
- 不修改主题 gem 内部文件
```

写规则的三条标准：

1. **可执行**："跑 htmlproofer" 可执行，"注意质量" 不可执行
2. **有边界**：写清适用范围，别一条规则管所有场景
3. **会复核**：项目变了就更新，过期规则比没规则更危险

**别把流程手册塞进常驻规则**。常驻内容越少，越不容易被忽略。

## 技能：按需加载的操作手册

Skill 是"做某类任务时该怎么做得更好"的打包说明（见[ Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})）。

适合做成 Skill 的场景：

- 写一篇符合本站风格的教程
- 发布一个插件并更新索引
- 排查构建失败
- 做代码审查

一个 Skill 的骨架：

```markdown
---
name: blog-post-style
description: 在本博客撰写技术教程时使用，规定 front matter、章节结构与占位符约定。
---

# 博客文章写作规范

## 适用时机
新建或修改 _posts/ 下的文章时使用。

## 结构
引言 → 核心概念 → 实战 → 踩坑与最佳实践 → 系列导航

## 硬性约定
- 中文，front matter 含 title/date/categories/tags
- 示例用通用占位符
- 提交前运行构建与 htmlproofer
```

**description 是路由**：写得清楚，AI 才会在正确任务时加载它。

## 记忆：把纠错变成能力

一次被纠正的经验，如果不记下来，下次大概率重犯。本站的 `.learnings/LEARNINGS.md` 用条目记录：

```markdown
## [LRN-20261223-001] 避免在生成内容中出现本机用户名

- **Category**: correction
- **First-Seen**: 2026-12-23
- **Status**: promoted

### 建议动作
用 yourusername 等占位符代替；该规则已提升到 SOUL.md。
```

记忆系统的四个动作（详见[ Agent 记忆系统]({{ '/posts/agent-memory-tutorial/' | relative_url }})）：

1. **写入**：被纠正、踩坑、发现项目事实时记
2. **组织**：带分类、来源、适用范围
3. **检索**：相关任务时按需取，不常驻
4. **遗忘/提升**：反复验证的规则提升为常驻；过期的归档

`Status: promoted` 很关键——一条经验被验证多次后，就该上升为规则，而不是永远躺在日志里靠运气检索到。

## 三者怎么配合

```text
SOUL.md（常驻行为底线）
   +
AGENTS.md（常驻项目约定）
   +
blog-post-style Skill（写文章时加载）
   +
.learnings/（遇到相关场景时检索）
   +
当前任务需求（本轮输入）
```

同一条信息**只放一层**：常驻规则里写了的，别在 Skill 里再抄一遍，避免两处不一致时互相打架。

## 常见反模式

| 反模式 | 后果 |
| --- | --- |
| 什么都塞进常驻规则 | 上下文臃肿，规则被忽略 |
| 技能描述含糊 | 永远不被触发 |
| 纠错不记录 | 同一个坑反复踩 |
| 经验日志只增不删 | 过期信息误导 |
| 规则与记忆冲突 | 行为飘忽不定 |
| 密钥写入记忆 | 安全风险 |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [给 AI 准备项目上下文]({{ '/posts/vibe-coding-context/' | relative_url }}) |
| 卷二 · 本篇 | 规则、技能与记忆 |
| 卷二 · 后续 | [约束与边界]({{ '/posts/vibe-coding-boundaries/' | relative_url }}) · [交互模式选择]({{ '/posts/vibe-coding-modes/' | relative_url }}) |
| 相关 | [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }}) · [Agent 记忆系统]({{ '/posts/agent-memory-tutorial/' | relative_url }}) |
| 总览 | [Vibe Coding 学习路线总览]({{ '/posts/vibe-coding-roadmap/' | relative_url }}) |
| 导航页 | [Vibe Coding 系列]({{ '/vibe-coding/' | relative_url }}) |

## 踩坑与最佳实践

**常驻规则越写越长**。只留稳定且高频的，其余下沉到 Skill 或文档。

**被纠正后不沉淀**。每记一条纠错，就少一次重复沟通。

**记忆与规则重复**。同一条信息只放一层，冲突时明确优先级。

**不清理过期经验**。定期复核，过时即归档或撤销。

**Skill 描述写"帮我干活"**。写清适用场景与边界。

## 小结

- **规则**管"永远要/不要"，短而可执行、常驻
- **技能**管"某类任务怎么做"，描述清楚、按需加载
- **记忆**管"踩过的坑与项目事实"，带元数据、按需检索、定期复核
- 同一信息只放一层，验证过的经验提升为规则
- 分层让 AI 每次都带着恰到好处的约定，而不是被信息淹没

下一篇讲约束与边界：怎么给 AI 划出安全的活动范围。

想深入的话，从这几个地方入手：

- [Agent 记忆系统入门与实战]({{ '/posts/agent-memory-tutorial/' | relative_url }})
- [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})
- [DeepSeek Harness 入门与实战]({{ '/posts/deepseek-harness-tutorial/' | relative_url }})
