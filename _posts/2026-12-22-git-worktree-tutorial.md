---
title: Git Worktree 入门与实战
date: 2026-12-22 20:25:00 +0800
categories: [技术教程]
tags: [Git, Worktree, 版本控制]
---

上一篇讲了 Git 的基础。这篇讲一个很多人用过但没系统了解的功能——worktree。它解决的是一个很实际的痛点：**你正在做一件事，突然要切换到另一件事，又不想丢掉当前的状态。**

## 一个真实的痛点

想象这个场景：你正在写一篇新文章，改了一堆文件还没提交。这时发现线上有个紧急问题需要马上修。

没有 worktree 时，你只能：

1. `git stash` 把当前改动存起来
2. 切换到 `main` 修 bug、提交、推送
3. 再切回来 `git stash pop` 恢复改动

麻烦，而且 stash 多了容易乱。更糟的是，如果两边都需要跑构建或测试，来回切换会互相干扰。

Worktree 让你可以**同时拥有多个工作目录**，每个目录在自己的分支上，互不干扰。正在写的文章留在原地，新开一个目录修 bug，修完删掉目录即可。

## Worktree 是什么

一个 Git 仓库可以有多个工作树（worktree）。主工作区是默认那个，额外的 worktree 是**同一个仓库的其他检出目录**。

它们共享：

- 同一个 `.git` 目录（提交历史、对象、引用）
- 同一个远程仓库

它们各自独立：

- 自己的工作目录和文件
- 自己检出的分支
- 自己的暂存区和工作区状态

```
仓库目录/
├── .git/                    # 共享的 Git 数据
├── main 工作区/              # 主工作区，检出 main
│   └── 正在写的文章...
└── hotfix 工作区/            # 额外 worktree，检出 hotfix 分支
    └── 正在修的 bug...
```

### 和其他方案的区别

| 方案 | 作用 | 局限 |
| --- | --- | --- |
| `git stash` | 临时收起改动 | 只是一个栈，多了难管理；不能同时跑两个任务 |
| `git clone` | 复制一份完整仓库 | 重复下载历史，占空间；提交要推来推去 |
| `git branch` | 切换分支 | 同一时间只能在一个分支上，改动要 stash |
| `git worktree` | 多目录多分支并行 | 同一分支不能在两个 worktree 同时检出 |

Worktree 的核心优势：**不用 stash，不用切换，两个任务真正并行。**

## 快速上手

### 添加 worktree

```bash
# 从 main 新建一个 hotfix 分支，并放到 ../hotfix 目录
git worktree add ../hotfix -b hotfix main

# 如果分支已经存在，直接检出
git worktree add ../hotfix hotfix
```

`../hotfix` 是新目录的路径，通常放在仓库旁边的同级目录。`-b hotfix` 表示新建分支，`main` 是起点。

执行后，`../hotfix` 就是一个完整的工作目录，里面是 `hotfix` 分支的内容。

### 查看 worktree

```bash
git worktree list
```

本站目前的输出：

```text
/Users/yourusername/GitHub/gougou1993.github.io  b5ef83c [main]
```

如果加了 hotfix worktree，会多一行：

```text
/Users/yourusername/GitHub/gougou1993.github.io  b5ef83c [main]
/Users/yourusername/GitHub/hotfix               b5ef83c [hotfix]
```

### 在 worktree 里工作

进入新目录，像平常一样操作：

```bash
cd ../hotfix
# 修 bug、提交、推送
git add .
git commit -m "fix: patch login bug"
git push origin hotfix
```

主工作区完全不受影响——那边正在写的文章还在原位。

### 删除 worktree

```bash
# 删除 worktree（目录还在，只是解除关联）
git worktree remove ../hotfix

# 强制删除（有未提交改动时）
git worktree remove --force ../hotfix
```

> 删除 worktree 不会删除分支。想删分支要单独执行 `git branch -d hotfix`。

## 实战场景

### 场景一：紧急修复

这是 worktree 最典型的用途。

```bash
# 正在 main 上写文章，改了一堆没提交
# 突然要修紧急 bug

git worktree add ../hotfix -b hotfix main
cd ../hotfix
# 修复、测试、提交
git commit -am "fix: critical bug"
git push origin hotfix

# 回到主工作区，文章原封不动
cd -
git worktree remove ../hotfix
```

全程不用 stash，不用切换分支，两个任务互不干扰。

### 场景二：并行开发

同时做两件独立的事，比如改主题和写文章：

```bash
git worktree add ../theme-work -b theme-redesign main
git worktree add ../post-work -b new-post main
```

两个目录各自跑构建、跑测试，互不影响。做完了各自合并：

```bash
# 在主工作区
git merge theme-redesign
git merge new-post
```

> 本站是单分支工作流，平时用不到这个。但如果你在做一个需要同时推进多条线的项目，worktree 能让每条线都保持可运行状态。

### 场景三：代码审查

审查别人的 PR 时，用 worktree 拉下来单独看，不污染主工作区：

```bash
# 把远程 PR 分支拉到独立 worktree
git worktree add ../review-pr -b pr-123 origin/pr-123

cd ../review-pr
# 看代码、跑测试
# 审完删掉
cd -
git worktree remove ../review-pr
git branch -d pr-123
```

主工作区保持干净，审查过程产生的改动不会混进去。

## 结合本站的使用建议

本站目前是**单分支 + 单 worktree**：所有改动直接提交到 `main`，工作区只有一个。对于个人博客，这个模式够用，不需要 worktree。

但有一种情况值得用：

> 你正在写一篇新文章，改了一堆文件，突然想调整主题配置（比如改 `_config.yml` 的某个样式）。两件事都还没到能提交的程度，但你又想先把主题改好看看效果。

这时可以：

```bash
git worktree add ../theme-tweak main
cd ../theme-tweak
# 改主题配置、本地构建预览
# 满意了提交
git commit -am "config: tweak theme"
cd -
git worktree remove ../theme-tweak
```

文章还在主工作区，主题改动在另一个目录完成，互不干扰。

本站的构建命令在本地跑（`bundle exec jekyll build`），两件事分别在不同目录跑构建，不会互相覆盖 `_site` 输出——这正是 worktree 的价值。

## 常用命令速查

| 命令 | 作用 |
| --- | --- |
| `git worktree add <路径> <分支>` | 添加 worktree |
| `git worktree add <路径> -b <新分支> <起点>` | 新建分支并添加 worktree |
| `git worktree list` | 列出所有 worktree |
| `git worktree remove <路径>` | 删除 worktree |
| `git worktree move <源> <目标>` | 移动 worktree 目录 |
| `git worktree lock <路径>` | 锁定 worktree，防止被删除 |
| `git worktree unlock <路径>` | 解锁 |
| `git worktree prune` | 清理已失效的 worktree 记录 |

## 踩坑与最佳实践

**同一分支不能在两个 worktree 同时检出**。Git 会拒绝，因为同一个分支不能在两个地方被修改：

```text
fatal: 'hotfix' is already checked out at '...'
```

解决办法：用不同的分支，或者用 `git worktree add --detach` 以 detached HEAD 方式检出（适合只读审查）。

**手动删目录后要 prune**。如果直接 `rm -rf` 删了 worktree 目录，Git 还留着它的记录。用 `git worktree prune` 清理：

```bash
git worktree prune
```

**删除 worktree 不影响分支**。remove 只是移除工作目录，分支还在。想删分支要单独 `git branch -d`。反过来，删除分支也不会自动删 worktree。

**worktree 里不能删除当前检出的分支**。想删分支要先 remove worktree 或切换分支。

**子模块要注意**。如果仓库有子模块，新 worktree 里需要重新初始化：

```bash
git submodule update --init --recursive
```

**路径别放在仓库内部**。worktree 目录最好放在仓库外面（如 `../hotfix`）。放在仓库内部会让 Git 状态混乱，而且可能被主工作区的 `.gitignore` 或构建工具扫描到。

**用完及时清理**。worktree 不用了就 remove，避免留下"僵尸目录"占用空间。

## 小结

Worktree 的核心价值就一句话：**让同一个仓库的多个任务真正并行，不用 stash、不用切换分支**。

它的典型用法是"临时开一个目录做另一件事"——紧急修复、并行开发、代码审查。本站这种单分支个人博客平时用不到，但理解了原理，遇到需要并行的场景就能派上用场。

记住几个关键点：

- `git worktree add <路径> -b <分支> <起点>` 添加
- `git worktree list` 查看
- `git worktree remove <路径>` 删除
- 同一分支不能在两个 worktree 同时检出
- 用完及时清理

想深入的话，从这几个地方入手：

- [Git Worktree 官方文档](https://git-scm.com/docs/git-worktree)
- [Pro Git 中的 Worktree 章节](https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging)
- 本站的 Git 教程——先掌握基础，再学 worktree 更顺

> 最好的学习方式是亲手试一遍：开一个 worktree，在里面改点东西，看看主工作区是否真的不受影响，然后删掉。走一遍就理解了。
