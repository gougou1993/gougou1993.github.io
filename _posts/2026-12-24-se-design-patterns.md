---
title: 设计模式入门
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, 设计模式]
---

这是「软件工程教程系列」卷二第 2 篇。设计模式是对**反复出现的结构问题**的命名解法。学它不是为了往代码里硬塞模式，而是为了认出"这个问题有人解过、有现成名字"，方便沟通与取舍。

## 三大类

| 类别 | 解决什么 | 常见模式 |
| --- | --- | --- |
| 创建型 | 对象怎么创建 | 工厂方法、抽象工厂、单例、建造者、原型 |
| 结构型 | 对象怎么组合 | 适配器、装饰器、代理、外观、组合、桥接、享元 |
| 行为型 | 对象怎么协作与分发职责 | 策略、观察者、命令、模板方法、责任链、状态、迭代器 |

## 创建型：把创建逻辑收起来

### 工厂方法

当创建过程需要条件判断或依赖配置时，把"new 什么"交给工厂：

```python
class ParserFactory:
    @staticmethod
    def create(fmt: str) -> Parser:
        if fmt == "json":
            return JsonParser()
        if fmt == "csv":
            return CsvParser()
        raise ValueError(f"不支持的格式：{fmt}")
```

调用方只声明"我要 json 解析器"，不关心具体类。新增格式时改一处。

### 单例：谨慎使用

保证全局只有一个实例（如配置对象、连接池）。但它引入全局可变状态，让测试变难、隐藏依赖——**多数情况下用依赖注入传一个对象就够了，不需要单例**。

## 结构型：不改接口地组合能力

### 适配器

把不兼容的接口转成调用方期望的接口：

```python
# 老接口返回 dict，新系统期望对象
class LegacyAdapter:
    def __init__(self, legacy_client):
        self._client = legacy_client

    def get_user(self, uid) -> User:
        raw = self._client.fetch(uid)
        return User(**raw)
```

对接第三方库、迁移旧系统时极常见。

### 装饰器

在不改原对象的前提下叠加能力：

```python
# Python 的 @decorator 就是装饰者模式的语法（见 Python 系列）
@retry(times=3)
@log_call
def fetch(url): ...
```

比继承更灵活：日志、重试、缓存、权限可以任意组合，不会组合爆炸。

### 外观（Facade）

给复杂子系统一个简单入口：

```python
class ReportService:
    def generate(self, path):
        data = self.loader.load(path)
        cleaned = self.cleaner.clean(data)
        return self.renderer.render(cleaned)
```

调用方不用知道内部有三个组件。本站的部署 workflow 对外也像一层外观：.build → check → deploy，用户只需 push。

## 行为型：职责怎么分发

### 策略

把可互换的算法封装成对象，运行时选择：

```python
class PricingStrategy:
    def calculate(self, amount): ...

class NormalPricing(PricingStrategy): ...
class VipPricing(PricingStrategy): ...

def checkout(amount, strategy: PricingStrategy):
    return strategy.calculate(amount)
```

比 `if user.level == ...` 的分支更干净，新增策略不动结账逻辑（呼应[开闭原则]({{ '/posts/se-design-principles/' | relative_url }})）。

### 观察者

一个状态变化通知多个订阅者（事件系统、消息推送）。Cordis 的事件机制、前端 DOM 事件、发布订阅都是这一模式。

### 责任链

请求沿一串处理器传递，每个决定"处理还是交给下一个"。中间件（认证 → 日志 → 限流 → 路由）、审批流都是典型。

### 模板方法

固定流程骨架，把个别步骤留给子类实现：

```python
class Report:
    def generate(self):       # 固定流程
        data = self.load()
        result = self.transform(data)
        return self.format(result)

    def load(self): ...       # 子类可覆盖
```

## 模式 vs 语言特性

很多经典模式在动态语言或现代标准库里已经变简单：

| 经典模式 | 现代替代 |
| --- | --- |
| 迭代器 | Python `for` / JS `for...of` 原生协议 |
| 单例 | 模块级对象 + 依赖注入 |
| 简单工厂 | 字典映射函数或类 |
| 观察者 | 原生事件 / 发布订阅库 |
| 装饰器 | Python `@decorator` / 高阶函数 |

**别照着 Java 设计模式书在 Python/JS 里堆类**。先问"语言本身是不是已经解决了"。

## 什么时候不该用模式

| 信号 | 判断 |
| --- | --- |
| 只有一种实现却抽了接口和工厂 | 过度设计，YAGNI |
| 为了"看起来专业"硬套模式名 | 增加阅读成本 |
| 一个简单函数能解决却建了三个类 | KISS 优先 |
| 团队不熟悉该模式 | 沟通成本高于收益 |

**识别模式比应用模式更重要**：能读懂别人代码里的策略/适配器，自己写代码时从最直白的实现开始，等真实复杂度出现再重构进去。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [设计原则]({{ '/posts/se-design-principles/' | relative_url }}) |
| 卷二 · 本篇 | 设计模式入门 |
| 卷二 · 后续 | [架构风格]({{ '/posts/se-architecture-styles/' | relative_url }}) · [API 设计]({{ '/posts/se-api-design/' | relative_url }}) |
| 总览 | [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }}) |
| 导航页 | [软件工程系列]({{ '/se/' | relative_url }}) |

## 小结

- 模式按用途分创建型、结构型、行为型，是**结构问题的命名解法**
- 常用：工厂、适配器、装饰器、外观、策略、观察者、责任链、模板方法
- 很多模式已被语言特性内建，别照搬其他语言的写法
- **先写最简单能工作的代码，复杂度真实出现时再引入模式**
- 识别模式的价值 > 套用模式的数量

下一篇上升到系统层面：架构风格怎么选。

想深入的话，从这几个地方入手：

- [Refactoring Guru: Design Patterns](https://refactoring.guru/design-patterns)
- [Design Patterns（GoF）](https://en.wikipedia.org/wiki/Design_Patterns)
- [Source Making](https://sourcemaking.com/design_patterns)
