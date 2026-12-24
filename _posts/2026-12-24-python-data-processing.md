---
title: 数据处理实战
date: 2026-12-24 13:52:00 +0800
categories: [技术教程]
tags: [Python, 数据处理, CSV]
---

这是「Python 教程系列」卷四第 2 篇。清洗 CSV、转换 JSON、汇总统计，是 Python 最经典的应用场景。这篇先用标准库走一遍完整流程，再看看 Pandas 适合什么规模。

很多任务标准库就够了，不必一上来装 Pandas。

## 场景设定

假设有一份 `orders.csv`：

```csv
order_id,customer,amount,status,created_at
1001,Ada,120.5,paid,2026-12-01
1002,Grace,,paid,2026-12-01
1003,Ada,80,cancelled,2026-12-02
1004,Linus,250.0,paid,2026-12-03
1005,Ada,abc,paid,2026-12-04
```

目标：清洗出有效订单（金额为正数、状态为 paid），按客户汇总金额与笔数，输出 JSON 报告。

## 第 1 步：用 csv 读取

```python
import csv
from pathlib import Path

with Path("orders.csv").open(encoding="utf-8-sig", newline="") as f:
    rows = list(csv.DictReader(f))

print(len(rows), rows[0])
```

`DictReader` 把每行变成字典，键是表头；`utf-8-sig` 兼容带 BOM 的 Excel 导出。

数据量小时 `list(...)` 方便；数据大时用 `for row in csv.DictReader(f):` 流式处理，配合[生成器]({{ '/posts/python-generators/' | relative_url }})避免全量入内存。

## 第 2 步：清洗与校验

```python
from dataclasses import dataclass
from decimal import Decimal, InvalidOperation

@dataclass
class Order:
    order_id: int
    customer: str
    amount: Decimal
    created_at: str

def parse_order(row: dict) -> Order | None:
    if row["status"] != "paid":
        return None
    try:
        amount = Decimal(row["amount"])
    except (InvalidOperation, TypeError):
        return None                 # 空值或 'abc'
    if amount <= 0:
        return None
    return Order(
        order_id=int(row["order_id"]),
        customer=row["customer"].strip(),
        amount=amount,
        created_at=row["created_at"],
    )

orders = [o for o in (parse_order(r) for r in rows) if o is not None]
```

几个要点：

- **金额用 `Decimal` 不用 `float`**：`0.1 + 0.2` 的浮点误差在财务数据里不可接受
- 明确定义 `Order` 数据类，让后续代码有结构、有类型
- 解析失败返回 `None` 而不是抛异常中断整批，适合"脏数据里挑有效行"

## 第 3 步：汇总

用 `collections.defaultdict`（卷三第 2 篇）：

```python
from collections import defaultdict

summary = defaultdict(lambda: {"total": Decimal("0"), "count": 0})
for o in orders:
    summary[o.customer]["total"] += o.amount
    summary[o.customer]["count"] += 1

report = {
    customer: {
        "total": str(stats["total"]),   # Decimal 不能直接 json.dumps
        "count": stats["count"],
    }
    for customer, stats in sorted(summary.items())
}
```

`Decimal` 转字符串保留精度，避免 JSON 序列化时降级为浮点。

## 第 4 步：输出

```python
import json
from pathlib import Path

Path("report.json").write_text(
    json.dumps(report, ensure_ascii=False, indent=2),
    encoding="utf-8",
)
```

输出：

```json
{
  "Ada": { "total": "120.5", "count": 1 },
  "Linus": { "total": "250.0", "count": 1 }
}
```

## 用 pandas 何时更合适

上面的任务标准库二十行搞定。但如果涉及：

- 数十万行以上、需要向量化计算
- 多表 join、透视表、时间序列重采样
- 缺失值填充、分组聚合的复杂组合

Pandas 会更高效：

```python
import pandas as pd

df = pd.read_csv("orders.csv")
df = df[df["status"] == "paid"].copy()
df["amount"] = pd.to_numeric(df["amount"], errors="coerce")
df = df.dropna(subset=["amount"])
df = df[df["amount"] > 0]

report = df.groupby("customer")["amount"].agg(["sum", "count"])
print(report)
```

| | 标准库 csv | Pandas |
| --- | --- | --- |
| 额外依赖 | 无 | 有（体积大） |
| 小数据 | 简单直接 | 杀鸡用牛刀 |
| 大数据/复杂变换 | 手写循环慢 | 向量化快 |
| 精度 | `Decimal` 精确 | 浮点，财务需谨慎 |

经验：**先问"标准库能否二十行搞定"**，能就别引重依赖。

## 流式处理大文件

数据量大到放不进内存时，把清洗、汇总串成流式管道：

```python
def iter_orders(path):
    with Path(path).open(encoding="utf-8-sig", newline="") as f:
        for row in csv.DictReader(f):
            order = parse_order(row)
            if order is not None:
                yield order

def summarize(orders):
    totals = defaultdict(lambda: [Decimal("0"), 0])
    for o in orders:
        totals[o.customer][0] += o.amount
        totals[o.customer][1] += 1
    return totals

result = summarize(iter_orders("orders.csv"))
```

`iter_orders` 逐行产出，`summarize` 只保存汇总状态，内存与文件行数无关。这是 Python 数据处理最实用的模式。

## 测试数据处理逻辑

把 `parse_order` 和 `summarize` 写成纯函数后，用 [pytest]({{ '/posts/python-pytest/' | relative_url }}) 测起来很容易：

```python
import pytest
from decimal import Decimal

@pytest.mark.parametrize("amount,status,expected", [
    ("120.5", "paid", True),
    ("", "paid", False),
    ("abc", "paid", False),
    ("-10", "paid", False),
    ("50", "cancelled", False),
])
def test_parse_order(amount, status, expected):
    row = {"order_id": "1", "customer": " Ada ", "amount": amount,
           "status": status, "created_at": "2026-12-01"}
    order = parse_order(row)
    assert (order is not None) is expected
```

脏数据的各种边界都能锁住，改清洗规则不怕回退。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [HTTP 与 API 实战]({{ '/posts/python-http-api/' | relative_url }}) |
| 卷四 · 下一篇 | 用 Python 写一个 AI 小工具（待发布） |
| 卷三 · 相关 | [文件、路径与编码]({{ '/posts/python-files-paths/' | relative_url }}) · [pytest 入门]({{ '/posts/python-pytest/' | relative_url }}) |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**金额用 `float`**。浮点误差，用 `Decimal`。

**不处理缺失或非法值**。脏数据会让整个脚本崩掉，逐行校验并决定跳过还是报错。

**大文件 `list(reader)` 全读入**。用生成器流式处理。

**`Decimal` 直接 `json.dumps`**。会报 `TypeError`，先转字符串。

**一上来就装 Pandas**。小任务标准库更快更轻。

**清洗逻辑不写测试**。边界数据最容易漏，纯函数 + 参数化测试很划算。

## 小结

Python 数据处理的标准套路：

1. **读取**：`csv.DictReader` + `encoding="utf-8-sig"`
2. **清洗**：定义数据类，逐行校验，金额用 `Decimal`
3. **汇总**：`defaultdict` 或生成器管道
4. **输出**：`json.dumps(..., ensure_ascii=False, indent=2)`
5. **验证**：把解析与汇总写成纯函数，用 pytest 锁住边界

大数据用生成器流式处理；复杂分析再引入 Pandas。下一篇把前面所有内容合起来，写一个真正能用的 AI 小工具。

想深入的话，从这几个地方入手：

- [Python csv 文档](https://docs.python.org/zh-cn/3/library/csv.html)
- [Python decimal 文档](https://docs.python.org/zh-cn/3/library/decimal.html)
- [Real Python: Reading and Writing CSV Files](https://realpython.com/python-csv/)
