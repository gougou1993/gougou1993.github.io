---
title: 给 AI 准备项目上下文
date: 2026-12-24 15:27:00 +0800
categories: [技术教程]
tags: [Vibe Coding, 上下文]
---

这是「Vibe Coding 教程系列」卷二第 1 篇。AI 生成"不合项目规矩"的代码，多数不是模型不行，而是**没给它足够的上下文**。给它看什么、不给它看什么，是 Vibe Coding 里最值钱的技能之一。

## 上下文不是越多越好

[上下文工程]({{ '/posts/context-engineering-tutorial/' | relative_url }})讲过注意力预算：窗口装得下不等于用得好。给 AI 准备项目上下文的原则是**精准且分层**：

```text
常驻：项目约定、技术栈、禁忌（少量、稳定）
按需：相关文件、示例、数据、接口定义
临时：当前任务、报错、验收标准
```

把整个仓库一股脑塞进去，既烧 token，又把关键约定淹没在噪音里。

## 项目级上下文文件

常见约定文件（按工具支持选用）：

| 文件 | 放什么 | 加载方式 |
| --- | --- | --- |
| `AGENTS.md` | 项目工作流、构建与测试命令、目录约定 | 进入项目时常驻 |
| `SOUL.md` / `CLAUDE.md` | 行为准则、语气与禁忌 | 会话常驻 |
| `README.md` | 项目是什么、怎么跑 | 需要时读 |
| `docs/adr/` | 关键架构决策与取舍 | 涉及相关改动时读 |
| `.learnings/` | 纠错与经验条目 | 按场景检索 |

本站实际使用 `SOUL.md`（行为准则）、`.learnings/LEARNINGS.md`（经验条目）与 `docs/superpowers/specs/`（设计文档）——[ DeepSeek Harness 教程]({{ '/posts/deepseek-harness-tutorial/' | relative_url }})与[ Agent 记忆系统]({{ '/posts/agent-memory-tutorial/' | relative_url }})里有详细拆解。

### 一份好 AGENTS.md 的样子

```markdown
# 项目约定

## 技术栈
- Jekyll 4.4 + Chirpy 7.6，Ruby 3.4
- 文章在 _posts/，导航页在 _tabs/

## 常用命令
- 本地验证：JEKYLL_ENV=production bundle exec jekyll build
- 链接检查：bundle exec htmlproofer _site --disable-external

## 约定
- 中文撰写；front matter 含 title/date/categories/tags
- 示例路径用通用占位符，不出现本机用户名
- 写完先提交，推送单独等指令
- 每篇末尾加「系列导航」块

## 禁忌
- 不修改主题 gem 内部文件
- 不用未来日期（Jekyll 会跳过）
```

短、具体、可执行。**别写成百科全书**，常驻规则越短越容易被遵守。

## 示例优先于描述

想让 AI 写出符合风格的产出，给一个现成样例比写三段形容词更有效：

```text
仿照 _posts/2026-12-24-html-basics.md 的结构和风格，
写一篇关于 CSS 盒模型的教程：
- 沿用相同的 front matter 格式
- 保留「系列导航」和「踩坑与最佳实践」小节
- 代码块配同样风格的说明
```

[少样本提示]({{ '/posts/prompt-engineering-tutorial/' | relative_url }})在这里直接落地：**让项目里已有的好文件当模板**。

## 目录结构与路径约定

```text
src/          # 源码
tests/        # 测试，与源码结构对应
docs/         # 设计与决策文档
```

在规则里写清"新文件放哪、命名怎么起"，AI 就不会把测试塞进源码目录或造出第四种命名风格。

必要时给一张小地图：

```text
_posts/      文章（YYYY-MM-DD-slug.md）
_tabs/       侧栏导航页
_config.yml  站点配置
.github/workflows/pages-deploy.yml  部署流程
```

## 接口契约与类型信息

AI 改一个模块时，最需要的是它依赖的接口：

- 函数签名、类型定义、`package.json` / `pyproject.toml`
- 数据库 schema、API 文档
- 调用方示例

**给接口，别给整份实现**：契约足够让 AI 正确接入，实现细节留给按需读取。

## 哪些上下文不该给

| 不该给 | 原因 |
| --- | --- |
| 密钥、token、隐私数据 | 泄露风险 |
| 整个仓库与历史日志 | 稀释注意力、成本高 |
| 无关的旧对话 | 增加干扰 |
| 过期的文档 | 误导比缺失更糟 |

定期清理会话、开新对话，也是上下文管理的一部分（见[ Agent 记忆系统]({{ '/posts/agent-memory-tutorial/' | relative_url }})里的会话交接摘要）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 本篇 | 给 AI 准备项目上下文 |
| 卷二 · 后续 | [规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }}) · [约束与边界]({{ '/posts/vibe-coding-boundaries/' | relative_url }}) |
| 卷一 · 前篇 | [迭代循环]({{ '/posts/vibe-coding-iteration/' | relative_url }}) |
| 相关 | [上下文工程入门与实战]({{ '/posts/context-engineering-tutorial/' | relative_url }}) |
| 总览 | [Vibe Coding 学习路线总览]({{ '/posts/vibe-coding-roadmap/' | relative_url }}) |
| 导航页 | [Vibe Coding 系列]({{ '/vibe-coding/' | relative_url }}) |

## 踩坑与最佳实践

**每次对话从头解释项目约定**。写进 `AGENTS.md` 常驻，一次搞定。

**把整个代码库塞进上下文**。按需给相关文件与接口契约。

**只用形容词描述风格**。给一个现成样例文件。

**规则文件写得过长**。常驻规则保持短小可执行，细节放按需文档。

**上下文里放密钥**。严格隔离，只给必要的非敏感信息。

**文档过期不清理**。过期约定会持续误导，定期复核。

## 小结

给 AI 准备上下文的核心是**分层与精准**：

- 常驻少量项目约定（`AGENTS.md` 等），按需加载相关文件与接口契约
- 用现成样例文件代替风格形容词
- 写清目录结构与命令，让 AI 不用猜
- 密钥、全仓库、过期文档不进上下文
- 上下文工程是底层原理，这里是可落地的项目做法

下一篇讲规则、技能与记忆：怎么把稳定约定与积累经验分层管理。

想深入的话，从这几个地方入手：

- [上下文工程入门与实战]({{ '/posts/context-engineering-tutorial/' | relative_url }})
- [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})
- [Agent 记忆系统入门与实战]({{ '/posts/agent-memory-tutorial/' | relative_url }})
