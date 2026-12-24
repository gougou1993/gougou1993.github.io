---
title: Vibe Coding 学习路线总览
date: 2026-12-24 15:27:00 +0800
categories: [技术教程]
tags: [Vibe Coding, 学习路线]
---

这是「Vibe Coding 教程系列」的总入口。博客之前已经写了 [AI 工程系列]({{ '/posts/llm-tutorial/' | relative_url }})（模型、提示词、上下文、工具、Harness、Evals）与 [软件工程系列]({{ '/se/' | relative_url }})（设计、测试、审查、CI/CD、重构）。这套系列把两者合起来，讲一件更日常的事：**怎么和 AI 一起把软件写出来、写对、写稳**。

## 什么是 Vibe Coding

Vibe Coding 指**用自然语言表达意图，让 AI 生成与修改代码，人负责描述目标、验证结果和把关质量**的开发方式。

它和相邻概念的区别：

| 方式 | 人做什么 | AI 做什么 |
| --- | --- | --- |
| 传统编码 | 逐行写代码 | 不参与 |
| 自动补全 | 写代码，AI 补片段 | 补当前行/函数 |
| Vibe Coding | 描述意图、运行验证、审查取舍 | 生成与修改大段代码、跑命令、调工具 |
| 低代码 | 拖组件配流程 | 不参与 |

需要澄清一个常见误解：**Vibe Coding 不等于"不用懂代码"**。你不一定每次亲手写实现，但必须能判断结果对不对、哪里危险、该不该合并。AI 把"写"的成本压低了，"判断与验证"的价值反而更高。

## 在已有体系里的位置

```text
AI 工程系列（底层组件）
  + 软件工程系列（工程底线）
        ↓
    Vibe Coding（日常工作流）
```

- [提示词工程]({{ '/posts/prompt-engineering-tutorial/' | relative_url }})讲怎么把话说清楚
- [上下文工程]({{ '/posts/context-engineering-tutorial/' | relative_url }})讲给 AI 看什么
- [Agent Tools]({{ '/posts/agent-tools-tutorial/' | relative_url }})与 [Harness 工程]({{ '/posts/harness-engineering-tutorial/' | relative_url }})讲工具与执行环境
- [代码审查]({{ '/posts/se-code-review/' | relative_url }})与 [质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})讲怎么兜底

本系列**不重复这些底层内容**，只讲怎么把它们编排成一套可重复的开发节奏。

## 学习路线

```text
卷一 · 入门与工作流：是什么 → 第一个项目 → 需求拆解 → 迭代循环
        ↓
卷二 · 上下文与约束：项目上下文 → 规则/技能/记忆 → 约束边界 → 交互模式
        ↓
卷三 · 质量与真实项目：审查 AI 代码 → 测试与 CI 兜底 → 适用边界 → 本站复盘
```

## 篇目导航

侧栏 [Vibe Coding 系列]({{ '/vibe-coding/' | relative_url }}) 有完整目录。

### 卷一 · 入门与工作流

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [Vibe Coding 入门：用自然语言写代码意味着什么]({{ '/posts/vibe-coding-intro/' | relative_url }}) | 已发布 |
| 2 | [第一个 Vibe Coding 项目：从想法到可运行]({{ '/posts/vibe-coding-first-project/' | relative_url }}) | 已发布 |
| 3 | [需求表达与任务拆解]({{ '/posts/vibe-coding-requirements/' | relative_url }}) | 已发布 |
| 4 | [迭代循环：生成、运行、反馈、修正]({{ '/posts/vibe-coding-iteration/' | relative_url }}) | 已发布 |

### 卷二 · 上下文与约束

5. [给 AI 准备项目上下文]({{ '/posts/vibe-coding-context/' | relative_url }})
6. [规则、技能与记忆]({{ '/posts/vibe-coding-rules/' | relative_url }})
7. [约束与边界]({{ '/posts/vibe-coding-boundaries/' | relative_url }})
8. [交互模式选择]({{ '/posts/vibe-coding-modes/' | relative_url }})

### 卷三 · 质量与真实项目

9. [审查 AI 写的代码]({{ '/posts/vibe-coding-review/' | relative_url }})
10. [测试与 CI 兜底]({{ '/posts/vibe-coding-quality-gates/' | relative_url }})
11. [什么时候不该 Vibe Coding]({{ '/posts/vibe-coding-limits/' | relative_url }})
12. [实战复盘：用 Vibe Coding 维护这个博客]({{ '/posts/vibe-coding-journey/' | relative_url }})

## 怎么读

- **想马上上手**：读卷一，照着第 2 篇走一遍完整流程
- **项目里用得别扭**：读卷二，多半是上下文或约束没给够
- **担心质量与风险**：读卷三，把审查与自动化兜底建起来
- **每篇都能对照本站**：139 篇文章、设计文档、构建检查、提交与经验沉淀都是真实素材

## 小结

Vibe Coding 的核心不是"让 AI 替你写"，而是**把人的精力从逐行实现移到目标定义、上下文准备、结果验证与质量把关**。

想马上开始，从[第一篇]({{ '/posts/vibe-coding-intro/' | relative_url }})读起。

> 一句提醒：AI 能提高写代码的吞吐，但不会替你承担判断的责任。放得快，更要收得住。
