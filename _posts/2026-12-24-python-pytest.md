---
title: 测试：pytest 入门
date: 2026-12-24 13:52:00 +0800
categories: [技术教程]
tags: [Python, pytest, 测试]
---

这是「Python 教程系列」卷三第 3 篇。Python 自带 `unittest`，但写起来偏啰嗦（要继承 TestCase、用 `assertEqual`）。`pytest` 让测试变成普通函数 + `assert`，是目前最主流的 Python 测试框架。

## 第一个测试

```bash
uv init my-app && cd my-app
uv add --dev pytest
```

`math_utils.py` 与 `test_math_utils.py`：

```python
# math_utils.py
def add(a, b):
    return a + b

# test_math_utils.py
from math_utils import add

def test_add_positive():
    assert add(1, 2) == 3

def test_add_negative():
    assert add(-1, 1) == 0
```

运行：

```bash
uv run pytest
```

pytest 自动发现 `test_*.py` / `*_test.py` 文件里以 `test_` 开头的函数，不需要注册，也不需要继承任何类。

## 断言与异常

直接用 Python 的 `assert`，失败时 pytest 会展示详细的中间值对比：

```python
def test_dict():
    assert {"a": 1} == {"a": 1}
    assert "a" in {"a": 1}
```

测异常用 `pytest.raises`：

```python
import pytest

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        1 / 0

def test_error_message():
    with pytest.raises(ValueError, match="非负"):
        parse_age(-1)
```

## fixture：测试准备与清理

fixture 是 pytest 的依赖注入机制，用来准备测试数据、创建临时文件、连接测试库：

```python
import pytest
from pathlib import Path

@pytest.fixture
def sample_file(tmp_path):
    p = tmp_path / "data.txt"
    p.write_text("hello\nworld\n", encoding="utf-8")
    return p

def test_read(sample_file):
    assert sample_file.read_text(encoding="utf-8").splitlines() == ["hello", "world"]
```

- 测试函数只要把 fixture 名写成参数，pytest 自动注入
- `tmp_path` 是内置 fixture，提供每个测试独立的临时目录，自动清理
- fixture 可在 `yield` 后做清理，等价于 `try/finally`

```python
@pytest.fixture
def db():
    conn = create_connection()
    yield conn
    conn.close()
```

共享 fixture 放 `conftest.py`，同目录及子目录的测试自动可用。

## 参数化

一个测试逻辑跑多组输入输出：

```python
@pytest.mark.parametrize("a,b,expected", [
    (1, 2, 3),
    (-1, 1, 0),
    (0, 0, 0),
])
def test_add(a, b, expected):
    assert add(a, b) == expected
```

比复制三份测试函数干净得多，报告里还能看到每组参数的结果。

## 标记与跳过

```python
@pytest.mark.skip(reason="等待外部服务")
def test_remote():
    ...

@pytest.mark.slow
def test_heavy():
    ...
```

自定义标记需在 `pyproject.toml` 声明，运行时筛选：

```bash
uv run pytest -m "not slow"
```

## mock 与依赖注入

测试不该依赖真实网络、数据库或时钟。用 `unittest.mock`（标准库）或 `pytest-mock`：

```python
from unittest.mock import patch

def test_fetch(monkeypatch):
    fake = lambda url: {"status": 200, "url": url}
    monkeypatch.setattr("myapp.client.fetch", fake)
    assert myapp.load("https://example.com")["status"] == 200
```

`monkeypatch` 是 pytest 内置 fixture，修改在测试结束后自动还原，不会污染其他用例。

更好的做法是**设计时留依赖注入口**：

```python
def load(url, fetch_impl=fetch):
    return fetch_impl(url)
```

测试直接传假实现，不需要 patch 全局状态。

## 异步测试

装 `pytest-asyncio`：

```bash
uv add --dev pytest-asyncio
```

```python
import pytest

@pytest.mark.asyncio
async def test_async_fetch():
    result = await fetch_async("https://example.com")
    assert result.ok
```

## 测试组织与覆盖率

```text
tests/
├── conftest.py
├── test_math_utils.py
└── test_client.py
```

```bash
uv run pytest                     # 全部
uv run pytest tests/test_client.py # 指定文件
uv run pytest -k "add"            # 按名字筛选
uv run pytest -x                  # 首个失败即停
uv run pytest --cov=src --cov-report=term-missing   # 覆盖率（需 pytest-cov）
```

覆盖率看的是**哪些行被执行过**，不是"测得好不好"。别为了刷 100% 写一堆没意义的断言；重点覆盖边界、错误路径和关键业务。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [标准库精选]({{ '/posts/python-stdlib/' | relative_url }}) |
| 卷三 · 本篇 | 测试：pytest 入门 |
| 卷三 · 后续 | [打包与项目结构]({{ '/posts/python-packaging/' | relative_url }}) |
| 工具链 | [uv 入门与实战]({{ '/posts/uv-tutorial/' | relative_url }}) |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**测试依赖真实网络/时间/随机**。结果不稳定，用 `monkeypatch` 或依赖注入替换。

**测试之间共享状态**。用 fixture 保证每个用例独立。

**只测 happy path**。边界与错误路径才是 bug 高发区。

**测试断言实现细节**。断言行为和输出，重构时才不会全红。

**把 `tests/` 放进包里当业务代码**。测试独立在 `tests/` 目录。

**不把测试接进 CI**。写了不跑等于没写（下篇讲项目结构与 CI）。

## 小结

pytest 的核心就三点：

- 测试是普通函数 + `assert`，`test_` 命名自动发现
- `fixture` 管准备与清理，`tmp_path` 提供独立临时目录，`monkeypatch` 隔离外部依赖
- `@pytest.mark.parametrize` 参数化，`pytest.raises` 测异常，`pytest-asyncio` 测协程

好测试确定、独立、测行为、覆盖边界。下一篇把项目结构、`pyproject.toml` 与打包发布讲透，卷三就收官了。

想深入的话，从这几个地方入手：

- [pytest 官方文档](https://docs.pytest.org/)
- [Real Python: pytest](https://realpython.com/pytest-python-testing/)
- [Agent 评估入门与实战]({{ '/posts/agent-evals-tutorial/' | relative_url }})——把测试思维延伸到概率性 Agent
