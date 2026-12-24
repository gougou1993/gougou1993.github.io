---
title: nvm 入门与实战
date: 2026-12-22 21:02:00 +0800
categories: [技术教程]
tags: [nvm, Node.js, 版本管理]
---

前面几篇讲了 npm、pnpm 这些包管理器。这篇讲 nvm——它管的不是包，而是 **Node.js 本身的版本**。

> 本篇属于 [JavaScript 教程系列]({{ '/posts/javascript-roadmap/' | relative_url }}) 的卷四工具链，系列目录见 [JavaScript 系列]({{ '/js/' | relative_url }})。

如果你同时维护多个项目，很可能遇到这种尴尬：A 项目要求 Node 18，B 项目要 Node 24，全局只装一个版本怎么办？nvm 就是解决这个问题的。

## nvm 是什么

nvm 是 Node Version Manager（Node 版本管理器）。它能在一台机器上装多个 Node.js 版本，随时切换。

它和 npm/pnpm 的区别：

| 工具 | 管什么 | 典型命令 |
| --- | --- | --- |
| nvm | Node.js 版本（运行时） | `nvm use 24` |
| npm / pnpm | 项目的依赖包 | `pnpm add lodash` |

一个管"用哪个 Node"，一个管"装哪些包"。两层不同的东西。

为什么需要它：

- 不同项目依赖不同 Node 版本
- 想试用新版 Node，又不想破坏现有环境
- 新版本出问题，快速切回旧版本

## 安装

### macOS / Linux

用官方安装脚本：

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

或者用 Homebrew：

```bash
brew install nvm
```

安装脚本会把 nvm 克隆到 `~/.nvm`，并在 shell 配置文件里加上加载语句。

### 配置 shell

nvm 是一个 shell 函数，不是普通二进制程序，所以要在 shell 启动时加载它。在 `~/.zshrc`（zsh）或 `~/.bashrc`（bash）里加：

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
```

改完重新打开终端，或 `source ~/.zshrc` 让它生效。

> 这就是 nvm 的一个特点：它是通过 shell 函数工作的，所以 `command -v nvm` 可能找不到它，但 `nvm --version` 能用。这不是安装失败。

### Windows

原版 nvm 不支持 Windows。用 alternatives：

- **nvm-windows**：最流行的 Windows 版
- **fnm**：跨平台，用 Rust 写的，速度快
- **Volta**：另一个跨平台选择

## 快速上手

### 安装 Node 版本

```bash
nvm install 24           # 安装 Node 24 的最新版
nvm install 22           # 安装 Node 22
nvm install --lts        # 安装最新的 LTS（长期支持）版本
nvm install node         # 安装最新的当前版本
```

### 切换版本

```bash
nvm use 24               # 切换到 Node 24
nvm use 22               # 切换到 Node 22
nvm use --lts            # 切换到 LTS 版本
```

切换后可以用 `node --version` 确认。

### 查看版本

```bash
nvm ls                   # 列出已安装的版本
nvm ls-remote            # 列出所有可安装的版本（很长）
nvm current              # 显示当前版本
```

### 设置默认版本

```bash
nvm alias default 24     # 新开终端默认用 Node 24
```

这样每次开新终端不用手动 `nvm use`。

### 卸载

```bash
nvm uninstall 22         # 卸载 Node 22
```

## 实战场景

### 场景一：多项目切换版本

假设你有两个项目：

- 项目 A 用 Node 18（老项目）
- 项目 B 用 Node 24（新项目）

传统做法：每次切项目手动 `nvm use`。但容易忘，导致用错版本跑出奇怪的错误。

更好的做法：在每个项目根目录放一个 `.nvmrc` 文件。

项目 A 的 `.nvmrc`：

```text
18
```

项目 B 的 `.nvmrc`：

```text
24
```

然后进目录后执行：

```bash
nvm use              # 自动读取 .nvmrc 里的版本
```

### 场景二：进入目录自动切换

每次手动 `nvm use` 还是麻烦。可以在 shell 配置里加个钩子，进目录时自动切换：

```bash
# ~/.zshrc 里加
autoload -U add-zsh-hook
load-nvmrc() {
  if [[ -f .nvmrc && -r .nvmrc ]]; then
    nvm use > /dev/null
  fi
}
add-zsh-hook chpwd load-nvmrc
load-nvmrc
```

这样 `cd` 进一个有 `.nvmrc` 的目录，自动切到指定版本；离开时也可按需切回默认。

### 场景三：升级 Node 并回滚

想试用新版 Node：

```bash
nvm install 26          # 装新版
nvm use 26              # 切过去
# 跑项目测试
```

如果新版有问题，秒切回旧版：

```bash
nvm use 24              # 回到稳定版
```

这就是 nvm 的价值——升级和回滚都是一条命令，不用卸载重装。

## 常用命令速查

| 命令 | 作用 |
| --- | --- |
| `nvm install <版本>` | 安装指定版本 |
| `nvm install --lts` | 安装最新 LTS |
| `nvm use <版本>` | 切换到指定版本 |
| `nvm use` | 用 `.nvmrc` 里的版本 |
| `nvm ls` | 列出已安装版本 |
| `nvm ls-remote` | 列出可安装版本 |
| `nvm current` | 当前版本 |
| `nvm alias default <版本>` | 设置默认版本 |
| `nvm uninstall <版本>` | 卸载版本 |
| `nvm exec <版本> <命令>` | 用指定版本跑一次命令 |
| `nvm run <版本> <脚本>` | 用指定版本跑 npm 脚本 |

## 结合本机环境

本机装了 nvm，配置在 `~/.zshrc` 里：

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

已安装两个 Node 版本：

```text
v24.11.1
v26.13.1
```

当前用的是 v24.21.0（另一个来源安装的版本），配套的 npm 是 11.20.0、pnpm 是 10.34.5。

这里有个实际提醒：**nvm 管理的版本和系统里其他方式装的 Node 可能共存**。如果 `nvm use` 切了版本但 `node --version` 没变，检查 PATH 里是不是有其他 Node 路径排在 nvm 前面。用 `which node` 看当前用的是哪个。

## 踩坑与最佳实践

**nvm 是 shell 函数**。`command -v nvm` 找不到它是正常的，用 `nvm --version` 验证安装。

**PATH 冲突**。如果系统自带 Node（比如通过 Homebrew 或 pkg 装的），可能和 nvm 管理的版本冲突。用 `which node` 确认当前用的是哪个。必要时从 PATH 里移除其他 Node 路径。

**Node 版本和 npm 版本对应**。每个 Node 版本自带一个 npm 版本。切换 Node 后 npm 版本也会变。pnpm 通过 corepack 管理，版本跟随项目的 `packageManager` 字段，和 nvm 切换的 Node 版本配合工作。

**`.nvmrc` 要提交到仓库**。项目里放 `.nvmrc` 声明 Node 版本，团队成员和 CI 都能用一致的版本。配合 `nvm use` 或自动切换钩子，体验很好。

**LTS vs Current**。生产环境用 LTS（长期支持版），稳定、维护周期长；想尝鲜用 Current 版。nvm 让两者共存很简单。

**Windows 用户注意**。原版 nvm 不支持 Windows，用 nvm-windows 或 fnm。命令略有差异，但核心概念一样。

**别和 Volta/fnm 混用**。nvm、fnm、Volta 都是版本管理工具，功能重叠。一个项目里用一种就行，混用会导致 PATH 混乱。

## 小结

nvm 的核心就一件事：**让多个 Node.js 版本在一台机器上共存，随时切换**。

它的典型用法是：每个项目放一个 `.nvmrc`，进目录 `nvm use`，或者配个钩子自动切。升级和回滚都是一条命令，再也不用为版本问题折腾。

本站自己不用 nvm（Jekyll 是 Ruby 项目），但理解它能帮你管理前端项目的 Node 版本——这是现代 JS 开发的基本功。

想深入的话，从这几个地方入手：

- [nvm 官方仓库](https://github.com/nvm-sh/nvm)
- [.nvmrc 文件说明](https://github.com/nvm-sh/nvm#nvmrc)
- [fnm](https://github.com/Schniz/fnm)——更快的跨平台替代品
- 本机 `~/.zshrc`——看 nvm 是怎么加载的

> 最好的学习方式是装两个 Node 版本，用 `nvm use` 来回切，感受一下版本隔离。再建个带 `.nvmrc` 的项目，试试自动切换。走一遍就理解了。
