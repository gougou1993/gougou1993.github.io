---
title: 异常处理与调试
date: 2026-12-24 13:40:00 +0800
categories: [技术教程]
tags: [Python, 异常, 调试]
---

这是「Python 教程系列」卷一第 6 篇，也是卷一收官。程序出错是常态，关键是让错误**响亮、可定位、可恢复**，而不是静默吞掉或炸出一堆看不懂的堆栈。

## try / except / else / finally

```python
try:
    n = int(input("输入一个整数："))
except ValueError as exc:
    print(f"输入不合法：{exc}")
else:
    print(f"平方是 {n ** 2}")
finally:
    print("总是执行")
```

四块职责：

| 块 | 何时执行 |
| --- | --- |
| `try` | 可能出错的代码 |
| `except` | 捕获指定异常 |
| `else` | `try` 没出错时执行 |
| `finally` | 无论成功失败都执行，适合释放资源 |

`else` 的价值：把"成功后的处理"和"可能出错的代码"分开，避免 `except` 里没捕获到的异常被误当成成功逻辑的一部分。

### 用 with 替代手写 finally

```python
# ❌ 容易忘关闭
f = open("data.txt")
try:
    text = f.read()
finally:
    f.close()

# ✅ 自动关闭，即使中途抛错
with open("data.txt", encoding="utf-8") as f:
    text = f.read()
```

`with` 依赖上下文管理器协议，卷二第 8 篇会讲怎么自己实现。

## 捕获特定异常

```python
try:
    data = json.loads(text)
except json.JSONDecodeError as exc:
    raise ValueError("配置文件不是合法 JSON") from exc
```

几个要点：

- **别裸写 `except:`**，它会连 `KeyboardInterrupt`、`SystemExit` 一起吞掉，连 Ctrl+C 都停不下来
- **别一上来 `except Exception:` 全兜**，只捕你能处理的类型
- `raise ... from exc` 保留原始异常链，traceback 会显示"直接原因"，排查时很关键
- 不该处理的异常让它继续冒泡，在边界统一处理

## 常见内置异常

| 异常 | 场景 |
| --- | --- |
| `ValueError` | 类型对但值不对，如 `int("abc")` |
| `TypeError` | 类型不对，如 `"a" + 1` |
| `KeyError` | 字典缺键 |
| `IndexError` | 列表下标越界 |
| `FileNotFoundError` | 文件不存在 |
| `ZeroDivisionError` | 除以零 |
| `AttributeError` | 对象没有该属性 |
| `ImportError` / `ModuleNotFoundError` | 导入失败 |

Python 的异常有继承层次，例如 `FileNotFoundError` 是 `OSError` 的子类，可以按合适的粒度捕获。

## 自定义异常

业务错误定义自己的异常类，带稳定信息：

```python
class AppError(Exception):
    """应用错误基类。"""
    code = "APP_ERROR"

class ConfigError(AppError):
    code = "CONFIG_ERROR"

def load_config(path):
    try:
        with open(path, encoding="utf-8") as f:
            return json.load(f)
    except (OSError, json.JSONDecodeError) as exc:
        raise ConfigError(f"无法加载配置：{path}") from exc
```

上层可以按 `except AppError` 统一处理，也能按 `ConfigError` 细分。这和 [Agent Tools 教程]({{ '/posts/agent-tools-tutorial/' | relative_url }})里"错误带稳定 code"的原则一致。

## 不要静默吞错

```python
# ❌ 错误被吞，程序带着坏状态继续跑
try:
    send_email(addr)
except Exception:
    pass
```

正当处理方式只有三种：

1. **能恢复就恢复**：补默认值、重试、走降级路径
2. **不能处理就包装重抛**：加上下文 `raise ConfigError(...) from exc`
3. **顶层统一兜底**：入口记录日志，向用户展示友好信息

## 调试工具

### pdb 交互式调试

在代码里插一行：

```python
breakpoint()   # 3.7+，等价于 import pdb; pdb.set_trace()
```

运行到此处会进入交互调试器：

| 命令 | 作用 |
| --- | --- |
| `p expr` | 打印表达式值 |
| `n` | 下一行（不进入函数） |
| `s` | 单步进入函数 |
| `c` | 继续运行 |
| `l` | 显示当前代码上下文 |
| `q` | 退出 |

也可以命令行启动：`python -m pdb script.py`。IDE（VS Code、PyCharm）的断点调试底层类似，但界面更直观。

### traceback 与日志

```python
import traceback
traceback.print_exc()   # 打印完整堆栈，适合日志记录
```

生产代码用 `logging.exception("处理失败")` 记录错误并自动附带堆栈，比 `print` 更可控（卷三第 12 篇细讲 `logging`）。

### 断言

```python
def average(nums):
    assert len(nums) > 0, "不能对空列表求平均"
    return sum(nums) / len(nums)
```

`assert` 适合检查"理论上不可能发生"的内部不变量。**别用它做用户输入校验**——`python -O` 会移除所有断言。

## 异常处理实战：带错误分类的下载器

```python
import httpx

class DownloadError(Exception):
    pass

def download(url, dest, *, timeout=10):
    try:
        resp = httpx.get(url, timeout=timeout, follow_redirects=True)
        resp.raise_for_status()          # 4xx/5xx 抛 HTTPStatusError
    except httpx.TimeoutException as exc:
        raise DownloadError(f"下载超时：{url}") from exc
    except httpx.HTTPStatusError as exc:
        raise DownloadError(f"HTTP {exc.response.status_code}：{url}") from exc
    except httpx.RequestError as exc:
        raise DownloadError(f"网络错误：{url}") from exc

    with open(dest, "wb") as f:
        f.write(resp.content)
    return dest
```

按异常类型分别给出可操作信息，调用方知道是超时、状态码还是网络故障，也方便决定是否重试（呼应[并发实战]({{ '/posts/javascript-concurrency-tool/' | relative_url }})里的重试策略）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [面向对象编程]({{ '/posts/python-oop/' | relative_url }}) |
| 卷一 · 本篇 | 异常处理与调试 |
| 卷二 · 下一篇 | 推导式、生成器与迭代器（待发布） |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

> 卷一六篇到此全部完成：基础语法 → 数据结构 → 控制流与函数 → 模块与包 → 面向对象 → 异常处理。

## 踩坑与最佳实践

**裸 `except:` 或 `except Exception: pass`**。吞掉错误和中断信号，别这么写。

**`raise` 不带 `from` 丢掉原始异常**。包装异常时用 `raise NewError(...) from exc` 保留异常链。

**用 `assert` 校验用户输入**。`-O` 模式会移除断言。

**`finally` 里 `return`**。会覆盖 `try` / `except` 的返回值或异常。

**手写 `try/finally` 关文件**。用 `with` 更简洁可靠。

**只打印 `str(exc)` 不记录堆栈**。用 `logging.exception()` 或 `traceback.print_exc()`。

## 小结

异常处理的目标不是"不报错"，而是**让错误在正确的层级被正确对待**：

- `try / except / else / finally` 各司其职，资源清理用 `with`
- 只捕获能处理的异常，包装重抛用 `raise ... from exc` 保留异常链
- 自定义异常带清晰语义，绝不静默吞错
- 调试用 `breakpoint()` 进 pdb，生产用 `logging.exception()` 记堆栈

卷一「语言核心」六篇全部完成。卷二进入 Python 真正有特色的进阶特性：生成器、装饰器、类型注解与 asyncio。

想深入的话，从这几个地方入手：

- [Python 官方教程：异常](https://docs.python.org/zh-cn/3/tutorial/errors.html)
- [Real Python: Python Exceptions](https://realpython.com/python-exceptions/)
- [pdb 文档](https://docs.python.org/zh-cn/3/library/pdb.html)
