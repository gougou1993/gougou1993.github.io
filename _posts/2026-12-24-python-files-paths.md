---
title: 文件、路径与编码
date: 2026-12-24 13:52:00 +0800
categories: [技术教程]
tags: [Python, pathlib, 文件]
---

这是「Python 教程系列」卷三第 1 篇。读写文件、操作路径、处理编码，是几乎所有 Python 脚本都要做的事。Python 3 的 `pathlib` 把路径操作变成了面向对象 API，比老式 `os.path` 字符串拼接清爽得多。

## pathlib：现代路径操作

```python
from pathlib import Path

project = Path("/path/to/project")
data = project / "data" / "items.json"   # 用 / 拼接，跨平台

data.exists()          # 是否存在
data.is_file()         # 是文件？
data.is_dir()          # 是目录？
data.name              # 'items.json'
data.stem              # 'items'
data.suffix            # '.json'
data.parent            # Path('/path/to/project/data')
data.resolve()         # 解析为绝对路径
```

`/` 运算符会自动处理不同系统的分隔符，不用手写 `os.path.join`。

### 遍历目录

```python
root = Path("src")

for p in root.glob("*.py"):       # 当前层匹配
    print(p)

for p in root.rglob("*.py"):      # 递归匹配
    print(p)

# 建目录
out = Path("build/output")
out.mkdir(parents=True, exist_ok=True)
```

`parents=True` 递归创建父目录，`exist_ok=True` 已存在不报错——这两个参数几乎总该一起加。

### 读写文本

```python
path = Path("notes.txt")

path.write_text("第一行\n第二行\n", encoding="utf-8")
text = path.read_text(encoding="utf-8")
```

**始终显式指定 `encoding="utf-8"`**。不同系统的默认编码不同（Windows 尤其容易踩坑），不写会在别的机器上乱码或报错。

逐行读大文件用迭代器，别 `read_text()` 全读进内存：

```python
with path.open(encoding="utf-8") as f:
    for line in f:
        process(line)
```

### 读写二进制

```python
data = Path("logo.png").read_bytes()
Path("copy.png").write_bytes(data)
```

## JSON 与 CSV

### JSON

```python
import json
from pathlib import Path

config = json.loads(Path("config.json").read_text(encoding="utf-8"))
Path("out.json").write_text(
    json.dumps(config, ensure_ascii=False, indent=2),
    encoding="utf-8",
)
```

`ensure_ascii=False` 让中文直接输出而不是 `\uXXXX`，`indent=2` 便于阅读。解析外部 JSON 要捕获 `json.JSONDecodeError`（见[异常处理]({{ '/posts/python-errors/' | relative_url }})）。

### CSV

```python
import csv
from pathlib import Path

with Path("users.csv").open(encoding="utf-8-sig", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], row["age"])
```

`encoding="utf-8-sig"` 能兼容带 BOM 的 Excel 导出 CSV；`newline=""` 是 csv 模块的要求，避免空行问题。

写 CSV：

```python
with Path("out.csv").open("w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()
    writer.writerows([{"name": "Ada", "age": 36}])
```

## 文件打开模式

| 模式 | 含义 |
| --- | --- |
| `r` | 读（默认） |
| `w` | 写，清空已有内容或新建 |
| `a` | 追加，不清空 |
| `x` | 独占创建，文件已存在则报错 |
| `b` | 二进制模式，如 `rb`、`wb` |
| `+` | 读写，如 `r+` |

`w` 会**静默清空**原文件，操作重要文件前确认路径。

## 临时文件与目录

```python
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    p = Path(tmp) / "data.txt"
    p.write_text("临时内容", encoding="utf-8")
    process(p)
# 离开 with 自动删除整个临时目录
```

测试里生成临时文件时非常好用，不会污染工作区。

## 编码处理

Python 3 的 `str` 是 Unicode 文本，`bytes` 是原始字节：

```python
text = "你好"
raw = text.encode("utf-8")       # str → bytes
back = raw.decode("utf-8")       # bytes → str
```

- 处理文本用 `str`，处理网络/二进制数据用 `bytes`
- **文本与 bytes 混用会抛 `TypeError`**，边界处显式 encode/decode
- 读写文本始终指定 `encoding`

## 实战：批量重命名并生成清单

```python
from pathlib import Path
import json

src = Path("incoming")
out = src / "manifest.json"
items = []

for i, path in enumerate(sorted(src.glob("*.txt")), start=1):
    new_name = f"doc-{i:03d}.txt"
    target = src / new_name
    path.rename(target)
    items.append({"order": i, "file": new_name, "size": target.stat().st_size})

out.write_text(json.dumps(items, ensure_ascii=False, indent=2), encoding="utf-8")
```

`f"doc-{i:03d}"` 生成 `doc-001`、`doc-002` 这样的补零编号，排序友好。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 本篇 | 文件、路径与编码 |
| 卷三 · 后续 | [标准库精选]({{ '/posts/python-stdlib/' | relative_url }}) · pytest 入门 · 打包与项目结构（待发布） |
| 卷二 · 前篇 | [异步编程：asyncio]({{ '/posts/python-asyncio/' | relative_url }}) |
| 工具链 | [uv 入门与实战]({{ '/posts/uv-tutorial/' | relative_url }}) |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**不写 `encoding`**。换台机器就乱码，一律 `encoding="utf-8"`。

**字符串拼路径**。用 `Path / "sub"`，跨平台且不操心斜杠。

**`read_text()` 读大文件**。逐行迭代或分块读。

**`open("w")` 写重要文件前不确认路径**。会直接清空，必要时用 `x` 模式或写临时文件再替换。

**`str` 与 `bytes` 混用**。边界处显式 `encode()` / `decode()`。

**`mkdir()` 不加 `exist_ok=True`**。重复运行会报 `FileExistsError`。

## 小结

- `pathlib.Path` 用 `/` 拼路径，`glob`/`rglob` 查找，`mkdir(parents=True, exist_ok=True)` 建目录
- 读写文本一律 `encoding="utf-8"`；大文件逐行迭代
- JSON 用 `json.loads`/`dumps`，CSV 用 `csv.DictReader`/`DictWriter`
- 临时目录用 `tempfile.TemporaryDirectory()` + `with` 自动清理
- `str` 是文本、`bytes` 是字节，边界显式转换

下一篇挑标准库里最实用的几个模块，看看 Python "自带电池"到底有多方便。

想深入的话，从这几个地方入手：

- [Python pathlib 文档](https://docs.python.org/zh-cn/3/library/pathlib.html)
- [Real Python: Working With Files](https://realpython.com/working-with-files-in-python/)
- [Python csv 文档](https://docs.python.org/zh-cn/3/library/csv.html)
