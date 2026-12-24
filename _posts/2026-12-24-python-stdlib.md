---
title: 标准库精选
date: 2026-12-24 13:52:00 +0800
categories: [技术教程]
tags: [Python, 标准库]
---

这是「Python 教程系列」卷三第 2 篇。Python 号称"自带电池"（batteries included）：装完解释器就有大量高质量模块，很多需求不需要第三方包。这篇挑日常最实用的几个，知道它们能省掉大量重复造轮子。

## collections：高级容器

| 工具 | 作用 |
| --- | --- |
| `Counter` | 计数，配 `most_common()` 取高频项 |
| `defaultdict` | 缺键时自动生成默认值 |
| `deque` | 双端队列，两端增删 O(1) |
| `namedtuple` | 具名元组（轻量不可变记录） |

```python
from collections import Counter, defaultdict, deque

Counter("abracadabra").most_common(3)
# [('a', 5), ('b', 2), ('r', 2)]

groups = defaultdict(list)
for word in ["apple", "ant", "banana"]:
    groups[word[0]].append(word)
# {'a': ['apple', 'ant'], 'b': ['banana']}

q = deque([1, 2, 3])
q.appendleft(0)
q.pop()   # 3
```

`defaultdict(list)` 比手写 `dict.get(k, [])` 再赋值更简洁。`deque` 比 `list` 更适合队列（`list.pop(0)` 是 O(n)）。

## itertools：迭代工具

```python
import itertools

list(itertools.chain([1, 2], [3, 4]))              # [1, 2, 3, 4]
list(itertools.islice(range(100), 5))              # [0, 1, 2, 3, 4]
list(itertools.combinations([1, 2, 3], 2))         # [(1,2),(1,3),(2,3)]
list(itertools.product([1, 2], ["a", "b"]))        # 笛卡尔积
```

`itertools` 全部返回迭代器，惰性求值，配合[生成器]({{ '/posts/python-generators/' | relative_url }})处理大数据很顺手。

## datetime：日期与时间

```python
from datetime import datetime, date, timedelta, timezone

now = datetime.now(timezone.utc)        # 带时区的 UTC 时间
today = date.today()
tomorrow = today + timedelta(days=1)

ts = now.timestamp()                    # 转 Unix 秒
dt = datetime.fromtimestamp(ts, tz=timezone.utc)
formatted = now.strftime("%Y-%m-%d %H:%M:%S")
parsed = datetime.strptime("2026-12-24", "%Y-%m-%d")
```

**永远用带时区的 `datetime`**（`timezone.utc` 或 `zoneinfo.ZoneInfo("Asia/Shanghai")`），别用无时区（naive）的 `datetime.now()` 做跨系统比较。

```python
from zoneinfo import ZoneInfo
shanghai = datetime.now(ZoneInfo("Asia/Shanghai"))
```

## re：正则表达式

```python
import re

m = re.search(r"(\d{4})-(\d{2})-(\d{2})", "日期 2026-12-24")
if m:
    print(m.group(1), m.group(2), m.group(3))

re.sub(r"\s+", " ", "a   b\tc")   # 'a b c'
re.findall(r"\w+", "alpha, beta") # ['alpha', 'beta']
```

- 用原始字符串 `r"..."` 写正则，避免反斜杠转义地狱
- 简单字符串操作优先 `str.split()` / `in` / `replace()`，别什么都用正则
- 复杂或高频正则先 `re.compile()` 复用

## argparse：命令行参数

```python
import argparse

parser = argparse.ArgumentParser(description="批量处理文件")
parser.add_argument("input", help="输入目录")
parser.add_argument("-o", "--output", default="out", help="输出目录")
parser.add_argument("--limit", type=int, default=10)
args = parser.parse_args()

print(args.input, args.output, args.limit)
```

```bash
python tool.py data --output result --limit 5
```

`argparse` 自动生成 `--help`、类型校验与错误提示，写 CLI 工具的标准选择。

## logging：日志

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
)
logger = logging.getLogger(__name__)

logger.info("开始处理")
logger.warning("跳过无效行")
logger.exception("处理失败")   # 在 except 里自动附带堆栈
```

| 级别 | 用途 |
| --- | --- |
| `DEBUG` | 调试细节 |
| `INFO` | 正常流程里程碑 |
| `WARNING` | 可恢复的异常 |
| `ERROR` | 功能失败 |
| `CRITICAL` | 严重故障 |

用 `logging` 而不是 `print`：能分级、加时间戳、写文件、按模块过滤，还能在 `except` 里用 `logger.exception()` 自动记录堆栈。库代码里用 `logging.getLogger(__name__)`，不要在库里调 `basicConfig()`（那是应用入口的事）。

## 其他值得知道的模块

| 模块 | 用途 |
| --- | --- |
| `json` / `csv` / `tomllib` | 数据格式（卷三第 1 篇、第 4 篇） |
| `pathlib` / `os` / `shutil` | 路径与文件操作 |
| `urllib.request` | 标准库 HTTP 客户端（复杂场景用 `httpx`） |
| `subprocess` | 调用外部命令 |
| `hashlib` / `secrets` | 哈希与安全随机数（生成 token 用 `secrets`） |
| `dataclasses` / `typing` | 数据结构与类型（卷一、卷二） |
| `unittest` | 标准库测试框架（第三方用 `pytest`） |
| `functools` / `operator` | 高阶函数工具 |
| `enum` | 枚举 |
| `copy` | 深浅拷贝 |
| `zipfile` / `tarfile` | 压缩归档 |
| `sqlite3` | 内置 SQLite 数据库 |

## 实战：一个带日志和参数的清理脚本

```python
import argparse
import logging
from pathlib import Path

logger = logging.getLogger(__name__)

def clean(directory: Path, suffix: str, dry_run: bool = False) -> int:
    removed = 0
    for path in directory.rglob(f"*{suffix}"):
        logger.info("将删除：%s", path)
        if not dry_run:
            path.unlink()
        removed += 1
    return removed

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("directory", type=Path)
    parser.add_argument("--suffix", default=".tmp")
    parser.add_argument("--dry-run", action="store_true")
    args = parser.parse_args()

    logging.basicConfig(level=logging.INFO)
    count = clean(args.directory, args.suffix, args.dry_run)
    logger.info("共处理 %d 个文件%s", count, "（演练模式）" if args.dry_run else "")

if __name__ == "__main__":
    main()
```

`--dry-run` 是文件操作类脚本的好习惯：先看会动哪些文件，确认后再真执行。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [文件、路径与编码]({{ '/posts/python-files-paths/' | relative_url }}) |
| 卷三 · 本篇 | 标准库精选 |
| 卷三 · 后续 | [pytest 入门]({{ '/posts/python-pytest/' | relative_url }}) · 打包与项目结构（待发布） |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**用 `random` 生成 token / 密码**。用 `secrets`，它面向安全用途。

**用 naive `datetime` 做跨时区比较**。一律带 `timezone`。

**`list.pop(0)` 当队列**。用 `collections.deque`。

**库代码里调 `logging.basicConfig()`**。只应在应用入口配置。

**正则处理简单字符串匹配**。能用 `in` / `split` 就别上正则。

**`print` 代替日志**。脚本可以 print，正经工具用 `logging`。

## 小结

标准库覆盖了绝大多数日常需求：

- `collections`：Counter、defaultdict、deque 让常见数据结构一行到位
- `itertools`：惰性迭代工具，配合生成器处理大数据
- `datetime` + `zoneinfo`：带时区的日期时间处理
- `re`、`argparse`、`logging`：正则、CLI 参数、分级日志

动手写脚本前先查标准库，能不加依赖就不加。下一篇讲 pytest，给这些代码配上自动测试。

想深入的话，从这几个地方入手：

- [Python 标准库目录](https://docs.python.org/zh-cn/3/library/)
- [Python 实用食谱](https://docs.python.org/zh-cn/3/howto/index.html)
- [Real Python: Python Standard Library](https://realpython.com/python-standard-library-overview/)
