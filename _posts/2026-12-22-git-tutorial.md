---
title: Git 入门与实战
date: 2026-12-22 20:20:00 +0800
categories: [技术教程]
tags: [Git, GitHub, 版本控制]
---

前面几篇教程讲了 GitHub Actions、Jekyll、GitHub Pages，它们都建立在一个基础之上——Git。这个博客的每一次更新，本质都是一次 git 提交：写文章、提交、推送，然后 Actions 自动部署。

这篇教程把 Git 系统讲一遍。从最核心的三个区域讲起，到日常命令、分支管理、远程仓库，最后用本站的真实提交历史串起整个工作流。

## Git 是什么

Git 是一个**分布式版本控制系统**。它记录文件的每一次变化，让你能随时回到过去的任何一个版本。

它和 GitHub 经常被一起提到，但两者不是一回事：

| | Git | GitHub |
| --- | --- | --- |
| 是什么 | 版本控制工具 | 代码托管平台 |
| 运行位置 | 你的电脑上 | 云端 |
| 作用 | 记录本地文件变化 | 存储仓库、协作、CI/CD |
| 是否必须联网 | 否 | 是 |

简单说：Git 是工具，GitHub 是用这个工具的网站。你可以只用 Git 不碰 GitHub，但用 GitHub 一定要懂 Git。

## 核心概念

理解 Git，先记住三个区域：

```
工作区（Working Directory）    你平时编辑的文件
      ↓ git add
暂存区（Staging Area）         准备提交的变化
      ↓ git commit
仓库（Repository）             已保存的历史记录
```

- **工作区**：你能看到、编辑的文件
- **暂存区**：一个中间地带，放"准备提交"的变化
- **仓库**：`.git` 目录里保存的提交历史

为什么要有暂存区？因为它让你能**分批提交**——改了十个文件，可以只把相关的五个放进暂存区先提交，另外五个下次再提交。

**提交（commit）**是 Git 的核心单位。每个提交是对文件的一次快照，带一个唯一的哈希 ID、提交信息、作者和时间。

**分支（branch）**是指向某个提交的指针。默认分支叫 `main`（以前叫 `master`）。分支让你可以从某个点分出去开发新功能，不影响主线。

## 快速上手

### 初始化与克隆

开始用 Git 有两种方式：

```bash
# 在一个空目录里新建仓库
git init

# 或者把远程仓库克隆到本地
git clone https://github.com/用户名/仓库名.git
```

本站的仓库就是用 `git clone` 拿下来的。克隆后本地有完整的代码和历史。

### 改文件 → 提交 → 推送

这是最常用的循环：

```bash
# 1. 查看当前状态
git status

# 2. 把改动放进暂存区
git add _posts/my-new-post.md

# 或把所有改动都加进去
git add .

# 3. 提交，带上说明
git commit -m "post: add my new post"

# 4. 推送到远程仓库
git push origin main
```

`git status` 会告诉你：哪些文件改了、哪些在暂存区、当前在哪个分支。养成每次操作前看一眼的习惯。

### 查看历史

```bash
git log                    # 完整历史
git log --oneline          # 每行显示一个提交，简洁
git log --oneline -5       # 只看最近 5 个
```

本站的提交历史用 `git log --oneline` 看，每一行都是一条 `type: description` 格式的记录，比如 `post: add Jekyll tutorial`。

## 分支管理

### 基本操作

```bash
git branch                 # 列出所有分支
git branch feature-x       # 新建分支
git checkout feature-x     # 切换到该分支
git checkout -b feature-x  # 新建并切换（常用）

git merge feature-x        # 把 feature-x 合并到当前分支
git branch -d feature-x    # 删除分支
```

> 新版 Git 用 `git switch` 和 `git restore` 替代部分 `checkout` 功能，语义更清晰。但 `checkout` 仍然可用，很多教程和脚本里都能看到。

### 什么时候用分支

本站目前只有一个 `main` 分支，所有改动直接提交到它——因为这是一个个人博客，没有多人协作和复杂的发布流程。

但以下情况应该开分支：

- **多人协作**：每个人在自己的分支上工作，通过 PR 合并
- **实验性改动**：试一个主题、改一个配置，不确定要不要保留
- **并行开发**：同时做两件事，互相不干扰

分支的典型流程：

```
main ────●────●────●────  (稳定主线)
          \
           ●────●────●    (feature-x 分支)
                    ↓ merge
main ────●────●────●────●
```

### 解决冲突

两个分支改了同一个文件的同一行，合并时会产生冲突。Git 会在文件里标记冲突区域：

```text
<<<<<<< HEAD
当前分支的内容
=======
要合并分支的内容
>>>>>>> feature-x
```

手动编辑，保留想要的内容，删掉标记，然后：

```bash
git add 冲突的文件
git commit
```

冲突解决后提交，合并就完成了。

## 远程仓库

### 常用命令

```bash
git clone <url>            # 克隆远程仓库到本地
git remote -v              # 查看远程仓库地址
git fetch                  # 拉取远程更新，不合并
git pull                   # 拉取并合并（= fetch + merge）
git push                   # 推送本地提交到远程
```

本站的远程仓库：

```bash
$ git remote -v
origin  https://github.com/gougou1993/gougou1993.github.io.git (fetch)
origin  https://github.com/gougou1993/gougou1993.github.io.git (push)
```

`origin` 是 Git 给远程仓库的默认名字。推送时 `git push origin main` 就是"推到 origin 的 main 分支"。

### fetch 和 pull 的区别

- `fetch`：把远程的新提交下载到本地，但**不改变你的工作区**
- `pull`：下载并**立即合并**到当前分支

想先看别人改了什么再决定要不要合并，用 `fetch`；确定要同步，用 `pull`。

### push 被拒绝

如果 push 时报错 `rejected`，通常是因为远程仓库有你没有的提交（别人推过，或你在网页上改过文件）。解决：

```bash
git pull origin main       # 先拉取远程的改动
git push origin main       # 再推送
```

> 不要随便用 `git push --force`。它会强制覆盖远程历史，可能丢失别人的提交。除非你明确知道自己在做什么。

## 实用技巧

### 撤销操作

Git 的强大之处在于"后悔药"多：

```bash
# 撤销工作区的修改（还没 add）
git restore 文件名

# 从暂存区撤回（已经 add 但没 commit）
git restore --staged 文件名

# 撤销上一次提交，保留改动
git reset --soft HEAD~1

# 彻底撤销上一次提交和改动
git reset --hard HEAD~1

# 创建一个"反向提交"来撤销某次提交（安全，适合已推送的提交）
git revert 提交哈希
```

> `reset --hard` 会永久丢弃未提交的改动，用之前确认真的不需要了。对已经推送的提交，用 `revert` 更安全。

### .gitignore

不是所有文件都该提交。`.gitignore` 文件列出要忽略的文件模式：

```gitignore
_site/          # Jekyll 构建产物
vendor/         # 依赖目录
.bundle/        # Bundler 配置
.DS_Store       # macOS 系统文件
```

本站的 `.gitignore` 就忽略了构建产物、依赖和系统文件，只提交源码。

### 提交信息规范

好的提交信息应该一眼看出改了什么。本站遵循简单的约定：

```text
post: add Jekyll tutorial
config: enable giscus comments
docs: rewrite README with local dev notes
```

格式是 `类型: 简短描述`。常见类型：

| 类型 | 含义 |
| --- | --- |
| `feat` | 新功能 |
| `fix` | 修复问题 |
| `docs` | 文档改动 |
| `post` | 新增文章（本站自定义） |
| `config` | 配置改动 |
| `chore` | 杂项维护 |

看着 `git log --oneline` 里整整齐齐的提交记录，就知道规范的价值了。

### 查看某次提交

```bash
git show 提交哈希          # 查看提交的详细信息
git diff                   # 查看未提交的改动
git diff --stat            # 只看改动了哪些文件、多少行
```

## 结合本站的真实工作流

把前面几篇教程串起来，本站一次完整的更新流程是这样的：

**1. 写文章**

新建 `_posts/2026-12-22-git-tutorial.md`，写好内容。

**2. 本地验证**

```bash
bundle exec jekyll build
bundle exec htmlproofer _site --disable-external
```

确认构建成功、链接无误。

**3. 提交**

```bash
git add _posts/2026-12-22-git-tutorial.md
git commit -m "post: add Git tutorial"
```

**4. 推送**

```bash
git push origin main
```

**5. 自动部署**

push 触发 GitHub Actions：构建站点 → 检查链接 → 部署到 Pages。几十秒后，新文章就出现在 `https://gougou1993.github.io`。

这就是本站 23 个提交背后的日常。Git 负责记录和传输，Actions 负责构建和部署，Pages 负责托管——三个工具各司其职。

## 踩坑与最佳实践

**先看 status 再操作**。不确定当前状态时，`git status` 是你的朋友。

**提交要小而频繁**。每次提交只做一件事，信息写清楚。出问题时容易定位、回滚。

**push 前先 pull**。尤其是多人协作的仓库，避免 push 被拒绝。

**别提交敏感信息**。密码、token 不要写进代码。用环境变量或 GitHub Secrets。本站的 `.gitignore` 也挡掉了依赖目录和构建产物。

**用分支做实验**。不确定的改动先在分支上试，好了再合并，不好就删掉分支。

**学会看 diff**。提交前用 `git diff` 看一眼改了什么，能避免很多误操作。

## 小结

Git 的核心就是三个区域（工作区、暂存区、仓库）和一条链路（改文件 → add → commit → push）。掌握这条链路，日常使用就够了。分支、撤销、远程协作是进阶内容，用到时再深入。

本站把 Git 用到了极致——每篇文章、每次配置改动都是一次提交，配合 Actions 和 Pages 形成了完整的自动化流程。这套流程的核心就是 Git。

想深入的话，从这几个地方入手：

- [Git 官方文档](https://git-scm.com/doc)
- [Pro Git 中文版](https://git-scm.com/book/zh/v2)——免费的系统教程
- [GitHub Skills](https://skills.github.com/)——交互式 Git/GitHub 课程
- 本站的提交历史——`git log --oneline` 看看真实项目是怎么提交的

> 最好的学习方式是建一个测试仓库，把命令都敲一遍。尤其是 `add`/`commit`/`push` 这条链路，走几遍就熟了。
