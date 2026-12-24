---
title: 测试与评估 Skill
date: 2026-12-24 15:44:00 +0800
categories: [技术教程]
tags: [Agent Skills, 评估, 测试]
---

这是「Agent Skill 开发教程系列」卷二第 3 篇。Skill 的效果不能靠"感觉挺好用"判断，要像评估 Agent 一样建用例、量命中与输出质量（见[ Agent 评估（Evals）]({{ '/posts/agent-evals-tutorial/' | relative_url }})）。

## 两个评估维度

| 维度 | 问什么 | 怎么测 |
| --- | --- | --- |
| 触发准确性 | 该加载时加载了吗？不该加载时没加载吗？ | 正向/负向提示词用例 |
| 输出质量 | 加载后按规范做到了吗？ | 确定性断言 + 检查清单 |

两个维度独立：触发对了但执行跑偏，或执行很好却总不被想起，都是不同问题。

## 建触发用例集

```yaml
cases:
  - id: positive-1
    prompt: "写一篇 CSS 盒模型入门教程"
    expect_load: blog-post-style
  - id: positive-2
    prompt: "把 _posts/ 下那篇 Git 教程扩成系列总览"
    expect_load: blog-post-style
  - id: negative-1
    prompt: "改一下 README 的安装步骤"
    expect_load: null
  - id: negative-2
    prompt: "排查 Actions 部署失败"
    expect_load: null   # 应触发调试 Skill，而非写作 Skill
```

覆盖四类：

1. **典型正向**：用户最常怎么说
2. **边缘正向**：间接表达、换说法
3. **相似负向**：看起来像但不该触发
4. **无关负向**：完全不搭边

指标：**命中率（Recall）** 与 **精确率（Precision）**。只追求命中率会让 Skill 见谁都加载，两者要一起看。

## 输出质量验证

加载后，检查产物是否满足 Skill 里的硬约束。优先用确定性断言：

```bash
# 本站文章的确定性检查示例
grep -q '^title:' _posts/new-post.md && echo "front matter OK"
grep -n '本机用户名' _posts/new-post.md || echo "no username leak"
JEKYLL_ENV=production bundle exec jekyll build
bundle exec htmlproofer _site --disable-external
```

把 Skill 正文里的"硬性约定"逐条变成可判定的检查——**写不进检查的约束，通常也没法可靠执行**。

主观维度（结构是否清晰、说明是否易懂）可用检查清单或模型裁判，但先让机器判完能判的。

## 回归：改一处，跑全量

每次改 `description` 或正文，重跑整套用例：

```text
改 description → 触发用例集 → 看命中/误命中变化
改正文规则    → 输出用例集 → 看断言是否仍通过
```

**一次只改一处**，否则指标变化说不清是哪个词或哪条规则起的效。这与[迭代循环]({{ '/posts/vibe-coding-iteration/' | relative_url }})和[软件工程回归测试]({{ '/posts/se-testing-strategy/' | relative_url }})是同一方法。

## 一个最小评估表

| 用例 | 期望触发 | 实际触发 | 输出断言 | 结论 |
| --- | --- | --- | --- | --- |
| 写 CSS 教程 | blog-post-style | blog-post-style | 通过 | ✅ |
| 扩写系列总览 | blog-post-style | blog-post-style | 通过 | ✅ |
| 改 README | 无 | blog-post-style | — | ❌ 误触发 |
| 排查部署失败 | 调试 Skill | 无 | — | ❌ 漏触发 |

两张 ❌ 指向不同修复：前者收紧 description 的反向排除，后者补调试 Skill 的触发词。

## 常见失败与修复

| 失败 | 根因 | 修复 |
| --- | --- | --- |
| 正向漏触发 | description 缺用户常用词 | 补具体任务措辞 |
| 负向误触发 | 范围过宽 | 加"不用于……"与文件限定 |
| 触发了但输出不合规 | 正文规则含糊 | 补具体例子与断言 |
| 输出时好时坏 | 规则太长被稀释 | 精简正文、外置资源 |
| 明明改了却没变化 | 同名高优先级遮蔽 | 检查 rank 与作用域 |

## 把评估自动化

- 触发用例集存成文件，随 Skill 一起版本管理
- 输出断言写成脚本，在 CI 或本地一键跑
- 新用例来自真实误触发与踩坑——**每次翻车补一条回归**

这把 Skill 从"凭感觉调提示词"变成可验证的工程资产。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [触发与路由设计]({{ '/posts/skill-triggering/' | relative_url }}) |
| 卷二 · 本篇 | 测试与评估 Skill |
| 卷二 · 下一篇 | [与规则、记忆、工具的边界]({{ '/posts/skill-boundaries/' | relative_url }}) |
| 总览 | [Agent Skill 开发学习路线总览]({{ '/posts/agent-skills-roadmap/' | relative_url }}) |
| 导航页 | [Agent Skill 系列]({{ '/agent-skills/' | relative_url }}) |

## 踩坑与最佳实践

**只测"能用"不测"会不会乱用"**。正负向用例都要有。

**只凭一次成功就定稿**。多组说法跑一遍再判断。

**改 description 同时改正文**。无法归因，一次改一处。

**约束不写成可判定检查**。机器判不了，执行就飘。

**用例不随 Skill 管理**。改完就忘，同类问题反复出现。

## 小结

- Skill 评估分两层：**触发准确性**（命中率 + 精确率）与**输出质量**（确定性断言优先）
- 触发用例覆盖典型正向、边缘正向、相似负向、无关负向
- 把正文硬约束转成可运行检查，主观维度用清单或裁判
- 一次只改一处、跑全量回归，翻车补用例
- 用例随 Skill 版本管理，才算真正的工程资产

下一篇划清 Skill 与规则、记忆、工具的边界。

想深入的话，从这几个地方入手：

- [Agent 评估（Evals）入门与实战]({{ '/posts/agent-evals-tutorial/' | relative_url }})
- [触发与路由设计]({{ '/posts/skill-triggering/' | relative_url }})
