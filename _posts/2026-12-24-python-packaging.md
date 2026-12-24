---
title: 打包与项目结构
date: 2026-12-24 13:52:00 +0800
categories: [技术教程]
tags: [Python, pyproject, 打包]
---

这是「Python 教程系列」卷三收官篇。脚本写得顺手之后，下一步是把它变成结构清晰、能安装、能分发、别人 `pip install` 就能用的项目。核心是 `pyproject.toml`——现代 Python 项目的唯一清单文件。

## 标准项目结构

```text
my_tool/
├── pyproject.toml          # 元数据、依赖、工具配置
├── README.md
├── LICENSE
├── src/
│   └── my_tool/            # 包名与项目名一致
│       ├── __init__.py
│       ├── __main__.py     # 支持 python -m my_tool
│       ├── core.py
│       └── cli.py
└── tests/
    ├── conftest.py
    └── test_core.py
```

几个约定：

- **源码放 `src/` 下**：避免测试时误导入工作目录里的未安装包，强制走已安装版本
- **包名用下划线**（`my_tool`），分发名可用连字符（`my-tool`）
- `tests/` 与源码平级，不塞进包里
- `.gitignore` 忽略 `.venv/`、`__pycache__/`、`dist/`、`*.egg-info/`

## pyproject.toml

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "my-tool"
version = "0.1.0"
description = "一个小工具"
readme = "README.md"
requires-python = ">=3.11"
license = { text = "MIT" }
dependencies = [
    "httpx>=0.27",
]

[project.optional-dependencies]
dev = ["pytest>=8", "ruff>=0.6"]

[project.scripts]
my-tool = "my_tool.cli:main"

[tool.hatch.build.targets.wheel]
packages = ["src/my_tool"]

[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.ruff]
line-length = 100

[tool.mypy]
strict = true
```

分块看：

| 段 | 作用 |
| --- | --- |
| `[build-system]` | 声明构建后端（hatchling / setuptools / flit / pdm-backend） |
| `[project]` | 名称、版本、依赖、Python 要求等 PEP 621 标准元数据 |
| `[project.optional-dependencies]` | 可选依赖组，如 dev / test |
| `[project.scripts]` | 安装后生成命令行入口 |
| `[tool.*]` | pytest、ruff、mypy 等工具配置集中管理 |

## 本地安装与可编辑模式

```bash
uv pip install -e .      # 或 pip install -e .
```

`-e`（editable，可编辑模式）安装包但不复制源码：改动立即生效，不用重装。开发期一直用这个模式。

安装后可以直接：

```bash
python -m my_tool         # 通过 __main__.py
my-tool --help            # 通过 [project.scripts] 生成的命令
```

## 命令行入口

`src/my_tool/cli.py`：

```python
import argparse

def main():
    parser = argparse.ArgumentParser(description="我的工具")
    parser.add_argument("input")
    args = parser.parse_args()
    print(f"处理：{args.input}")

if __name__ == "__main__":
    main()
```

`[project.scripts]` 里的 `my-tool = "my_tool.cli:main"` 表示：安装后生成 `my-tool` 命令，调用 `my_tool.cli` 模块的 `main()` 函数。函数无参数，返回 `None` 或整数退出码。

## 版本管理

版本号遵循语义化版本（SemVer）：

```text
MAJOR.MINOR.PATCH
0.1.0 → 0.1.1（修复）→ 0.2.0（新功能，兼容）→ 1.0.0（稳定 API）
```

来源可以：

- 直接写在 `pyproject.toml` 的 `version`
- 动态从包内读取：`[tool.hatch.version] path = "src/my_tool/__init__.py"`，模块里写 `__version__ = "0.1.0"`

## 构建与发布

```bash
uv build                 # 生成 dist/*.whl 和 dist/*.tar.gz
```

两种产物：

| 格式 | 内容 |
| --- | --- |
| Wheel（`.whl`） | 预构建，安装快，优先使用 |
| sdist（`.tar.gz`） | 源码分发，含源码与测试，便于审查与复现 |

发布到 PyPI：

```bash
uv publish --token <your-token>
```

或先发 TestPyPI 验证：

```bash
uv publish --publish-url https://test.pypi.org/legacy/ --token <your-token>
```

> token 通过环境变量传入，别写进命令历史或提交到仓库。

## 依赖锁定与应用 vs 库

一个关键区分：

| | 应用 | 库 |
| --- | --- | --- |
| 依赖约束 | 锁定精确版本（`uv.lock` 提交） | 写宽松下限（`httpx>=0.27`） |
| 锁文件 | 提交 | 通常不提交 |
| 目标 | 可复现部署 | 不限制使用方环境 |

本站的 [uv 入门与实战]({{ '/posts/uv-tutorial/' | relative_url }})里讲过 `uv.lock` 用于应用可复现安装；写库时别把锁强加给别人。

## 接进 CI

`.github/workflows/ci.yml`：

```yaml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: astral-sh/setup-uv@v6
      - run: uv sync --dev
      - run: uv run pytest
      - run: uv run ruff check src tests
      - run: uv run mypy src
```

配合 [GitHub Actions 教程]({{ '/posts/github-actions-tutorial/' | relative_url }})，每次 push 自动跑测试与静态检查。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [测试：pytest 入门]({{ '/posts/python-pytest/' | relative_url }}) |
| 卷三 · 本篇 | 打包与项目结构 |
| 卷四 · 下一篇 | HTTP 与 API 实战（待发布） |
| 工具链 | [uv 入门与实战]({{ '/posts/uv-tutorial/' | relative_url }}) |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**源码不放 `src/`**。测试容易导入到工作目录的旧代码，与安装版不一致。

**`__init__.py` 里写重逻辑**。导入包会执行它，保持轻量，只做 re-export 或版本声明。

**库里锁死依赖版本**。用宽松下限，把精确锁留给应用。

**提交 `dist/`、`.venv/`、`__pycache__/`**。全部加进 `.gitignore`。

**把 token 写进命令或配置文件**。用环境变量或 CI Secret。

**不写 `[project.scripts]` 就指望命令行可用**。入口必须显式声明。

## 小结

把 Python 脚本变成可分发项目，靠 `pyproject.toml` 一处收口：

- 标准布局：`src/<package>/` + `tests/` + `pyproject.toml`
- `[build-system]` 与 `[project]` 定义构建与元数据，`[project.scripts]` 生成 CLI 入口
- `pip install -e .` 可编辑安装，`uv build` 生成 wheel 与 sdist
- 应用提交锁文件保证复现，库用宽松依赖约束
- CI 自动跑 pytest / ruff / mypy

卷三「标准库与工程」完成。卷四用三个实战把前面所有内容串起来：HTTP/API、数据处理、AI 小工具。

想深入的话，从这几个地方入手：

- [Python 打包用户指南](https://packaging.python.org/)
- [PEP 621：pyproject 项目元数据](https://peps.python.org/pep-0621/)
- [Hatchling 文档](https://hatch.pypa.io/latest/config/build/)
