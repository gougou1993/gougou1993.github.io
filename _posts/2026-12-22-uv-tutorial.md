---
title: uv 入门与实战
date: 2026-12-22 21:20:00 +0800
categories: [技术教程]
tags: [uv, Python, 包管理]
---

前面几篇讲了 npm、pnpm、nvm、SDKMAN!、Homebrew，覆盖 Node、Java 和 macOS 工具链。这篇讲 uv——Python 生态里近两年最火的工具，一个用 Rust 写的"全能型"包与项目管理器。

> 本篇属于 [Python 教程系列]({{ '/posts/python-roadmap/' | relative_url }}) 的卷三工具链，系列目录见 [Python 系列]({{ '/python/' | relative_url }})。

如果你写过 Python，大概率被这些事折磨过：`pip install` 慢、虚拟环境要手动建、依赖版本锁不住、Python 版本切换靠 pyenv。uv 的目标是把这些全收进一个工具里，而且快得离谱。

## uv 是什么

uv 是 Astral 开发的 Python 包和项目管理器（Astral 也是 linter 工具 Ruff 的作者）。它用 Rust 编写，主打一个字：**快**。

官方宣称比 pip 快 10–100 倍。这不是营销话术——Rust 的并发、全局缓存、硬链接机制让它在安装依赖时有明显优势。

它想替代的不止一个工具：

| 原来的工具 | 作用 | uv 的对应命令 |
| --- | --- | --- |
| pip | 装包 | `uv pip install` |
| venv / virtualenv | 建虚拟环境 | `uv venv` |
| pyenv | 管 Python 版本 | `uv python install` |
| pip-tools / poetry | 锁依赖、管项目 | `uv lock` / `uv sync` |
| pipx | 装命令行工具 | `uv tool install` |
| npx | 临时运行 | `uvx` |

一个二进制，把 Python 工具链收齐了。

## 安装

几种方式：

```bash
# 官方安装脚本（macOS / Linux）
curl -LsSf https://astral.sh/uv/install.sh | sh

# 通过 Homebrew
brew install uv

# 通过 pip（不推荐，但可行）
pip install uv
```

装完验证：

```bash
uv --version
```

本机版本：

```text
uv 0.13.12
```

安装脚本默认把 `uv` 放到 `~/.local/bin`，确保这个目录在 PATH 里。

## 快速上手

### 初始化项目

```bash
mkdir my-python-project && cd my-python-project
uv init
```

会生成：

```text
my-python-project/
├── .python-version      # 声明 Python 版本
├── pyproject.toml       # 项目配置和依赖
├── README.md
└── main.py
```

### 添加依赖

```bash
uv add requests              # 添加到项目依赖
uv add --dev pytest          # 添加到开发依赖
```

`uv add` 会自动做三件事：更新 `pyproject.toml`、更新 `uv.lock`、同步到虚拟环境。

### 运行代码

```bash
uv run main.py               # 自动确保环境就绪再运行
uv run pytest                # 运行测试
```

`uv run` 是 uv 最好用的命令之一——它会自动检查依赖、必要时同步环境，然后执行命令。不用先手动 `source .venv/bin/activate`。

### 管理 Python 版本

```bash
uv python install 3.12      # 安装 Python 3.12
uv python list              # 查看可用和已安装的版本
uv python pin 3.12          # 固定当前项目的 Python 版本
```

uv 自带 Python 版本管理，不用单独装 pyenv。

## 核心概念

### pyproject.toml

现代 Python 项目的标准配置文件，对应 Node 的 `package.json`：

```toml
[project]
name = "my-python-project"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "requests>=2.31.0",
]

[dependency-groups]
dev = [
    "pytest>=8.0.0",
]
```

### uv.lock

锁文件，对应 npm 的 `package-lock.json` 或 pnpm 的 `pnpm-lock.yaml`。记录每个依赖的**确切版本**，保证可复现安装。

**规则：`uv.lock` 必须提交到 git**，`.venv/` 不要提交。

| 文件 | 要不要提交 | 类比 |
| --- | --- | --- |
| `pyproject.toml` | 提交 | `package.json` |
| `uv.lock` | 提交 | `pnpm-lock.yaml` |
| `.venv/` | 不提交 | `node_modules/` |

### 全局缓存

uv 把所有下载的包缓存在全局目录（本机是 `~/.cache/uv`）。多个项目依赖同一个包时，只下载一次，装到各自环境用硬链接——和 pnpm 的思路一样，省空间又快。

## 实战场景

### 场景一：从零建一个项目

```bash
uv init my-app
cd my-app
uv add requests
uv run python main.py
```

四步，环境、依赖、锁文件全搞定。传统做法要 `python -m venv` → `source activate` → `pip install` → 手动记版本，步骤多得多。

### 场景二：接手一个老项目

拿到一个带 `pyproject.toml` 和 `uv.lock` 的项目：

```bash
uv sync              # 按 lock 文件精确装依赖、建环境
uv run pytest        # 跑测试
```

一条 `uv sync` 就复现了完整开发环境，不用问"我该装哪个版本"。

### 场景三：临时运行脚本和工具

```bash
# 运行一个带内联依赖的脚本（PEP 723）
uv run script.py

# 临时运行工具，不装到项目里
uvx ruff check .
uvx http-server
```

`uvx` 相当于 Python 版的 `npx`——临时拉下来跑，不污染环境。

### 场景四：安装命令行工具

```bash
uv tool install ruff
uv tool install black
```

装到独立环境并链接到 PATH，类似 pipx，不污染项目依赖。

## 常用命令速查

| 命令 | 作用 |
| --- | --- |
| `uv init` | 初始化项目 |
| `uv add <包>` | 添加依赖 |
| `uv add --dev <包>` | 添加开发依赖 |
| `uv remove <包>` | 移除依赖 |
| `uv sync` | 按 lock 文件同步环境 |
| `uv lock` | 生成/更新锁文件 |
| `uv run <命令>` | 在项目中运行命令 |
| `uv venv` | 创建虚拟环境 |
| `uv pip install <包>` | pip 兼容接口，但更快 |
| `uv python install <版本>` | 安装 Python 版本 |
| `uv tool install <包>` | 安装全局命令行工具 |
| `uvx <命令>` | 临时运行工具 |

## 结合本机环境

本机装了 uv 0.13.12，在 `~/.local/bin/uv`，全局缓存在 `~/.cache/uv`，系统 Python 是 3.12.12。

这个组合很典型：uv 负责项目依赖和虚拟环境，Python 版本由 uv 或系统提供。日常写一个 Python 脚本，直接 `uv run script.py` 就行，不用再折腾 venv。

本站本身是 Jekyll（Ruby）项目，不用 uv。但如果你顺手写 Python 工具、脚本或数据处理，uv 能让环境管理轻松很多。

## 踩坑与最佳实践

**lock 文件要提交，venv 不要**。和 pnpm 一样，`.venv/` 加到 `.gitignore`，`uv.lock` 提交到仓库。

**CI 用 `uv sync --frozen`**。它严格按 lock 文件安装，不一致就报错，保证可复现。

**PATH 要包含 `~/.local/bin`**。官方脚本默认把 uv 装在这里，找不到命令时检查 PATH。

**`uv pip` 是兼容层**。想从 pip 迁移但不想改命令，可以先 `uv pip install` 过渡，再逐步用 `uv add` / `uv sync` 的项目管理方式。

**别混用 pip 和 uv 管同一个环境**。uv 管理的环境里直接用 `pip install` 会让 lock 文件失准。要么全用 uv，要么明确分开。

**内联依赖脚本**。单个脚本需要依赖时，可以在文件头写 PEP 723 元数据，`uv run` 会自动按声明装依赖：

```python
# /// script
# requires-python = ">=3.12"
# dependencies = ["requests"]
# ///
import requests

print(requests.get("https://example.com").status_code)
```

这样脚本自带依赖声明，发给别人 `uv run script.py` 就能跑。

**Python 版本锁定**。`.python-version` 文件声明项目用的版本，团队成员和 CI 一致。

## 小结

uv 的核心就三点：**快**（Rust + 全局缓存）、**全**（包、环境、Python 版本、工具一把抓）、**可复现**（`uv.lock` 锁版本）。

日常用法极简：新项目 `uv init`、加依赖 `uv add`、跑代码 `uv run`、复现环境 `uv sync`。它把 Python 生态里好几个割裂的工具合成了一个，体验提升明显。

前面讲的 pnpm 管 Node、SDKMAN! 管 Java、Homebrew 管 macOS 工具，uv 管 Python——每个生态都有自己的版本与依赖管理方案，思路相通。

想深入的话，从这几个地方入手：

- [uv 官方文档](https://docs.astral.sh/uv/)
- [uv 命令参考](https://docs.astral.sh/uv/reference/cli/)
- [PEP 723 内联脚本元数据](https://peps.python.org/pep-0723/)
- 本机 `uv --help`——命令一览

> 最好的学习方式是建个测试项目，把 `init`/`add`/`run`/`sync` 走一遍，感受一下速度。再对比一次 `pip install`，差别很明显。
