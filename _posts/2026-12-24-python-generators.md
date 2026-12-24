---
title: 推导式、生成器与迭代器
date: 2026-12-24 13:52:00 +0800
categories: [技术教程]
tags: [Python, 生成器, 推导式]
---

这是「Python 教程系列」卷二第 1 篇。Python 里处理集合最优雅、也最能体现"地道 Python"的，就是推导式与生成器。它们让代码更短，还能在处理大数据时把内存占用压到极低。

## 推导式

推导式（comprehension）用一行表达式从可迭代对象构建新容器：

```python
nums = [1, 2, 3, 4, 5]

squares = [x * x for x in nums]              # [1, 4, 9, 16, 25]
evens = [x for x in nums if x % 2 == 0]      # [2, 4]
labels = {x: f"n{x}" for x in nums}          # {1: 'n1', ...}
unique_sq = {x * x for x in nums}            # 集合推导式
```

带条件表达式：

```python
["even" if x % 2 == 0 else "odd" for x in nums]
```

嵌套循环：

```python
pairs = [(x, y) for x in [1, 2] for y in "ab"]
# [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]
```

推导式清晰时很好用，但**别套三层以上**——可读性会急剧下降，改回普通循环。

## 迭代协议：迭代器与可迭代对象

先分清两个词：

- **可迭代对象（iterable）**：能用 `for` 遍历的对象，如 `list`、`dict`、`str`、`range`。实现 `__iter__()`
- **迭代器（iterator）**：有状态、能逐个产出元素的对象。实现 `__iter__()` 和 `__next__()`

```python
nums = [1, 2, 3]
it = iter(nums)
next(it)   # 1
next(it)   # 2
next(it)   # 3
next(it)   # StopIteration
```

`for x in nums` 背后就是 `iter(nums)` 再反复 `next()`，遇到 `StopIteration` 结束。

关键区别：迭代器是**一次性**的，走完就空了；列表可以反复遍历。

```python
it = iter([1, 2])
list(it)   # [1, 2]
list(it)   # [] ← 已经耗尽
```

## 生成器函数

`yield` 让函数变成**生成器**：调用时不立即执行，每次 `next()` 才产出下一个值并暂停。

```python
def count_up(n):
    for i in range(n):
        yield i

gen = count_up(3)
next(gen)   # 0
next(gen)   # 1
list(gen)   # [2] ← 从暂停处继续
```

内存对比：

```python
# ❌ 一次性构造 1000 万个整数，占几百 MB
def big_list():
    return [i for i in range(10_000_000)]

# ✅ 几乎不占额外内存，按需产出
def big_gen():
    for i in range(10_000_000):
        yield i
```

生成器是**惰性求值**的：只在需要时计算下一项。适合大文件、无限序列、管道处理。

### 生成器表达式

把列表推导式的 `[]` 换成 `()` 就是生成器表达式：

```python
sum(x * x for x in range(1_000_000))
```

不创建中间列表，直接流式 summations。函数只有一个参数时外层括号可省。

## 实战：逐行读大文件

```python
def read_large_log(path):
    with open(path, encoding="utf-8") as f:
        for line in f:                 # 文件对象本身就是迭代器，逐行读
            if "ERROR" in line:
                yield line.strip()

for line in read_large_log("access.log"):
    print(line)
```

即使日志几个 GB，内存占用也只与单行长度相关。这和 [JavaScript 的 Stream]({{ '/posts/javascript-streams/' | relative_url }})是同一个思路在不同语言里的体现。

## 生成器管道

把多个生成器串起来，形成清晰的数据处理流水线：

```python
def read_lines(path):
    with open(path, encoding="utf-8") as f:
        yield from f                  # 委托给另一个可迭代对象

def strip_lines(lines):
    for line in lines:
        yield line.strip()

def non_empty(lines):
    for line in lines:
        if line:
            yield line

pipeline = non_empty(strip_lines(read_lines("data.txt")))
for line in pipeline:
    print(line)
```

`yield from` 把迭代委托给子生成器，省掉手写 `for x in sub: yield x`。

每一步只处理当前一行，整体内存恒定——这就是迭代器的威力。

## itertools 与 collections 的助力

标准库里已有大量现成迭代器工具：

```python
import itertools

itertools.islice(gen, 10)          # 取前 10 项，不耗尽生成器
itertools.chain([1, 2], [3, 4])    # 拼接多个可迭代对象
itertools.groupby(items, key=...)  # 按 key 分组（需先排序）
```

`collections.Counter` 做词频统计只需一行：

```python
from collections import Counter
Counter(text.split()).most_common(3)
```

卷三第 12 篇会系统介绍标准库。

## 惰性求值的两个注意点

**生成器只能遍历一次**：

```python
gen = (x * 2 for x in [1, 2, 3])
list(gen)   # [2, 4, 6]
list(gen)   # []，需要重新创建
```

**惰性意味着错误延迟暴露**：生成器定义里的异常在迭代时才抛出，不在调用时。调试时记得消费生成器才能触发问题。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 本篇 | 推导式、生成器与迭代器 |
| 卷二 · 后续 | [装饰器与上下文管理器]({{ '/posts/python-decorators/' | relative_url }}) · 类型注解 · asyncio（待发布） |
| 卷一 · 前篇 | [异常处理与调试]({{ '/posts/python-errors/' | relative_url }}) |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**生成器当列表反复用**。耗尽后为空，需要多次遍历就 `list(gen)` 或重新创建。

**推导式套太深**。三层以上改回循环，可读性好得多。

**以为 `yield` 立刻执行**。生成器函数体在第一次 `next()` 时才运行。

**大文件用 `readlines()`**。一次性读进内存，改成逐行迭代或生成器。

**用 `len(gen)`**。生成器没有长度，需计数用 `sum(1 for _ in gen)`。

## 小结

- 推导式一行构建 list/dict/set，简洁但别嵌套过深
- 可迭代对象实现 `__iter__`，迭代器还实现 `__next__` 且一次性
- `yield` 把函数变成生成器，惰性产出、内存极低
- 生成器表达式 `(...)` 与 `yield from` 让流式管道写起来很自然
- 处理大文件与大数据集时，优先生成器而非一次性构造列表

下一篇讲装饰器与上下文管理器——Python 里另外两个"语法糖背后有协议"的代表特性。

想深入的话，从这几个地方入手：

- [Python 官方教程：迭代器与生成器](https://docs.python.org/zh-cn/3/tutorial/classes.html#iterators)
- [Real Python: Generators in Python](https://realpython.com/python-generators/)
- [PEP 289：生成器表达式](https://peps.python.org/pep-0289/)
