---
title: 装饰器与上下文管理器
date: 2026-12-24 13:52:00 +0800
categories: [技术教程]
tags: [Python, 装饰器, 上下文管理器]
---

这是「Python 教程系列」卷二第 2 篇。装饰器（`@decorator`）和上下文管理器（`with`）是 Python 里最优雅的两个协议：前者在不改函数体的前提下增强行为，后者保证资源正确获取与释放。

## 装饰器是什么

函数是一等对象，可以作参数、作返回值。装饰器就是**接收一个函数、返回一个增强版函数**的可调用对象：

```python
def log_call(func):
    def wrapper(*args, **kwargs):
        print(f"调用 {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log_call
def add(a, b):
    return a + b

add(1, 2)
# 调用 add
# 3
```

`@log_call` 等价于 `add = log_call(add)`，只是语法更清晰。

### 保留元信息

上面的 `wrapper` 会丢掉原函数的 `__name__`、`__doc__` 等元信息。用 `functools.wraps` 修复：

```python
from functools import wraps

def log_call(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"调用 {func.__name__}")
        return func(*args, **kwargs)
    return wrapper
```

**写装饰器一律加 `@wraps(func)`**，否则调试、文档生成、测试框架都会认错函数。

## 带参数的装饰器

多一层嵌套即可：

```python
import time
from functools import wraps

def retry(times=3, delay=0.1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(times):
                try:
                    return func(*args, **kwargs)
                except Exception:
                    if attempt == times - 1:
                        raise
                    time.sleep(delay * 2 ** attempt)
        return wrapper
    return decorator

@retry(times=3, delay=0.2)
def unstable_call():
    ...
```

三层结构：`retry(...)` 返回 decorator，decorator 包装 func，wrapper 替代 func。

## 常见内置装饰器

| 装饰器 | 作用 |
| --- | --- |
| `@staticmethod` | 不接收 `self`/`cls` 的类中函数 |
| `@classmethod` | 第一个参数是 `cls` |
| `@property` | 把方法变成属性（卷一第 5 篇） |
| `@functools.lru_cache` | 缓存函数结果 |
| `@functools.cache` | 无参版 `lru_cache(maxsize=None)` |
| `@dataclass` | 自动生成 `__init__` 等方法 |

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)
```

`lru_cache` 要求参数可哈希，且缓存的是返回对象本身——别拿它缓存可变结果再修改。

## 装饰器的典型用途

- 日志、计时、埋点
- 权限检查、参数校验
- 重试、缓存、事务
- 注册插件或路由（如 Web 框架里的 `@app.get("/users")`）

写业务装饰器时记住：**保持原函数签名兼容**（`*args, **kwargs` 转发）、**加 `@wraps`**、**别吞掉异常**。

## 上下文管理器

`with` 语句背后的协议，保证"进入时获取资源，退出时一定释放"：

```python
with open("data.txt", encoding="utf-8") as f:
    text = f.read()
# 离开 with 自动关闭文件，即使中途抛错
```

等价于（但更简洁安全）：

```python
f = open("data.txt", encoding="utf-8")
try:
    text = f.read()
finally:
    f.close()
```

### 自己实现协议

实现 `__enter__` 和 `__exit__` 即可：

```python
class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        self.elapsed = time.perf_counter() - self.start
        print(f"耗时 {self.elapsed:.3f}s")
        return False   # 不吞异常

with Timer() as t:
    do_something()
```

`__exit__` 返回 `True` 会**抑制异常**，通常返回 `False` 让错误继续传播。

### 用 contextlib 简化

不用写类，用 `@contextmanager` 生成器：

```python
from contextlib import contextmanager

@contextmanager
def timer():
    start = time.perf_counter()
    try:
        yield              # with 块在这里执行
    finally:
        print(f"耗时 {time.perf_counter() - start:.3f}s")

with timer():
    do_something()
```

`yield` 前是进入逻辑，`yield` 后是退出逻辑；`try/finally` 保证异常时仍执行清理。

临时抑制异常用 `contextlib.suppress`：

```python
from contextlib import suppress

with suppress(FileNotFoundError):
    os.remove("maybe.txt")
```

比裸 `try/except: pass` 更明确意图。

## 两者结合：带计时的重试

```python
@retry(times=3)
def fetch(url):
    with timer():
        return httpx.get(url, timeout=5).raise_for_status()
```

装饰器管"失败重试"，上下文管理器管"每次执行的计时与资源释放"，职责清晰互不干扰。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [推导式、生成器与迭代器]({{ '/posts/python-generators/' | relative_url }}) |
| 卷二 · 本篇 | 装饰器与上下文管理器 |
| 卷二 · 后续 | 类型注解与静态检查、asyncio（待发布） |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**装饰器忘加 `@wraps(func)`**。丢失 `__name__` 和 `__doc__`，影响调试与框架。

**`__exit__` 返回 `True` 吞掉异常**。除非明确要抑制，否则返回 `False`。

**`@contextmanager` 里不包 `try/finally`**。异常时清理代码不会执行。

**`lru_cache` 用于可变参数或可变返回值**。参数须可哈希，缓存对象别原地改。

**装饰器里吞异常**。会让调用方误以为成功。

**手写 `try/finally` 管资源**。用 `with` 更不易漏。

## 小结

- 装饰器是"接收函数、返回增强函数"的高阶函数，`@` 是语法糖；**一律配 `@wraps`**
- 带参数装饰器多套一层；内置 `lru_cache`、`dataclass`、`property` 都是装饰器
- 上下文管理器实现 `__enter__` / `__exit__`，或用 `@contextmanager` 生成器
- `with` 保证异常时也释放资源，比手写 `try/finally` 更可靠

下一篇讲类型注解与静态检查，给动态类型的 Python 补上编译期保护。

想深入的话，从这几个地方入手：

- [Python 官方教程：装饰器](https://docs.python.org/zh-cn/3/howto/descriptor.html)
- [PEP 343：with 语句](https://peps.python.org/pep-0343/)
- [Real Python: Decorators](https://realpython.com/primer-on-python-decorators/)
