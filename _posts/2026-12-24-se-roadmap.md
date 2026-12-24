---
title: 软件工程学习路线总览
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, 学习路线]
---

这是「软件工程教程系列」的总入口。博客之前已经写了大量工具与语言教程——[Git]({{ '/posts/git-tutorial/' | relative_url }})、[GitHub Actions]({{ '/posts/github-actions-tutorial/' | relative_url }})、[JavaScript 测试]({{ '/posts/javascript-testing/' | relative_url }})、[Python 测试]({{ '/posts/python-pytest/' | relative_url }})、[Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }}) 等。但"怎么把这些工具组织成可靠的工程实践"，一直没系统讲过。

这套系列补的就是这一层：从写代码到交付软件的方法论。

## 工程与编程的区别

编程解决"这个功能怎么实现"；软件工程还要回答：

- 怎么让十个人改同一个仓库不互相踩踏
- 怎么在改一处代码时知道有没有弄坏别处
- 怎么让半年后的自己（或新人）看懂当初为什么这么设计
- 怎么把代码稳定、可回滚地送到用户面前
- 怎么在需求变化、技术债累积时还能持续迭代

**软件工程关注的不只是代码，而是代码在整个生命周期里的可维护性、可靠性与交付效率。**

## 学习路线

```text
卷一 · 工程基础：工程观 → 版本控制策略 → 代码质量 → 技术文档
        ↓
卷二 · 设计与架构：设计原则 → 设计模式 → 架构风格 → API 设计 → 数据建模
        ↓
卷三 · 质量与验证：测试策略 → 可测性设计 → 集成/E2E → 代码审查 → 质量门禁
        ↓
卷四 · 交付与运维：CI/CD → 部署与回滚 → 可观测性 → 重构与技术债
```

## 篇目导航

侧栏 [软件工程系列]({{ '/se/' | relative_url }}) 有完整目录。

### 卷一 · 工程基础

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [软件工程入门：从写代码到交付软件]({{ '/posts/se-introduction/' | relative_url }}) | 已发布 |
| 2 | [版本控制策略：分支、提交与合并]({{ '/posts/se-version-control/' | relative_url }}) | 已发布 |
| 3 | [代码质量与可读性]({{ '/posts/se-code-quality/' | relative_url }}) | 已发布 |
| 4 | [技术文档与决策记录]({{ '/posts/se-documentation/' | relative_url }}) | 已发布 |

### 卷二 · 设计与架构

5. [设计原则：SOLID、KISS、DRY、YAGNI]({{ '/posts/se-design-principles/' | relative_url }})
6. [设计模式入门]({{ '/posts/se-design-patterns/' | relative_url }})
7. [架构风格：单体、分层、微服务、事件驱动]({{ '/posts/se-architecture-styles/' | relative_url }})
8. [API 设计：契约、错误与版本]({{ '/posts/se-api-design/' | relative_url }})
9. [数据建模与数据库设计基础]({{ '/posts/se-data-modeling/' | relative_url }})

### 卷三 · 质量与验证

10. [测试策略与测试金字塔]({{ '/posts/se-testing-strategy/' | relative_url }})
11. [可测性设计]({{ '/posts/se-testability/' | relative_url }})
12. [集成测试与端到端测试]({{ '/posts/se-integration-e2e/' | relative_url }})
13. [代码审查：清单、礼仪与自动化]({{ '/posts/se-code-review/' | relative_url }})
14. [静态分析与质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})

### 卷四 · 交付与运维

15. [CI/CD 流水线设计]({{ '/posts/se-cicd-pipeline/' | relative_url }})
16. [部署策略与回滚]({{ '/posts/se-deployment/' | relative_url }})
17. [可观测性：日志、指标与追踪]({{ '/posts/se-observability/' | relative_url }})
18. [重构、技术债与依赖安全]({{ '/posts/se-refactoring/' | relative_url }})

## 与已有文章的关系

本系列**不重复工具语法**——遇到具体命令与配置时链接到已有教程：

| 本篇系列讲 | 已有实战教程 |
| --- | --- |
| 版本控制策略 | [Git]({{ '/posts/git-tutorial/' | relative_url }})、[Git Worktree]({{ '/posts/git-worktree-tutorial/' | relative_url }})、[SSH]({{ '/posts/ssh-tutorial/' | relative_url }}) |
| 测试策略 | [Vitest]({{ '/posts/javascript-testing/' | relative_url }})、[pytest]({{ '/posts/python-pytest/' | relative_url }})、[Evals]({{ '/posts/agent-evals-tutorial/' | relative_url }}) |
| 质量门禁 | [JS 代码规范与 CI]({{ '/posts/javascript-quality-ci/' | relative_url }}) |
| CI/CD 流水线 | [GitHub Actions]({{ '/posts/github-actions-tutorial/' | relative_url }}) |
| 部署与发布 | [GitHub Pages]({{ '/posts/github-pages-tutorial/' | relative_url }})、[插件索引发布]({{ '/posts/publish-dsh-plugin-index/' | relative_url }}) |
| 安全与权限 | [DSH 插件安全]({{ '/posts/dsh-plugin-security/' | relative_url }}) |
| 调试与可观测 | [DSH 调试]({{ '/posts/dsh-debugging/' | relative_url }})、[CSS 性能调试]({{ '/posts/css-performance/' | relative_url }}) |

本站自己就是贯穿全系列的案例：100+ 次提交、一份 Actions 部署 workflow、构建与链接检查、`.learnings/` 经验沉淀、`SOUL.md` 约定——每一篇都能在本仓库找到对应的真实实践。

## 怎么读

- **按顺序读卷一与卷三**：建立工程观与质量意识
- **按角色查卷二与卷四**：做架构设计或交付部署时按需翻阅
- **对照自己的项目**：每读完一篇，拿手头项目套一遍清单，看哪条还缺

## 小结

工具会换，方法论更持久。这套系列想把散落的实践整理成一套可复用的判断框架：什么时候该加抽象、什么时候该写测试、怎么审代码、怎么安全地交付与回滚。

想马上开始，从[第一篇]({{ '/posts/se-introduction/' | relative_url }})读起。

> 软件工程里没有银弹。每条原则都有代价，每个实践都有适用边界——学会判断取舍，比记住规则更重要。
