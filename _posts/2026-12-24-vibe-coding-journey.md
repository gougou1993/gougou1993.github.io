---
title: 实战复盘：用 Vibe Coding 维护这个博客
date: 2026-12-24 15:27:00 +0800
categories: [技术教程]
tags: [Vibe Coding, 实战复盘]
---

这是「Vibe Coding 教程系列」卷三收官篇，也是整个系列的收官。本站从空仓库到 139 篇文章、多套完整教程体系，整个过程就是 Vibe Coding 的真实样本。这篇把前面十一篇的原则对照实际流程复盘一遍。

## 真实工作流

```text
1. 提出想法（"规划 X 教程系列"）
2. 先侦察现有文章，避免重复
3. 出方案：三种规模方向 → 用户选 B
4. 写设计文档（篇目、分类、约束、推进顺序）提交
5. 分批写文章：总览 + 各卷
6. 每批构建验证：jekyll build + htmlproofer
7. 提交；用户确认后推送
8. 等 Actions 部署，线上抽查
9. 约定与经验沉淀到 SOUL.md / .learnings/
```

对照本系列各篇的原则：

| 原则 | 本站实践 |
| --- | --- |
| 需求表达与任务拆解 | 先给 A/B/C 方案，确认后写设计文档，再分批推进 |
| 计划模式 | 每个系列都有独立的 `docs/superpowers/specs/` 设计文档 |
| 项目上下文 | `SOUL.md` 常驻约定，`.learnings/` 记录纠错 |
| 规则与记忆 | "不用本机用户名""先提交不自动推送"写入规则并长期遵守 |
| 约束与边界 | 只改 `_posts/` 与 `_tabs/`，不动主题 gem；日期早于当前时间 |
| 迭代循环 | 构建报错或 htmlproofer 报死链 → 修正 → 再验证 |
| 测试与 CI 兜底 | `jekyll build` + 632～1654 条内部链接检查 + Actions 部署 |
| 人工审查 | 每批核对标题、分类、链接与占位符，人工确认后才推送 |

## 一次真实的迭代

写教程时反复遇到一个技术坑：**Markdown 里展示 Liquid 或 GitHub Actions 的双花括号表达式，会被 Jekyll 当成真模板解析掉**。

处理过程正是标准循环：

1. **现象**：构建后检查渲染结果，发现示例表达式变成 `"_site$"` 或空值
2. **反馈**：明确"用 `raw` 包住代码块"这一约束
3. **修正**：后续每篇涉及模板语法时主动加 `raw`
4. **沉淀**：把"展示 Liquid 用 `raw`、嵌套代码块用四反引号"写进每篇系列设计文档的约束
5. **验证**：每批构建后抽查渲染结果与 `htmlproofer`

这就是[迭代循环]({{ '/posts/vibe-coding-iteration/' | relative_url }})和[规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }})在现实里的样子：**一次踩坑，变成长期约定**。

## 一次真实的边界控制

用户明确要求"后续非必要不要出现本机用户名称"。处理方式不是每次写文章时靠自觉：

1. 记一条 `correction` 到 `.learnings/LEARNINGS.md`，带来源与适用范围
2. 提升到 `SOUL.md` 成为 workspace 行为准则
3. 每次提交前用 `grep` 检查本机用户名是否泄漏（生成内容中一律用 `yourusername` 等占位符）

**从一次纠错到常驻规则 + 自动化核查**，正是[约束与边界]({{ '/posts/vibe-coding-boundaries/' | relative_url }})的落地。

## 质量兜底怎么起作用

每批文章提交前固定跑：

```bash
JEKYLL_ENV=production bundle exec jekyll build
bundle exec htmlproofer _site --disable-external \
  --ignore-urls "/^http:\/\/127\.0\.0\.1/,/^http:\/\/0\.0\.0\.0/,/^http:\/\/localhost/"
```

它实际拦住过：

- 指向不存在页面的链接（误把 `.md` 写进 `relative_url`）
- 未发布篇目的占位链接
- `docs/` 被 Jekyll exclude 导致的死链

**机器兜底拦住的，正是人最容易漏的重复劳动**（见[测试与 CI 兜底]({{ '/posts/vibe-coding-quality-gates/' | relative_url }})）。

## 这套流程的代价与取舍

诚实地说，它不是全自动化：

- 每次大批量写作前仍由人定方案、定篇目、定分类
- 每批产出都经过构建验证与人工抽查
- 推送这一步始终留给人确认

换来的是：**139 篇文章结构统一、零死链、零本机用户名、各系列互链完整**。速度来自 AI 批量产出，可靠来自规则、门禁与人工把关。

## 如果重来会怎么调整

| 当时做法 | 可改进 |
| --- | --- |
| 单篇写完再决定下一篇 | 系列设计文档提前定全篇目，已采用 |
| 反复手工检查占位符 | 把 grep 检查写进本地脚本或 CI，进一步自动化 |
| 文章字数与风格偶有波动 | 给每篇更明确的结构模板与样例文件 |
| 经验条目靠人工检索 | 条目化 + 标签化，便于按场景命中 |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [什么时候不该 Vibe Coding]({{ '/posts/vibe-coding-limits/' | relative_url }}) |
| 卷三 · 本篇 | 实战复盘：用 Vibe Coding 维护这个博客 |
| 总览 | [Vibe Coding 学习路线总览]({{ '/posts/vibe-coding-roadmap/' | relative_url }}) |
| 导航页 | [Vibe Coding 系列]({{ '/vibe-coding/' | relative_url }}) |

> 本篇是「Vibe Coding 教程系列」最后一期。三卷 12 篇从入门工作流、上下文与约束到质量与真实项目，完整闭环。

## 小结

本站的 Vibe Coding 实践可以浓缩成四句话：

1. **先定方案与边界**，再让 AI 批量产出
2. **踩坑即沉淀**：一次纠错变成常驻规则 + 自动化核查
3. **机器兜底**：构建、链接检查、部署门禁不可省
4. **人握方向盘**：目标、取舍、审查与推送始终归人

配合已完成的 [AI 工程系列]({{ '/posts/llm-tutorial/' | relative_url }})、[软件工程系列]({{ '/posts/se-roadmap/' | relative_url }})与语言教程，博客已形成从底层原理、工程方法到日常 AI 协作的完整知识体系。

想深入的话，从这几个地方入手：

- [Vibe Coding 学习路线总览]({{ '/posts/vibe-coding-roadmap/' | relative_url }})
- [DeepSeek Harness 入门与实战]({{ '/posts/deepseek-harness-tutorial/' | relative_url }})
- [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }})
