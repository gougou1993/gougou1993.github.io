---
title: Python 入门与实战：变量、类型与基本语法
date: 2026-12-24 13:40:00 +0800
categories: [技术教程]
tags: [Python, 基础]
---

这是「Python 教程系列」卷一第一篇。假定你已经装好 Python 3（没装先看 [uv 入门与实战]({{ '/posts/uv-tutorial/' | relative_url }})，它能顺便管理 Python 版本）。这篇讲语言最底层的一块：运行方式、变量、基本类型、字符串与输入输出。

## 运行 Python

建一个 `hello.py`：

```python
print("Hello, Python!")
```

运行：

```bash
python hello.py
```

直接敲 `python` 进入交互式解释器，适合试一行看一行。

Python 是**解释执行**的：源文件由解释器逐行编译成字节码再执行。不需要手动编译，也没有 `main` 函数作为强制入口——文件从上往下运行。

## 缩进与注释

Python 用**缩进**表示代码块，不用大括号：

```python
if 3 > 2:
    print("成立")
    print("还在 if 里")
print("回到外层")
```

- 同一代码块缩进必须一致，通常 4 个空格
- 不要混用 Tab 和空格（会报 `TabError`）
- `#` 开始单行注释

这是 Python 最具辨识度的语法：把"代码结构"直接写在版面上，逼着代码保持整齐。

## 变量与动态类型

```python
name = "Ada"
age = 36
active = True

age = 37          # 同一个变量可以换类型（不推荐）
age = "thirty"    # 合法，但会让读者困惑
```

Python 变量**不需要声明类型**，但每个对象都有确切类型：

```python
type(42)      # <class 'int'>
type("hi")    # <class 'str'>
```

动态类型带来了灵活，也意味着拼错字段名、传错类型往往到运行时才发现——卷二第 9 篇讲类型注解与静态检查怎么补上这块。

命名约定：

- 变量与函数用 `snake_case`
- 常量用 `UPPER_CASE`
- 私有属性以 `_` 开头（约定，非强制）

## 基本数据类型

| 类型 | 例子 | 说明 |
| --- | --- | --- |
| `int` | `42`、`-7` | 任意精度整数 |
| `float` | `3.14`、`1e-3` | 双精度浮点 |
| `bool` | `True`、`False` | 注意首字母大写 |
| `str` | `"hi"`、`'hi'` | 不可变文本 |
| `None` | `None` | 空值，首字母大写 |

### 数字

```python
7 / 2      # 3.5，真除法
7 // 2     # 3，整除
7 % 2      # 1，取余
2 ** 10    # 1024，幂
```

`int` 是任意精度，不像 JS 那样有 `Number.MAX_SAFE_INTEGER` 的精度陷阱。

### 布尔与真值

以下值为 falsy：

```python
False, None, 0, 0.0, "", [], {}, (), set()
```

其余基本都是 truthy。判断列表是否非空直接 `if items:`，比 `len(items) > 0` 更地道。

### 字符串

```python
s = "Hello, Python"
s.upper()          # "HELLO, PYTHON"
s.strip()          # 去首尾空白
s.replace("o", "0")
"Py" in s          # True
s.split(", ")      # ["Hello", "Python"]
", ".join(["a", "b"])  # "a, b"
```

字符串是**不可变**的：所有"修改"方法都返回新字符串，原串不变。

### f-string

```python
name = "Ada"
age = 36
print(f"{name} is {age} years old")
print(f"{age / 12:.1f} years")   # 格式化：保留 1 位小数
```

f-string 是格式化字符串的首选，比 `%` 和 `.format()` 更清晰高效。

## 输入输出

```python
name = input("你的名字：").strip()
print(f"你好，{name}！")
```

`input()` 总是返回字符串，要数字得自己转换：

```python
age = int(input("年龄："))
```

转换失败会抛 `ValueError`，需要处理时见卷一第 6 篇的异常处理。

`print` 支持多参数与分隔符：

```python
print("a", "b", "c", sep="-")   # a-b-c
```

## 可变与不可变（先埋个伏笔）

```python
a = [1, 2]
b = a
b.append(3)
print(a)   # [1, 2, 3] —— a 和 b 指向同一个列表
```

Python 变量是**对象的引用**。赋值不复制对象；`int`、`str`、`tuple` 不可变，`list`、`dict`、`set` 可变。这个区别在卷一第 2 篇和第二篇函数参数里会反复出现，是 Python 最容易踩的坑之一。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 本篇 | Python 入门与实战：变量、类型与基本语法 |
| 卷一 · 后续 | [数据结构]({{ '/posts/python-data-structures/' | relative_url }}) · [模块与包]({{ '/posts/python-modules/' | relative_url }}) |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**混用 Tab 和空格缩进**。统一 4 个空格，编辑器开"Tab 转空格"。

**`True`/`False`/`None` 写成小写**。Python 首字母必须大写，和 JS 的 `true`/`null` 不同。

**以为 `7 / 2` 等于 3**。真除法返回 float，整除才用 `//`。

**忘记字符串不可变**。`s.replace(...)` 返回新串，要赋值回去。

**`input()` 当数字用**。它总返回 `str`，需 `int()` / `float()` 转换。

## 小结

- Python 用缩进组织代码块，解释执行，无需手动编译
- 变量是对象引用，动态类型；`int` 任意精度，`bool` 是 `True`/`False`，空值是 `None`
- 字符串不可变，`f-string` 是格式化首选
- `input()` 返回字符串；可变对象赋值共享引用，要留意

下一篇把四种核心数据结构讲透：列表、元组、字典、集合。

想深入的话，从这几个地方入手：

- [Python 官方教程](https://docs.python.org/zh-cn/3/tutorial/introduction.html)
- [Python for Beginners](https://www.python.org/about/gettingstarted/)
- [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }})
