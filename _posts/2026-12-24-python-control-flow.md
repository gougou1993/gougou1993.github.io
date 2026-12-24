---
title: 控制流与函数
date: 2026-12-24 13:40:00 +0800
categories: [技术教程]
tags: [Python, 函数, 控制流]
---

这是「Python 教程系列」卷一第 3 篇。前面讲了数据与模块，这篇把逻辑组织起来：条件判断、循环、函数定义与参数机制，以及 Python 里最容易踩的可变默认参数陷阱。

## 条件判断

```python
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
else:
    grade = "C"
```

Python 没有 `switch`，多分支用 `elif` 链或字典映射（更简洁）：

```python
def choose(option):
    return {
        "start": start,
        "stop": stop,
    }.get(option, unknown)
```

### 三元表达式

```python
status = "通过" if score >= 60 else "未通过"
```

只适合简单二选一，别套多层。

## 循环

### for 与可迭代对象

```python
for item in [1, 2, 3]:
    print(item)

for key, value in {"a": 1, "b": 2}.items():
    print(key, value)

for i, ch in enumerate("abc"):
    print(i, ch)   # 0 a / 1 b / 2 c

for a, b in zip([1, 2], ["x", "y"]):
    print(a, b)    # 1 x / 2 y
```

`enumerate` 拿下标，`zip` 并行遍历，`reversed` 反向遍历——比手写 `range(len(seq))` 更地道。

### range

```python
range(5)          # 0,1,2,3,4
range(1, 5)       # 1,2,3,4
range(0, 10, 2)   # 0,2,4,6,8
```

`range` 是惰性序列，不一次性生成所有数，大循环也省内存。

### while 与循环控制

```python
n = 0
while n < 5:
    n += 1
    if n == 2:
        continue
    if n == 4:
        break
    print(n)
```

`continue` 跳到下一轮，`break` 结束循环。

### for...else

Python 特有的语法：`else` 在循环**正常结束**（没被 `break` 打断）时执行：

```python
for x in items:
    if x == target:
        print("找到了")
        break
else:
    print("没找到")
```

适合"搜索，找不到就做某件事"的场景，省掉一个标志变量。

## 函数基础

```python
def greet(name, greeting="Hello"):
    """返回一句问候语。"""
    return f"{greeting}, {name}!"

print(greet("Ada"))
print(greet("Ada", "Hi"))
print(greet(name="Ada", greeting="Hey"))  # 关键字参数
```

- `def` 定义函数，文档字符串（docstring）放首行，供 `help()` 与 IDE 使用
- 没写 `return` 时默认返回 `None`
- 关键字参数让调用更清晰，尤其参数多的时候

### 参数类型

```python
def f(a, b=10, *args, **kwargs):
    print(a, b, args, kwargs)

f(1)                       # a=1, b=10, args=(), kwargs={}
f(1, 2, 3, 4, x=5)         # a=1, b=2, args=(3,4), kwargs={'x':5}
```

| 写法 | 含义 |
| --- | --- |
| `a` | 位置或关键字参数 |
| `b=10` | 默认参数 |
| `*args` | 收集多余位置参数为元组 |
| `**kwargs` | 收集多余关键字参数为字典 |

仅关键字参数用 `*` 分隔：

```python
def connect(host, *, timeout=5, retries=3):
    ...

connect("localhost", timeout=10)   # ✅
connect("localhost", 10)           # ❌ 位置参数不允许
```

让布尔开关类参数强制用关键字传，能避免 `connect("localhost", True, False)` 这种读不懂的调用。

## 可变默认参数陷阱

这是 Python 最经典的坑：

```python
# ❌ 默认列表在 def 执行时只创建一次，所有调用共享
def add(item, bucket=[]):
    bucket.append(item)
    return bucket

print(add("a"))  # ['a']
print(add("b"))  # ['a', 'b']  ← 不是 ['b']！

# ✅ 用 None 作哨兵
def add(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

原因：Python 默认参数值在**函数定义时**求值，不是每次调用时求值。任何可变对象（`[]`、`{}`、`set()`）作默认值都有这个问题。

## 作用域与 LEGB

查找变量按 LEGB 顺序：

```text
Local（函数内） → Enclosing（外层函数） → Global（模块级） → Built-in（内置）
```

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        print(x)   # 'enclosing'
    inner()
```

函数内给变量赋值会创建局部变量。想修改外层变量需要声明：

```python
count = 0
def inc():
    global count
    count += 1

def outer():
    total = 0
    def inner():
        nonlocal total
        total += 1
    inner()
    return total
```

`global` / `nonlocal` 尽量少用——依赖外部可变状态会让函数难测。优先通过参数和返回值传递数据。

## lambda 与高阶函数

```python
square = lambda x: x * x

nums = [3, 1, 2]
sorted(nums, key=lambda x: -x)      # [3, 2, 1]
list(filter(lambda x: x > 1, nums)) # [3, 2]
list(map(lambda x: x * 2, nums))    # [6, 2, 4]
```

现代 Python 里，简单变换通常用推导式或生成器（卷二第 7 篇）更清晰，lambda 主要用作 `sorted(key=...)` 这类短回调。

## 一个常见坑：闭包捕获循环变量

```python
funcs = []
for i in range(3):
    funcs.append(lambda: i)

print([f() for f in funcs])  # [2, 2, 2]，不是 [0, 1, 2]
```

lambda 捕获的是变量 `i` 本身，循环结束后 `i` 已是 2。修法是用默认参数绑定当前值：

```python
funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])  # [0, 1, 2]
```

## 实战：写一个带重试的调用器

把条件、循环、函数、默认参数合起来：

```python
import time

def call_with_retry(func, *, retries=2, delay=0.1, should_retry=None):
    """调用 func，失败时按次数重试；should_retry 决定哪些异常值得重试。"""
    if should_retry is None:
        should_retry = lambda exc: True
    last_error = None
    for attempt in range(retries + 1):
        try:
            return func()
        except Exception as exc:
            last_error = exc
            if attempt >= retries or not should_retry(exc):
                raise
            time.sleep(delay * 2 ** attempt)
    raise last_error
```

注意 `should_retry=None` 而非 `should_retry=lambda exc: True`——又避开了可变默认参数那类问题。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [数据结构]({{ '/posts/python-data-structures/' | relative_url }}) |
| 卷一 · 本篇 | 控制流与函数 |
| 卷一 · 后续 | [模块、包与导入机制]({{ '/posts/python-modules/' | relative_url }}) · 面向对象（待发布） |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**可变对象作默认参数**。用 `None` 做哨兵，在函数体内创建。

**用 `range(len(seq))` 遍历**。需要下标用 `enumerate`，配对用 `zip`。

**函数内修改全局/外层变量**。优先用参数与返回值，避免 `global` / `nonlocal`。

**lambda 捕获循环变量**。用默认参数 `lambda i=i: i` 绑定。

**滥用 `global` 隐藏副作用**。函数应尽量无副作用、可独立测试。

**`for...else` 里的 `else` 理解成"否则"**。它是"循环没被 break 打断时执行"。

## 小结

- 条件用 `if/elif/else`；多分支映射可用字典，简单二选一用三元表达式
- 遍历优先 `for` + `enumerate` / `zip`；`range` 惰性省内存
- 函数参数支持默认值、`*args`、`**kwargs`、仅关键字参数
- **默认参数用 `None`，绝不用可变对象**
- 作用域按 LEGB 查找；少用 `global`/`nonlocal`

下一篇讲面向对象，把数据与操作数据的方法封装在一起。

想深入的话，从这几个地方入手：

- [Python 官方教程：控制流](https://docs.python.org/zh-cn/3/tutorial/controlflow.html)
- [Real Python: Defining Functions](https://realpython.com/defining-your-own-python-function/)
- [Python 默认参数陷阱](https://docs.python-guide.org/writing/gotchas/#mutable-default-arguments)
