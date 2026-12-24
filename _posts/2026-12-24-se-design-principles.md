---
title: 设计原则：SOLID、KISS、DRY、YAGNI
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, 设计原则]
---

这是「软件工程教程系列」卷二第 1 篇。设计原则是**经验压缩成的判断启发式**，不是必须遵守的法律。理解每条原则解决的痛点与适用边界，比背缩写更重要。

## SOLID

| 字母 | 原则 | 一句话 |
| --- | --- | --- |
| S | Single Responsibility 单一职责 | 一个模块只因一个原因变化 |
| O | Open/Closed 开闭 | 对扩展开放，对修改封闭 |
| L | Liskov Substitution 里氏替换 | 子类型能替换父类型而不破坏行为 |
| I | Interface Segregation 接口隔离 | 别强迫调用方依赖用不到的方法 |
| D | Dependency Inversion 依赖倒置 | 依赖抽象而非具体实现 |

### S：单一职责

```python
# ❌ 既算账单、又写数据库、又发邮件
class Invoice:
    def calculate(self): ...
    def save_to_db(self): ...
    def send_email(self): ...

# ✅ 按变化原因拆分
class Invoice:        # 业务计算
    def calculate(self): ...
class InvoiceRepo:    # 持久化
    def save(self, invoice): ...
class Notifier:       # 通知
    def send(self, invoice): ...
```

判断标准不是"类有多少方法"，而是**有多少个独立的变化原因**：财务规则变、数据库换、邮件改模板，是三种不同的变化。

### O：开闭

新增功能时尽量通过扩展而非改既有代码：

```python
# 用注册表/策略替代 if-elif 堆叠
HANDLERS = {
    "json": JsonParser,
    "csv": CsvParser,
}
parser = HANDLERS[fmt]()
```

但别为了"将来可能扩展"提前铺一层抽象——见 YAGNI。

### L：里氏替换

子类必须能无损替换父类。经典反例：`Rectangle` 有 `set_width`/`set_height`，`Square` 继承后改宽会连高一起变，任何依赖"改宽不改高"的代码都会出错。**继承表达的是行为契约，不只是字段相似**。

### I：接口隔离

```python
# ❌ 胖接口：读写客户端都被迫实现打印方法
class Storage:
    def read(self): ...
    def write(self): ...
    def print(self): ...

# ✅ 按使用场景拆小
class Readable: ...
class Writable: ...
```

### D：依赖倒置

```python
# ❌ 高层直接依赖具体实现
class Service:
    def __init__(self):
        self.repo = MysqlRepo()

# ✅ 依赖抽象，具体由外部注入
class Service:
    def __init__(self, repo: Repo):
        self.repo = repo
```

好处：换存储不用改 Service，测试时可注入假实现（见[可测性设计]({{ '/posts/se-testability/' | relative_url }})）。

## KISS：保持简单

Keep It Simple, Stupid——**用能解决问题的最简单方案**。

```python
# 简单直接，别为了"可扩展"上策略模式 + 工厂 + 配置驱动
def price(item, qty):
    return item.price * qty
```

复杂度的代价是持续的：每多一层抽象，后来者都要多理解一层。KISS 提醒我们：**简单不是简陋，而是没有不必要的复杂**。

## DRY：不要重复自己

Don't Repeat Yourself——**同一份知识只存在于一处**。

```python
# ❌ 同一套税率规则散落在三处，改税率要改三次
def price_a(...): return x * 1.06
def price_b(...): return y * 1.06

# ✅ 抽成单一来源
TAX_RATE = 0.06
def with_tax(amount): return amount * (1 + TAX_RATE)
```

注意 DRY 针对的是**业务知识**，不是"看起来像的两段代码"。两段相似但变化原因不同的代码，强行合并反而制造耦合（详见"Shotgun Surgery"与"错误抽象"的代价）。

## YAGNI：你不会需要它

You Aren't Gonna Need It——**不要为假想的未来需求提前实现**。

- 只有两个平台时，不必先搭插件体系
- 还没有性能问题时，先别引入缓存层
- 用户没要求多租户，别先设计租户隔离

YAGNI 与 O/D 看似冲突，其实有分工：**在真实需求出现时，让结构易于扩展（O）；在需求还没出现时，不提前造扩展点（YAGNI）**。

## 原则之间怎么权衡

| 场景 | 更该侧重 |
| --- | --- |
| 探索性原型 | KISS + YAGNI |
| 长期维护的核心业务 | S + D + DRY |
| 多团队共用的库 | O + I + L |
| 性能关键路径 | KISS（可测量的简单） |

原则不是计分板。**当两条原则冲突时，问"哪条能降低当前最大的真实成本"**。

## 反模式：原则用过头

| 过度 | 后果 |
| --- | --- |
| 每个类都抽接口 | 文件翻倍，跳转阅读困难 |
| 为单一实现写工厂 + 策略 | 三层反射只为调一个函数 |
| 死守 DRY 合并偶然相似的代码 | 改一处影响不相关的业务 |
| 为"未来扩展"预留大量配置 | 配置项没人用，复杂度常驻 |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 本篇 | 设计原则：SOLID、KISS、DRY、YAGNI |
| 卷二 · 后续 | [设计模式入门]({{ '/posts/se-design-patterns/' | relative_url }}) · [架构风格]({{ '/posts/se-architecture-styles/' | relative_url }}) |
| 卷一 · 前篇 | [技术文档与决策记录]({{ '/posts/se-documentation/' | relative_url }}) |
| 总览 | [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }}) |
| 导航页 | [软件工程系列]({{ '/se/' | relative_url }}) |

## 小结

- SOLID 管模块边界与依赖关系：职责单一、依赖抽象、接口小而准
- KISS 控制不必要的复杂，YAGNI 拒绝为假想需求提前投入
- DRY 消除**知识重复**，不是消除所有相似代码
- 原则有边界，冲突时按"当前最大真实成本"取舍
- 过度套用原则，比不懂原则更伤可维护性

下一篇讲设计模式：把常见结构问题沉淀成可复用的解法，同时看清"什么时候不该用"。

想深入的话，从这几个地方入手：

- [Refactoring Guru: SOLID](https://refactoring.guru/design-principles)
- [Martin Fowler: Design Principles](https://martinfowler.com/designPrinciples.html)
- [YAGNI 定义](https://martinfowler.com/bliki/Yagni.html)
