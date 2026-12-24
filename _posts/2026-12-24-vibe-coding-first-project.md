---
title: 第一个 Vibe Coding 项目：从想法到可运行
date: 2026-12-24 15:27:00 +0800
categories: [技术教程]
tags: [Vibe Coding, 实战]
---

这是「Vibe Coding 教程系列」卷一第 2 篇。用一个完整小项目走一遍全流程：从一句模糊想法开始，逐步补约束、生成、运行、修错、验证、交付。

## 任务设定

假设想做一个小工具：扫描博客文章目录，统计每个分类的文章数，输出 Markdown 表格。

先给 AI 第一版需求（**别急着一次说完所有细节**）：

```text
写一个 Python 脚本，扫描当前目录 _posts/ 下的 .md 文件，
读取 front matter 里的 categories 字段，统计每个分类的文章数，
按数量降序输出 Markdown 表格。只用标准库。
```

这个需求已经包含四件关键信息：**语言、输入、处理逻辑、输出格式与依赖边界**。

## 第 1 步：生成初版

AI 可能给出：

```python
import re
from collections import Counter
from pathlib import Path

def parse_categories(path: Path) -> list[str]:
    text = path.read_text(encoding="utf-8")
    if not text.startswith("---"):
        return []
    front = text.split("---", 2)[1]
    m = re.search(r"^categories:\s*\[(.+)\]$", front, re.M)
    if not m:
        return []
    return [c.strip() for c in m.group(1).split(",")]

def main():
    counts = Counter()
    for path in Path("_posts").glob("*.md"):
        for cat in parse_categories(path):
            counts[cat] += 1
    print("| 分类 | 数量 |")
    print("| --- | ---: |")
    for cat, n in counts.most_common():
        print(f"| {cat} | {n} |")

if __name__ == "__main__":
    main()
```

## 第 2 步：运行，看真实反馈

```bash
python count_categories.py
```

可能遇到的问题：

1. 有的文章 front matter 写成 `categories: [技术教程]             # 或 [DSH插件]` —— 行尾注释被当进分类名
2. 有的分类用 YAML 块列表写法，正则匹配不到
3. `_posts` 目录不存在时直接抛 `FileNotFoundError`

**这正是 Vibe Coding 的关键**：不靠肉眼猜代码对不对，跑起来让真实数据说话。

## 第 3 步：把发现反馈给 AI

```text
跑通了，但发现三个问题：
1. 有的 categories 行尾带 # 注释，被算进了分类名
2. 有的文章用 YAML 多行列表写分类，现在统计不到
3. _posts 不存在时直接崩溃，希望给出友好错误并退出

请修复，并补一个针对这三种情况的测试。
```

这次反馈具备三个好性质：**具体现象、明确期望、要求验证**。

## 第 4 步：审查与补约束

AI 改完后，人重点看：

- 是否只读文件，没有写或删任何东西（最小权限）
- 正则或解析是否会在异常输入上死循环
- 测试是否真的覆盖了三种情况，而不是只测 happy path
- 是否悄悄引入了第三方依赖（要求只用标准库）

发现问题继续提，例如：

```text
别用 eval 或 yaml 之外的方式解析任意代码；
另外输出时请把分类名里的 # 注释先剥离，再统一 strip。
```

## 第 5 步：验收与交付

```bash
python -m pytest test_count_categories.py -q
python count_categories.py
```

确认：

- 测试通过
- 输出表格与手工抽查的文章数一致
- 没有多余文件改动（`git diff` 看一眼）
- 提交信息说清做了什么

```bash
git add count_categories.py test_count_categories.py
git commit -m "feat: add post category counter script"
```

## 这个流程的模式

```text
一句需求 → 生成 → 运行 → 真实反馈 → 修正 → 审查 → 验证 → 提交
```

几个关键习惯：

| 习惯 | 为什么 |
| --- | --- |
| 先给最小可执行需求 | 避免一次堆太多约束，先看到东西再收敛 |
| 一定运行 | 报错和真实输出是最可靠的反馈 |
| 反馈具体现象 + 期望 | 比"这不对，改一下"有效得多 |
| 要求补测试 | 把这次发现固化成回归保护 |
| 审查副作用 | AI 可能顺手改了不该改的文件 |
| 看 diff 再提交 | 最后一道人工关口 |

## 什么时候该推倒重来

如果连着两三轮修修补补，代码越来越绕、测试越来越难写，与其继续打补丁，不如**退回重定规格**：

```text
这个方向越改越复杂，我们重新明确一下：
输入统一按 front matter 的 categories 列表字段解析，
支持行内 [a, b] 和块列表两种 YAML 写法，
不支持的其他格式直接跳过并计数警告。
重新实现，保持接口不变。
```

换方向不丢人；在错误结构上反复加补丁才贵。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [Vibe Coding 入门]({{ '/posts/vibe-coding-intro/' | relative_url }}) |
| 卷一 · 本篇 | 第一个 Vibe Coding 项目：从想法到可运行 |
| 卷一 · 后续 | [需求表达与任务拆解]({{ '/posts/vibe-coding-requirements/' | relative_url }}) · [迭代循环]({{ '/posts/vibe-coding-iteration/' | relative_url }}) |
| 总览 | [Vibe Coding 学习路线总览]({{ '/posts/vibe-coding-roadmap/' | relative_url }}) |
| 导航页 | [Vibe Coding 系列]({{ '/vibe-coding/' | relative_url }}) |

## 踩坑与最佳实践

**需求一次写满几百字**。先给核心，跑起来再补约束。

**不运行就审查**。静态看代码容易漏真实数据里的边界问题。

**反馈只说"不对"**。给出现象、期望与验证方式。

**修错不补测试**。同类问题会再回来。

**不看 `git diff` 就提交**。AI 可能顺手改了无关文件。

**在错误结构上无限打补丁**。两三轮没收敛就重定规格。

## 小结

第一个项目的完整闭环是：**提需求 → 生成 → 运行 → 反馈 → 审查 → 验证 → 提交**。

Vibe Coding 不是"一句话出成品"，而是**用运行与反馈快速逼近正确结果**。人始终握着三样东西：目标、验证标准与最终提交权。

下一篇专门讲怎么写好第一句需求、怎么拆任务。

想深入的话，从这几个地方入手：

- [Vibe Coding 入门]({{ '/posts/vibe-coding-intro/' | relative_url }})
- [迭代循环：生成、运行、反馈、修正]({{ '/posts/vibe-coding-iteration/' | relative_url }})
- [测试策略与测试金字塔]({{ '/posts/se-testing-strategy/' | relative_url }})
