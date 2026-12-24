---
title: 模块、包与导入机制
date: 2026-12-24 13:40:00 +0800
categories: [技术教程]
tags: [Python, 模块, 包]
---

这是「Python 教程系列」卷一第 4 篇。项目一大就不能把所有代码塞进一个文件。Python 用**模块（module）**和**包（package）**组织代码，理解导入机制是搭项目结构的基础。

## 模块与包

- **模块**：一个 `.py` 文件，文件名就是模块名
- **包**：包含多个模块的目录，现代 Python 用 `__init__.py` 标记（命名空间包除外）

```text
my_project/
├── main.py
└── utils/
    ├── __init__.py
    ├── text.py
    └── mathTools.py
```

## 导入方式

```python
import math                      # 导入标准库模块
import math as m                 # 起别名
from math import sqrt, pi        # 只导入需要的名字
from math import sqrt as s       # 导入并改名
from utils import text           # 导入包里的模块
from utils.text import clean     # 导入模块里的函数
from utils.text import *         # 不推荐，污染命名空间
```

`import` 会**执行目标模块顶层代码**。为避免重复执行，Python 把已导入模块缓存在 `sys.modules` 里，同一进程内只导入一次。

### 相对导入与绝对导入

包内模块互相引用：

```python
# utils/math_tools.py 里
from .text import clean          # 相对导入：同包内的 text
from ..config import SETTINGS    # 相对导入：上一级包
```

- 相对导入以 `.` 开头，只在包内部有效
- 应用代码推荐**绝对导入**（`from utils.text import clean`），更清晰不易乱
- 直接 `python utils/text.py` 运行文件时相对导入会失败（没有包上下文），用 `python -m utils.text` 代替

## `__name__`：模块当脚本用

每个模块都有 `__name__` 属性：

- 被导入时：`__name__` 是模块名（如 `"utils.text"`）
- 直接运行时：`__name__` 是 `"__main__"`

所以常见写法：

```python
# utils/text.py
def clean(s):
    return s.strip()

if __name__ == "__main__":
    print(clean("  hello  "))
```

这样导入时不执行测试代码，直接运行文件时才执行。这是 Python 的标准入口模式。

## 模块搜索路径

`import` 时 Python 按 `sys.path` 顺序查找：

1. 当前脚本所在目录（或交互模式的当前目录）
2. 环境变量 `PYTHONPATH` 里的目录
3. Python 标准库目录
4. 已安装的第三方包目录（`site-packages`）

查看：

```python
import sys
print(sys.path)
```

临时加路径可以 `sys.path.insert(0, "...")`，但**别把它当常规手段**——正确做法是组织好项目结构或用可安装包（卷三第 14 篇）。

> 命名冲突提醒：别把自己的文件命名为 `json.py`、`email.py`、`logging.py` 等标准库同名文件，否则会遮蔽标准库，报出莫名其妙的 `AttributeError`。

## `__init__.py` 的作用

- 标记目录为包（3.3+ 命名空间包可没有，但显式保留更清晰）
- 在包被导入时执行，可放初始化逻辑
- 用 `__all__` 定义 `from pkg import *` 的导出列表
- 可把子模块 re-export 到包顶层，简化调用方：

```python
# utils/__init__.py
from .text import clean
from .math_tools import clamp

__all__ = ["clean", "clamp"]
```

然后调用方直接 `from utils import clean`。

## 标准库举例

Python 自带大量现成模块，先查标准库再考虑装第三方包：

```python
import os          # 操作系统接口
import sys         # 解释器信息
import json        # JSON 编解码
import pathlib     # 面向对象路径（推荐替代 os.path）
import datetime    # 日期时间
import re          # 正则
import collections # 高级容器
import itertools   # 迭代工具
import logging     # 日志
```

标准库精选会在卷三第 12 篇系统展开。

## 虚拟环境与依赖

不同项目常需要不同版本的第三方库，全局安装会互相打架。用虚拟环境隔离：

```bash
# 用 uv（推荐，见 uv 教程）
uv init my-project
cd my-project
uv add requests

# 或 Python 内置 venv
python -m venv .venv
source .venv/bin/activate     # macOS/Linux
.venv\Scripts\activate        # Windows
pip install requests
```

依赖清单常见两种：

| 文件 | 工具 | 说明 |
| --- | --- | --- |
| `requirements.txt` | pip | 简单，但版本约束与锁不完整 |
| `pyproject.toml` + `uv.lock` | uv / Poetry / Hatch | 现代标准，锁文件保证可复现 |

本站的 [uv 入门与实战]({{ '/posts/uv-tutorial/' | relative_url }})已讲过 `pyproject.toml` 与 `uv.lock` 的用法，这里不重复。

> `.venv/` 和 `__pycache__/` 不要提交到 git，加进 `.gitignore`。

## 一个最小项目结构

```text
my_project/
├── pyproject.toml      # 项目元数据与依赖
├── README.md
├── src/
│   └── my_project/
│       ├── __init__.py
│       ├── cli.py
│       └── core.py
└── tests/
    └── test_core.py
```

把源码放进 `src/` 包里，测试独立在 `tests/`，是 Python 项目最常见的布局。卷三第 14 篇会进一步讲打包与发布。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [数据结构]({{ '/posts/python-data-structures/' | relative_url }}) |
| 卷一 · 本篇 | 模块、包与导入机制 |
| 卷一 · 后续 | 控制流与函数、面向对象、异常处理（待发布） |
| 工具链 | [uv 入门与实战]({{ '/posts/uv-tutorial/' | relative_url }}) |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**文件与标准库同名**。`json.py`、`logging.py` 会遮蔽标准库，改名字。

**`from x import *`**。污染命名空间、难查来源，明确列出导入项。

**相对导入在直接运行脚本时报错**。用 `python -m package.module` 运行。

**用 `sys.path.insert` 硬塞路径**。说明项目结构或安装方式有问题，优先修结构。

**提交 `.venv/` 或 `__pycache__/`**。加进 `.gitignore`。

**重复执行模块顶层副作用**。导入会执行顶层代码，初始化逻辑放函数里，用 `if __name__ == "__main__"` 区隔。

## 小结

模块与包是 Python 组织代码的方式：

- 一个 `.py` 文件是模块，带 `__init__.py` 的目录是包
- `import` 会执行目标模块顶层代码，结果缓存在 `sys.modules`
- `__name__ == "__main__"` 区分"被导入"与"直接运行"
- 按 `sys.path` 查找模块；虚拟环境隔离项目依赖

这套机制加上 `uv` 管理依赖，就能搭出清晰可维护的项目结构。下一篇讲控制流与函数，把逻辑真正组织起来。

想深入的话，从这几个地方入手：

- [Python 官方教程：模块](https://docs.python.org/zh-cn/3/tutorial/modules.html)
- [Real Python: Python Modules and Packages](https://realpython.com/python-modules-packages/)
- [uv 入门与实战]({{ '/posts/uv-tutorial/' | relative_url }})
