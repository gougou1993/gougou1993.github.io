---
title: 版本控制策略：分支、提交与合并
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, Git, 协作]
---

这是「软件工程教程系列」卷一第 2 篇。[Git 入门]({{ '/posts/git-tutorial/' | relative_url }})讲了命令，这篇讲**策略**：团队怎么分支、怎么提交、怎么合并、怎么发版。工具相同，策略不同，协作效率差很远。

## 为什么需要分支策略

没有策略时，所有人直接往 `main` 推，很快会出现：

- 有人推了没验证的代码，主干坏了，所有人被卡住
- 两个功能改同一个文件，合并冲突不断
- 线上要修 bug，却分不清哪次提交对应哪个版本

分支策略解决的是三个问题：**隔离未完成的工作、控制进入主干的质量、让任意时间点可追溯**。

## 常见分支模型

| 模型 | 结构 | 优点 | 缺点 | 适合 |
| --- | --- | --- | --- | --- |
| 主干开发（Trunk-Based） | 短期分支 → 频繁合 `main` | 合并简单、持续集成 | 需强测试与特性开关 | 持续部署团队 |
| GitHub Flow | `main` + 功能分支 + PR | 简单、PR 审查 | 多版本维护麻烦 | Web 应用、SaaS |
| Git Flow | `main` + `develop` + feature/release/hotfix | 版本管理清晰 | 分支多、流程重 | 有固定发版节奏的产品 |

**大多数团队从 GitHub Flow 起步就够**：

```text
main（随时可部署）
  ↑ PR + 审查 + CI
feature/xxx（短生命周期）
hotfix/xxx（从 main 拉，紧急修复）
```

本站用的就是最简形态：单 `main` 分支 + 直接提交 + push 触发 Actions 验证与部署（个人项目、无并发协作，不需要额外分支）。

### 分支的生命期越短越好

长期分支（活几天以上）的问题是：合回主干时差异巨大，冲突难解、审查困难。

建议：

- 一个分支只做一件事
- 尽早合并到主干，未完成部分用特性开关隐藏
- 合并前先同步主干，减少冲突

需要同时推进多个隔离任务时，[Git Worktree]({{ '/posts/git-worktree-tutorial/' | relative_url }})能让多个分支各有独立工作目录，不必反复 stash 切换。

## 提交信息规范

好的提交信息是**给未来的自己看的日志**：

```text
feat: add GoatCounter analytics
fix: prevent nil pointer when exporting CSV
docs: rewrite README with local dev notes
chore: lock dependencies for reproducible builds
```

约定（Conventional Commits 简化版）：

| 类型 | 含义 |
| --- | --- |
| `feat` | 新功能 |
| `fix` | 修复 |
| `docs` | 文档 |
| `refactor` | 重构（不改行为） |
| `test` | 测试 |
| `chore` | 构建/依赖/杂项 |

规则：

- 第一行简短（50 字内），说清"做了什么"，用祈使句
- 需要背景时，空一行后写正文说明"为什么"
- 破坏性变更显式标注
- 一次提交只做一件事，别把功能、重构、格式化混在一起

本站的 `git log --oneline` 就是这套规范的实际例子，回看时能一眼找到"什么时候加了什么"。

## Pull Request / Merge Request

PR 不只是"合并代码"，它是**协作与质量的关口**：

```text
1. 从主干拉分支，做一件事
2. 本地验证（构建、测试、lint）
3. 开 PR，说明改了什么、为什么、怎么验证
4. CI 自动跑检查
5. 他人审查 → 修改 → 合并
6. 删除已合并分支
```

### 好的 PR 描述

```markdown
## 做了什么
给文章页加 GoatCounter 浏览量显示。

## 为什么
之前只有统计，没有页面级阅读数；GoatCounter 已支持公开计数接口。

## 验证
- JEKYLL_ENV=production bundle exec jekyll build 通过
- htmlproofer 检查 300+ 内部链接无失败
- 本地文章页确认脚本已注入
```

小 PR 审查快、定位问题容易；一个 PR 改三千行，审查基本会流于形式。

## 合并方式

| 方式 | 历史 | 特点 |
| --- | --- | --- |
| Merge commit | 保留分支拓扑 | 信息完整，历史可能杂乱 |
| Squash merge | 压成一个提交 | 主干线性、干净，常见于 GitHub Flow |
| Rebase merge | 线性重放 | 历史清晰，但改写提交哈希，慎用于公共分支 |

个人项目与 GitHub Flow 团队常用 squash，让主干每个提交都能对应一个完整变更。

## 版本与发布

需要对外发布时，用语义化版本（SemVer）：

```text
MAJOR.MINOR.PATCH
1.2.3
```

- **MAJOR**：不兼容的 API 变更
- **MINOR**：向后兼容的新功能
- **PATCH**：向后兼容的修复

打标签对应版本：`git tag v1.2.3 && git push origin v1.2.3`，CI 可监听标签触发发布流程（见[发布插件与插件索引]({{ '/posts/publish-dsh-plugin-index/' | relative_url }})）。

## 常见反模式

| 反模式 | 问题 | 对策 |
| --- | --- | --- |
| 直接往受保护主干推 | 坏代码进主干 | 分支保护 + PR + CI |
| 长期分支不合并 | 合并地狱 | 短分支 + 频繁同步 |
| 提交信息全是 "update" | 无法追溯 | 规范类型前缀 |
| 一次提交混多种改动 | 难以回滚与审查 | 按逻辑拆分提交 |
| 强推覆写公共历史 | 协作者历史错乱 | 禁 push --force，必要时 --force-with-lease |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [软件工程入门]({{ '/posts/se-introduction/' | relative_url }}) |
| 卷一 · 本篇 | 版本控制策略：分支、提交与合并 |
| 卷一 · 后续 | [代码质量与可读性]({{ '/posts/se-code-quality/' | relative_url }}) · [技术文档]({{ '/posts/se-documentation/' | relative_url }}) |
| 工具教程 | [Git 入门与实战]({{ '/posts/git-tutorial/' | relative_url }}) · [Git Worktree]({{ '/posts/git-worktree-tutorial/' | relative_url }}) |
| 总览 | [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }}) |
| 导航页 | [软件工程系列]({{ '/se/' | relative_url }}) |

## 小结

版本控制策略的目标：**隔离未完成、控制主干质量、保证历史可追溯**。

- 小团队首选 GitHub Flow，主干随时可部署
- 分支短、一次一事、尽早合并
- 提交信息用 `type: description`，说清做了什么与为什么
- PR 配清晰描述 + CI 检查 + 人工审查，是协作质量关口
- 发布用 SemVer 与标签，避免强推覆写公共历史

下一篇谈代码本身：怎么写得让人看得懂、改得动。

想深入的话，从这几个地方入手：

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Trunk-Based Development](https://trunkbaseddevelopment.com/)
- [Git 入门与实战]({{ '/posts/git-tutorial/' | relative_url }})
