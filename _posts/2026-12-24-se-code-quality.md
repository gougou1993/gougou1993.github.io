---
title: 代码质量与可读性
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, 代码质量]
---

这是「软件工程教程系列」卷一第 3 篇。代码被读的次数远多于被写的次数——改需求、查 bug、做审查、交接，全都要读。所以**可读性不是审美偏好，而是工程成本**。

## 可读性为什么值钱

一段难懂的代码，短期看"写得快"，长期要付的利息包括：

- 改一处不敢动，怕牵连别处
- 审查花几倍时间，还容易漏 bug
- 新人上手慢，老人离职后成"无人区"
- 重复造轮子，因为没人知道已有实现

**代码首先是写给人看的，顺便让机器执行。**

## 命名：最便宜的质量投资

```python
# ❌ 缩写、含义不明
def proc(d, t):
    return [x for x in d if x[2] > t]

# ✅ 说清意图
def filter_orders_over_amount(orders, threshold):
    return [order for order in orders if order.amount > threshold]
```

命名原则：

| 对象 | 建议 |
| --- | --- |
| 变量 | 名词，说明它代表什么（`elapsed_ms`、`active_users`） |
| 函数 | 动词或动宾短语，说明做什么（`parse_log_line`、`retry_request`） |
| 布尔 | 用 `is_` / `has_` / `can_` 开头（`is_expired`、`has_permission`） |
| 常量 | 全大写，说明含义（`MAX_RETRIES = 3`） |
| 类 | 名词，代表一个概念（`HttpClient`、`OrderRepository`） |

一个好检验：**不看函数体，只看名字和参数，能不能猜出它做什么？**

避免：

- 单字母变量（循环索引 `i` 例外，作用域越小越可接受）
- 无意义后缀（`data`、`info`、`manager`、`util` 满天飞）
- 与实际行为不符的名字（`get_user` 却会写数据库）

## 函数粒度与单一职责

```python
# ❌ 一个函数做四件事：读文件、清洗、汇总、写报告
def process(path):
    ...

# ✅ 拆成职责单一的小函数
def load_rows(path): ...
def clean_rows(rows): ...
def summarize(rows): ...
def write_report(summary, path): ...
```

拆分的收益：

- 每个函数能独立测试（见[可测性设计]({{ '/posts/se-testability/' | relative_url }})）
- 错误定位更精确
- 复用更容易

判断标准不是"行数少于 N"，而是**能否用一句话说清它做什么、且这句话里没有"并且"**。如果描述里出现"并且……并且……"，就该拆。

参数也不宜过多：超过 3–4 个通常说明该传一个配置对象或数据类。

## 控制复杂度

嵌套是复杂度的主要来源：

```python
# ❌ 四层缩进，读起来像走迷宫
if user:
    if user.active:
        if orders:
            for o in orders:
                if o.paid:
                    ...

# ✅ 提前返回（Guard Clause）
if not user or not user.active or not orders:
    return
for o in orders:
    if not o.paid:
        continue
    ...
```

降低复杂度的常用手段：

- **提前返回**：先处理异常/边界，主逻辑保持平铺
- **用有意义的名字替代复杂条件**：`is_eligible = user.active and ...`
- **用表驱动替代多层 if/elif**：把分支映射成字典
- **拆函数**：把深层嵌套块提成独立函数

圈复杂度（分支数量）可作为参考指标，但别机械追求低数值——清晰比指标更重要。

## 一致性与约定

风格不一致比"哪种风格更好"更伤可读性：

- 缩进、引号、命名风格统一（交给格式化工具，见[ JS 质量工具]({{ '/posts/javascript-quality-ci/' | relative_url }})）
- 同类操作用相同模式（错误处理方式、返回值约定、日志格式）
- 遵循项目已有约定，别在局部发明新风格

**局部一致性 > 全局最优风格**。接手老项目时，跟随现有风格比强推个人偏好更划算。

## 注释：解释为什么，不重复是什么

```python
# ❌ 重复代码
# 如果 age 大于 18，设置 adult 为 True
if age >= 18:
    is_adult = True

# ✅ 解释背后的原因
# 法规要求按周岁计算，且以 18 岁生日当天为准
if age >= 18:
    is_adult = True
```

该写注释的地方：

- **为什么**这么做（业务规则、历史约束、踩过的坑）
- 不明显算法的思路与前提
- 外部系统的怪异行为
- 临时方案的移除条件（`TODO: 待 XX 上线后删除`）

不该写的地方：

- 复述代码本身
- 过时的注释（比没注释更糟，改代码时同步更新或删除）

**能用好名字说清的，就别用注释补。**

## 表达力：让语言替你干活

```python
# 命令式
result = []
for item in items:
    if item.active:
        result.append(item.name)

# 表达力更强
result = [item.name for item in items if item.active]
```

善用语言与标准库提供的抽象（推导式、内置函数、模式匹配），但别为了炫技写别人看不懂的"一行流"。可读性是第一目标。

## 什么时候可以"不那么干净"

- **一次性脚本**：跑完就扔，不必过度抽象
- **探索性原型**：先验证想法，别过早打磨结构
- **性能热点**：必要时为性能牺牲一点抽象，但要注释原因并配基准

工程判断：**在会被长期维护的代码上投质量，在临时代码上投速度。**

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [版本控制策略]({{ '/posts/se-version-control/' | relative_url }}) |
| 卷一 · 本篇 | 代码质量与可读性 |
| 卷一 · 后续 | [技术文档与决策记录]({{ '/posts/se-documentation/' | relative_url }}) |
| 卷二 · 下一篇 | [设计原则]({{ '/posts/se-design-principles/' | relative_url }}) |
| 总览 | [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }}) |
| 导航页 | [软件工程系列]({{ '/se/' | relative_url }}) |

## 踩坑与最佳实践

**缩写和泛化命名**（`data`、`mgr`、`tmp2`）。用业务语言命名。

**一个函数里"并且"连篇**。按职责拆分。

**深层嵌套**。提前返回、提取函数。

**注释复述代码**。解释为什么，不解释是什么。

**局部改风格**。跟随项目已有约定，统一交给工具。

**过度打磨临时代码**。按代码寿命投质量。

## 小结

代码质量的核心是**降低读者的认知负担**：

- 命名说清意图，是最便宜的投资
- 函数职责单一，能用一句话描述且不含"并且"
- 提前返回、表驱动、拆函数控制复杂度
- 风格统一，注释解释"为什么"而非"是什么"
- 按代码寿命决定投入：长期维护的代码值得打磨，临时脚本不必

写好代码之后，还要让决策可追溯——下一篇讲技术文档与 ADR。

想深入的话，从这几个地方入手：

- [Clean Code（代码整洁之道）](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)
- [Google Style Guides](https://google.github.io/styleguide/)
- [Refactoring Guru: Code Smells](https://refactoring.guru/refactoring/smells)
