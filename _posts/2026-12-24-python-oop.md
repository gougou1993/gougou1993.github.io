---
title: 面向对象编程
date: 2026-12-24 13:40:00 +0800
categories: [技术教程]
tags: [Python, OOP, 类]
---

这是「Python 教程系列」卷一第 5 篇。前面的代码都是"数据 + 操作数据的函数"分开写。面向对象（OOP）把两者封装进**类**：对象既有状态（属性），又有行为（方法）。

Python 支持面向对象，但不强迫你用它——小脚本用函数更简洁，复杂领域模型（如客户端、状态机、资源对象）用类更清晰。

## 类与实例

```python
class Counter:
    def __init__(self, start=0):
        self.value = start

    def inc(self, step=1):
        self.value += step
        return self.value

c = Counter()
print(c.inc())      # 1
print(c.inc(5))     # 6
print(c.value)      # 6
```

- `class` 定义类，`Counter()` 创建实例
- `__init__` 是初始化方法，创建实例时自动调用
- `self` 指向实例本身，访问实例属性和方法都要通过它
- 方法第一个参数必须是 `self`（名字是约定，但几乎没人改）

和 JS 的 `this` 不同，Python 的 `self` 是**显式传入**的，不存在隐式绑定丢失的问题。

## 实例属性 vs 类属性

```python
class Dog:
    species = "Canis familiaris"   # 类属性，所有实例共享

    def __init__(self, name):
        self.name = name           # 实例属性，每个实例独立

a = Dog("Ada")
b = Dog("Bob")
a.species   # 'Canis familiaris'
a.name      # 'Ada'
```

类属性适合放常量或共享默认值；可变对象别放类属性，否则所有实例共享同一份：

```python
# ❌ 所有 Dog 共享同一个列表
class Dog:
    tricks = []

# ✅ 每个实例独立
class Dog:
    def __init__(self):
        self.tricks = []
```

## 继承与方法重写

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        raise NotImplementedError

class Cat(Animal):
    def speak(self):
        return f"{self.name}: meow"

class Dog(Animal):
    def speak(self):
        return f"{self.name}: woof"

for a in [Cat("Mimi"), Dog("Rex")]:
    print(a.speak())
```

- 子类继承父类属性与方法
- 重写同名方法即可定制行为
- `super().__init__(...)` 调用父类初始化

```python
class ColoredDog(Dog):
    def __init__(self, name, color):
        super().__init__(name)
        self.color = color
```

Python 支持多重继承，但复杂度高，大多数场景用组合更稳（见文末）。

## 特殊方法（Dunder Methods）

以双下划线开头结尾的方法，让自定义类融入 Python 语法：

| 方法 | 触发时机 |
| --- | --- |
| `__init__` | 创建实例 |
| `__repr__` | `repr(obj)` / 调试显示 |
| `__str__` | `str(obj)` / `print(obj)` |
| `__len__` | `len(obj)` |
| `__getitem__` | `obj[key]` |
| `__contains__` | `x in obj` |
| `__eq__` | `obj == other` |
| `__call__` | `obj()` |
| `__enter__` / `__exit__` | `with obj:`（卷二第 8 篇） |
| `__iter__` / `__next__` | `for x in obj:`（卷二第 7 篇） |

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):
        return f"Point({self.x}, {self.y})"

    def __eq__(self, other):
        return isinstance(other, Point) and (self.x, self.y) == (other.x, other.y)

p = Point(1, 2)
print(p)          # Point(1, 2)
print(p == Point(1, 2))  # True
```

`__repr__` 面向开发者，应能重建对象；`__str__` 面向用户，注重可读性。只实现一个时优先 `__repr__`。

## @dataclass：省掉样板代码

纯数据类不用手写 `__init__`、`__repr__`、`__eq__`：

```python
from dataclasses import dataclass, field

@dataclass
class User:
    name: str
    age: int
    tags: list[str] = field(default_factory=list)

u = User("Ada", 36)
print(u)               # User(name='Ada', age=36, tags=[])
print(u == User("Ada", 36, []))  # True
```

`field(default_factory=list)` 解决可变默认值问题——每个实例拿到独立列表，与函数里用 `None` 哨兵是同一个道理。

需要不可变对象用 `@dataclass(frozen=True)`（类似具名元组但更灵活）。

## 属性封装与 property

Python 没有 `private` 关键字，靠约定：

- `_name`：内部使用，外部别直接访问
- `__name`：名称改写（name mangling），避免子类冲突，不是真私有

用 `@property` 把方法伪装成属性，能在读写时加校验：

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("低于绝对零度")
        self._celsius = value

    @property
    def fahrenheit(self):
        return self._celsius * 9 / 5 + 32

t = Temperature(25)
t.celsius = 30          # 触发 setter 校验
print(t.fahrenheit)     # 86.0
```

## 组合优于继承

深层继承树难维护，Python 里更推荐组合：把可复用行为做成独立对象，作为属性持有。

```python
class Timer:
    def elapsed(self): ...

class Report:
    def __init__(self):
        self.timer = Timer()   # 组合，而不是继承 Timer

    def run(self):
        self.timer.elapsed()
```

判断标准：**是「是一种」（is-a）用继承，是「有一个」（has-a）用组合**。多数关系其实是"有一个"。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [控制流与函数]({{ '/posts/python-control-flow/' | relative_url }}) |
| 卷一 · 本篇 | 面向对象编程 |
| 卷一 · 后续 | [模块与包]({{ '/posts/python-modules/' | relative_url }}) · 异常处理与调试（待发布） |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**可变类属性共享**。列表、字典等放 `__init__` 里创建，或用 `field(default_factory=...)`。

**`@dataclass` 里用 `tags: list = []`**。会抛 `ValueError`，必须用 `field(default_factory=list)`。

**只实现 `__str__` 不实现 `__repr__`**。调试容器时看到的是难读的默认表示。

**滥用继承**。先想是不是组合关系。

**`__init__` 里写复杂逻辑或 I/O**。让构造函数只做初始化，复杂行为放工厂方法或专门方法。

**用 `__name` 当真私有**。它只是名称改写，仍可访问；靠约定 `_name` 就够了。

## 小结

- `class` 封装状态与行为，`__init__` 初始化，`self` 显式指向实例
- 类属性共享、实例属性独立；**别把可变对象放类属性**
- 特殊方法（dunder）让类融入 `len()`、`[]`、`==`、`with` 等语法
- `@dataclass` 自动生成样板方法，`default_factory` 解决可变默认值
- `@property` 加读写校验；**组合通常优于继承**

下一篇讲异常处理与调试，让出错时程序能优雅应对、快速定位。

想深入的话，从这几个地方入手：

- [Python 官方教程：类](https://docs.python.org/zh-cn/3/tutorial/classes.html)
- [Real Python: Object-Oriented Programming in Python](https://realpython.com/python3-object-oriented-programming/)
- [Python dataclasses 文档](https://docs.python.org/zh-cn/3/library/dataclasses.html)
