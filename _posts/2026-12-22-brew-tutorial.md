---
title: Homebrew 入门与实战
date: 2026-12-22 21:10:00 +0800
categories: [技术教程]
tags: [Homebrew, macOS, 包管理]
---

前面几篇讲了 npm、pnpm 这些 JavaScript 包管理器。这篇讲 Homebrew——macOS 上最常用的包管理器，也是很多开发者的"装机第一步"。

如果你在 macOS 上装过开发工具，大概率用过 `brew install`。但 Homebrew 能做的远不止装几个命令行工具。这篇把它的核心概念和常用场景系统讲一遍。

## Homebrew 是什么

Homebrew 是 macOS（和 Linux）上的包管理器。它解决一个问题：macOS 自带的环境缺少很多开发工具，Homebrew 让你用一条命令就能安装、更新、卸载它们。

官方口号是"The Missing Package Manager for macOS"。

它能装的东西分两类：

| 类型 | 英文 | 例子 | 安装位置 |
| --- | --- | --- | --- |
| 命令行工具 | Formula | git、wget、node、python | Cellar，链接到 prefix/bin |
| 图形应用 | Cask | Chrome、VS Code、Docker | /Applications |

### 核心概念

理解 Homebrew，先记住几个词：

| 概念 | 是什么 |
| --- | --- |
| Formula | 一个软件包的定义（怎么下载、编译、安装） |
| Cask | 图形应用的安装定义（装 .app 到 Applications） |
| Cellar | 实际存储已安装软件的地方 |
| Prefix | Homebrew 的安装根目录 |
| Tap | 额外的软件仓库（第三方 formula 来源） |
| Bottle | 预编译好的二进制包（不用从源码编译） |

Prefix 在不同 Mac 上不同：

- Intel Mac：`/usr/local`
- Apple Silicon（M 系列）：`/opt/homebrew`

本机是 `/usr/local`（Intel 架构）。

## 安装

官方安装命令：

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

装完按提示把 Homebrew 加到 PATH。Apple Silicon 的 Mac 需要额外执行：

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

验证：

```bash
brew --version
brew doctor      # 检查环境是否有问题
```

`brew doctor` 是个好习惯——它会告诉你 PATH 冲突、权限问题等潜在毛病。

## 快速上手

### 搜索与安装

```bash
brew search wget              # 搜索包
brew info wget                # 查看详情
brew install wget             # 安装命令行工具
brew install --cask google-chrome  # 安装图形应用
```

### 更新与卸载

```bash
brew update                   # 更新 Homebrew 自身和包索引
brew upgrade                  # 升级所有已安装的包
brew upgrade wget             # 升级指定的包
brew uninstall wget           # 卸载
brew uninstall --cask google-chrome
```

### 查看已安装

```bash
brew list                     # 所有已安装的 formula
brew list --formula           # 只看命令行工具
brew list --cask              # 只看图形应用
brew outdated                 # 有哪些包可以升级
```

### 清理

```bash
brew cleanup                  # 清理旧版本和缓存
brew autoremove               # 删除不再被依赖的包
```

## 实战场景

### 场景一：搭建开发环境

一条命令装一整套工具：

```bash
brew install git wget curl node python ruby maven
```

装完就能用。Homebrew 自动处理依赖关系——比如装 `maven` 会先把 Java 装上。

### 场景二：安装图形应用

```bash
brew install --cask visual-studio-code
brew install --cask docker
brew install --cask iterm2
```

比去官网下载 .dmg、手动拖拽到 Applications 方便得多，而且升级也统一用 `brew upgrade`。

### 场景三：用 Tap 装第三方软件

有些软件不在官方仓库里，需要先加 tap：

```bash
brew tap homebrew/services     # 官方服务管理 tap
brew tap supabase/tap          # 第三方 tap
brew install supabase/tap/supabase  # 从 tap 安装
```

Tap 本质是一个额外的 Git 仓库，里面放着 formula 定义。

### 场景四：管理服务

Homebrew 能管理后台服务（比如 MySQL、PostgreSQL）：

```bash
brew install mysql
brew services start mysql     # 启动服务
brew services stop mysql      # 停止
brew services list            # 查看所有服务
```

## 常用命令速查

| 命令 | 作用 |
| --- | --- |
| `brew search <关键词>` | 搜索包 |
| `brew info <包>` | 查看包信息 |
| `brew install <包>` | 安装 formula |
| `brew install --cask <包>` | 安装图形应用 |
| `brew uninstall <包>` | 卸载 |
| `brew update` | 更新索引 |
| `brew upgrade` | 升级所有包 |
| `brew list` | 列出已安装 |
| `brew outdated` | 查看可升级的包 |
| `brew cleanup` | 清理旧版本 |
| `brew doctor` | 检查环境 |
| `brew services <动作>` | 管理服务 |
| `brew tap <仓库>` | 添加 tap |

## 结合本机环境

本机 Homebrew 情况：

```text
Homebrew 7.0.21
Prefix: /usr/local          (Intel Mac)
已安装 formula: 219 个
已安装 cask: 6 个
Taps: homebrew/services, supabase/tap
```

配置了清华镜像源加速下载（在 shell 配置里）：

```bash
export HOMEBREW_API_DOMAIN="https://mirrors.tuna.tsinghua.edu.cn/homebrew-bottles/api"
export HOMEBREW_BOTTLE_DOMAIN="https://mirrors.tuna.tsinghua.edu.cn/homebrew-bottles"
```

国内网络访问官方源慢，配镜像源是常见做法。镜像源的环境变量写法会随 Homebrew 版本变化，配置前查一下当前版本的官方文档。

> 这些路径和配置都用了通用写法，实际以你的机器为准。用 `brew --prefix` 看本机 prefix，用 `brew config` 看完整配置。

## 踩坑与最佳实践

**Intel 和 Apple Silicon 路径不同**。Intel Mac 是 `/usr/local`，M 系列是 `/opt/homebrew`。迁移到新 Mac 时 PATH 要改，否则 `brew` 找不到。

**先 `brew update` 再装**。包索引可能过期，装之前更新一下避免版本问题。

**`brew doctor` 是好朋友**。遇到奇怪的安装错误，先跑它，多数问题能定位。

**谨慎用 `brew upgrade`**。它升级所有包，可能引入不兼容。生产环境或关键项目，针对性升级（`brew upgrade <包>`）更稳妥。

**Cask 需要管理员权限**。装图形应用时可能要求输入密码，这是正常的。

**定期 cleanup**。旧版本会占磁盘，`brew cleanup` 能清出不少空间。

**镜像源要跟着版本走**。Homebrew 更新后环境变量名可能变，镜像源配置失效时查官方文档。

**别手动改 Cellar 里的东西**。Homebrew 管理的文件不要手动删改，用 `brew` 命令来操作。

## 小结

Homebrew 的核心就三件事：**用 `install` 装、用 `upgrade` 更新、用 `uninstall` 卸载**。加上 formula（命令行工具）和 cask（图形应用）的区别，日常使用就够了。

前面几篇讲的 nvm、SDKMAN! 这些工具，在 macOS 上都可以用 `brew install` 来装——Homebrew 是更底层的"装工具的 tool"。

本站自己不用 Homebrew（Jekyll 是 Ruby 项目），但几乎每个 macOS 开发者都会用到它。理解它，是 macOS 开发的基本功。

想深入的话，从这几个地方入手：

- [Homebrew 官网](https://brew.sh/)
- [Homebrew 文档](https://docs.brew.sh/)
- [Formula  cookbook](https://docs.brew.sh/Formula-Cookbook)——想自己写包定义时看
- 本机 `brew config`——看完整配置

> 最好的学习方式是拿一台干净的 Mac，把常用工具都用 brew 装一遍。从 `brew install git` 开始，慢慢就熟了。
