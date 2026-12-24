---
title: 类型注解与静态检查
date: 2026-12-24 13:52:00 +0800
categories: [技术教程]
tags: [Python, 类型注解, mypy]
---

这是「Python 教程系列」卷二第 3 篇。Python 是动态类型语言，运行时才决定类型——灵活，但大型项目里拼错字段名、传错参数往往到线上才炸。类型注解 + 静态检查工具能在运行前拦住这类错误。

## 类型注解基础

```python
def greet(name: str, times: int = 1) -> str:
    return ("Hi, " + name + "\n") * times

count: int = 42
tags: list[str] = ["python", "typing"]
scores: dict[str, float] = {"alice": 90.5}
```

注解**不改变运行时行为**：Python 不会因为你写了 `count: int` 就拒绝 `count = "abc"`。它写给静态检查工具、IDE 和读代码的人看。

和 [TypeScript]({{ '/posts/typescript-basics/' | relative_url }})一样，类型注解是"可选但收益很高"的工程实践。

## 常用类型

| 写法 | 含义 |
| --- | --- |
| `int` / `str` / `bool` / `float` | 基本类型 |
| `list[str]`、`dict[str, int]` | 容器元素类型（3.9+，无需 `typing.List`） |
| `tuple[str, int]` | 固定长度元组 |
| `str \| None` | 可空（3.10+，替代 `Optional[str]`） |
| `int \| str` | 联合类型（替代 `Union[int, str]`） |
| `Any` | 任意类型（尽量少用） |
| `Callable[[int], str]` | 函数类型 |
| `Sequence[str]` | 只读序列接口（比 `list` 更宽松） |

```python
def find(items: list[str], target: str) -> int | None:
    for i, item in enumerate(items):
        if item == target:
            return i
    return None
```

`int | None` 明确告诉调用方"可能找不到"，比返回 `-1` 更不容易误用。

## TypedDict 与 Protocol

**TypedDict** 给字典规定字段：

```python
from typing import TypedDict

class User(TypedDict):
    name: str
    age: int

def show(user: User) -> None:
    print(user["name"], user["age"])
```

**Protocol** 表达结构化接口（鸭子类型的静态版本）：

```python
from typing import Protocol

class Closeable(Protocol):
    def close(self) -> None: ...

def cleanup(resource: Closeable) -> None:
    resource.close()
```

任何有 `close()` 方法的对象都满足 `Closeable`，不需要显式继承。这比 ABC 继承更灵活。

## 泛型

```python
from typing import TypeVar

T = TypeVar("T")

def first(items: list[T]) -> T:
    return items[0]

n = first([1, 2, 3])        # 推导为 int
s = first(["a", "b"])       # 推导为 str
```

3.12+ 支持更简洁的 PEP 695 语法：

```python
def first[T](items: list[T]) -> T:
    return items[0]
```

## 类型收窄

静态检查器能根据判断收窄类型：

```python
def format_age(age: int | str | None) -> str:
    if age is None:
        return "未知"
    if isinstance(age, str):
        return age
    return f"{age} 岁"
```

`isinstance`、`is None`、判别字段都能收窄；`assert` 也可以，但别拿它做运行时校验（卷一第 6 篇讲过 `-O` 会移除）。

## 静态检查工具

| 工具 | 作用 |
| --- | --- |
| `mypy` | 最成熟的类型检查器 |
| `pyright` | 速度快，VS Code Pylance 底层 |
| `ruff` | 极快的 linter + formatter，也支持部分类型规则 |

```bash
uv add --dev mypy ruff
uv run mypy src
uv run ruff check src
uv run ruff format src
```

`pyproject.toml` 里开严格模式：

```toml
[tool.mypy]
strict = true
python_version = "3.12"
```

新项目建议从 `strict` 起步，老项目可逐步收紧。

## 注解不是运行时校验

最容易误解的一点：

```python
def set_age(age: int) -> None:
    print(age)

set_age("不是数字")   # 运行时照常执行，不报错
```

注解只给静态工具看。来自 HTTP 请求、JSON 文件、用户输入的数据，仍需运行时校验（如 Pydantic、msgspec，或手写 `isinstance` 检查）。

> 类比：TypeScript 的 `as` 也不做运行时校验。静态类型与运行时校验是两道不同的防线，都要有。

## 什么时候值得加注解

- **库与公开 API**：强烈建议，注解就是文档
- **团队协作项目**：建议，降低误用
- **一次性小脚本**：可不加，别为几行代码引入检查流程

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [装饰器与上下文管理器]({{ '/posts/python-decorators/' | relative_url }}) |
| 卷二 · 本篇 | 类型注解与静态检查 |
| 卷二 · 下一篇 | 异步编程：asyncio（待发布） |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**以为注解会在运行时报错**。需要运行时校验用 Pydantic 或显式检查。

**用 `list` 不带元素类型**。检查器无从判断，`list[Any]` 等于放弃检查。

**滥用 `Any`**。它像病毒一样传染，能用 `object` + 收窄就别用 `Any`。

**`Optional` / `Union` 旧写法**。3.10+ 用 `X | None`、`X | Y` 更简洁。

**`TypedDict` 当运行时校验**。它只影响静态检查。

**不把检查工具接进 CI**。本地忘了跑，错误还是会合并（卷三会讲 CI）。

## 小结

类型注解给动态类型的 Python 补上编译期保护：

- 注解不参与运行时，只服务静态检查、IDE 和文档
- 现代写法：`list[str]`、`dict[str, int]`、`int | None`、泛型 `list[T]`
- `TypedDict` 规范字典结构，`Protocol` 表达结构化接口
- `mypy` / `pyright` 做类型检查，`ruff` 做 lint 与格式化
- **注解 ≠ 运行时校验**，外部输入仍需 Pydantic 等验证

下一篇讲 Python 的异步编程 `asyncio`，和[ JavaScript 的异步模型]({{ '/posts/javascript-event-loop/' | relative_url }})对照着看会更有意思。

想深入的话，从这几个地方入手：

- [PEP 484：类型注解](https://peps.python.org/pep-0484/)
- [mypy 文档](https://mypy.readthedocs.io/)
- [ruff 文档](https://docs.astral.sh/ruff/)
