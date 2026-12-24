---
title: 数据结构：列表、元组、字典与集合
date: 2026-12-24 13:40:00 +0800
categories: [技术教程]
tags: [Python, 数据结构]
---

这是「Python 教程系列」卷一第 2 篇。上一篇提到变量是对象引用、可变与不可变有别。这篇把 Python 最常用的四种内置容器讲透，它们几乎出现在每一行 Python 代码里。

## 一览

| 类型 | 是否有序 | 可变 | 元素可否重复 | 典型用途 |
| --- | --- | --- | --- | --- |
| `list` | 是 | 是 | 是 | 有序序列，增删改 |
| `tuple` | 是 | 否 | 是 | 固定记录、函数多返回值 |
| `dict` | 是（3.7+ 保插入序） | 是 | 键不可重复 | 键值映射 |
| `set` | 否 | 是 | 否 | 去重、集合运算、成员判断 |

## 列表（list）

```python
nums = [1, 2, 3]
nums.append(4)          # 尾部追加
nums.insert(0, 0)       # 指定位置插入（较慢）
nums.pop()              # 弹出尾部
nums.remove(2)          # 删除第一个匹配值
nums[0] = 10            # 按下标修改
len(nums)               # 长度
```

### 切片

```python
a = [0, 1, 2, 3, 4, 5]
a[1:4]      # [1, 2, 3]，左闭右开
a[:3]       # [0, 1, 2]
a[3:]       # [3, 4, 5]
a[::2]      # [0, 2, 4]，步长 2
a[::-1]     # [5, 4, 3, 2, 1, 0]，反转
```

切片返回**新列表**，不修改原列表。

### 常用方法

```python
nums = [3, 1, 2]
nums.sort()            # 原地排序，返回 None
sorted(nums)           # 返回新列表，不改原列表
nums.reverse()         # 原地反转
nums.count(2)          # 计数
nums.index(2)          # 首次出现的下标
```

注意 `list.sort()` 返回 `None`（原地操作），写成 `nums = nums.sort()` 会把变量变成 `None`。

### 引用与复制

```python
a = [1, 2]
b = a                  # 同一个对象
b.append(3)
print(a)               # [1, 2, 3]

c = a.copy()           # 浅拷贝
d = list(a)            # 浅拷贝
e = a[:]               # 浅拷贝
```

嵌套列表时浅拷贝仍共享内层对象，需要深拷贝用 `copy.deepcopy()`。

## 元组（tuple）

```python
point = (3, 4)
x, y = point           # 解包
name, age = ("Ada", 36)
```

元组不可变，适合：

- 不该被修改的固定记录（坐标、RGB 值）
- 函数返回多个值（底层就是元组）
- 作为字典的键（列表不能当键）

```python
def min_max(nums):
    return min(nums), max(nums)

lo, hi = min_max([3, 1, 5])
```

定义单元素元组要加逗号：`(1,)`；`(1)` 只是括号包着的整数。

## 字典（dict）

```python
user = {"name": "Ada", "age": 36}
user["city"] = "London"       # 新增
user["age"] = 37              # 修改
del user["city"]              # 删除
```

访问不存在的键会抛 `KeyError`，安全访问用 `get`：

```python
user.get("email")             # 不存在返回 None
user.get("email", "未填写")   # 指定默认值
```

### 常用操作

```python
user.keys()       # 键视图
user.values()     # 值视图
user.items()      # (键, 值) 对视图
"name" in user    # 判断键是否存在，O(1)

for k, v in user.items():
    print(k, v)
```

### 合并

```python
merged = {**user, "active": True}     # 3.5+
merged = user | {"active": True}      # 3.9+
```

字典的键必须是**可哈希**对象（不可变）：字符串、数字、元组可以，列表、字典不行。

## 集合（set）

```python
tags = {"python", "js"}
tags.add("go")
tags.discard("js")        # 不存在也不报错
"python" in tags          # True，O(1)
```

去重与集合运算：

```python
unique = list(set([1, 2, 2, 3]))  # [1, 2, 3]（顺序不保证）

a = {1, 2, 3}
b = {3, 4, 5}
a | b     # 并集 {1, 2, 3, 4, 5}
a & b     # 交集 {3}
a - b     # 差集 {1, 2}
a ^ b     # 对称差 {1, 2, 4, 5}
```

需要去重又想保留顺序，用 `dict.fromkeys(items)`（3.7+ 保序）：

```python
ordered_unique = list(dict.fromkeys([3, 1, 3, 2]))  # [3, 1, 2]
```

## 可变默认参数陷阱（提前预警）

函数定义里别用可变对象当默认参数：

```python
# ❌ 默认列表在定义时只创建一次，多次调用共享
def add_item(item, bucket=[]):
    bucket.append(item)
    return bucket

# ✅
def add_item(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

卷一第 3 篇讲函数时会详细解释。

## 实战：词频统计

把字典与集合操作合起来，写一段常见的文本处理：

```python
text = "python is great and python is simple"
stopwords = {"is", "and"}

counts = {}
for word in text.split():
    if word in stopwords:
        continue
    counts[word] = counts.get(word, 0) + 1

for word, count in sorted(counts.items(), key=lambda x: -x[1]):
    print(f"{word}: {count}")
```

输出：

```text
python: 2
great: 1
simple: 1
```

`sorted(..., key=...)` 按指定规则排序，卷二还会介绍更简洁的 `Counter` 和推导式写法。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [变量、类型与基本语法]({{ '/posts/python-basics/' | relative_url }}) |
| 卷一 · 本篇 | 数据结构：列表、元组、字典与集合 |
| 卷一 · 后续 | [模块、包与导入机制]({{ '/posts/python-modules/' | relative_url }}) |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**`nums = nums.sort()`**。原地方法返回 `None`，要新列表用 `sorted(nums)`。

**`b = a` 当复制**。那是共享引用，要复制用 `copy()` 或切片。

**用列表当字典键**。不可哈希，会抛 `TypeError`；用元组代替。

**字典访问不存在的键不处理**。用 `get()` 给默认值，或先 `in` 判断。

**单元素元组忘逗号**。`(1,)` 才是元组，`(1)` 是整数。

**嵌套结构用浅拷贝**。浅拷贝只拷外层，深拷贝用 `copy.deepcopy()`。

## 小结

四种容器各有明确分工：

- **list**：有序可变序列，切片强大，注意原地方法与引用
- **tuple**：不可变有序记录，可作字典键，支撑多返回值
- **dict**：键值映射，查询 O(1)，3.7+ 保插入序
- **set**：无序不重复，去重与集合运算，查询 O(1)

选对容器，代码会更简洁也更快。下一篇讲控制流与函数，把这些容器真正用起来。

想深入的话，从这几个地方入手：

- [Python 官方教程：数据结构](https://docs.python.org/zh-cn/3/tutorial/datastructures.html)
- [Real Python: Lists and Tuples](https://realpython.com/python-lists-tuples/)
- [Real Python: Dictionaries](https://realpython.com/python-dicts/)
