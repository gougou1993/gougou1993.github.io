---
title: 用 Python 写一个 AI 小工具
date: 2026-12-24 13:52:00 +0800
categories: [技术教程]
tags: [Python, AI, LLM, 实战]
---

这是「Python 教程系列」卷四收官篇，也是整个系列的收官。把前面四卷的东西——`uv`、类型注解、asyncio、httpx、pytest、打包——合起来，写一个真正能用的小工具：**批量给文章生成摘要的 CLI**。

它做的事很具体：读取一批 Markdown 文件，调用 OpenAI 兼容的 LLM API 生成一句话摘要，并发请求、失败重试、结果写回 JSON。概念上呼应本博客的 [LLM]({{ '/posts/llm-tutorial/' | relative_url }})、[Agent Evals]({{ '/posts/agent-evals-tutorial/' | relative_url }}) 等文章，但不重复讲那些理论。

## 设计

```text
CLI 参数（argparse）
   ↓
扫描目录（pathlib）→ 读取 Markdown，提取标题与正文
   ↓
并发调用 LLM（asyncio + httpx + Semaphore + 重试）
   ↓
汇总结果（dataclass + 类型注解）→ 写 JSON
```

拆成三个纯函数/模块，方便单独测试：

- `load_posts(dir) -> list[Post]`：读文件
- `summarize(post, client, sem) -> Summary`：调 API
- `write_report(summaries, path)`：写结果

## 初始化项目

```bash
uv init post-summarizer && cd post-summarizer
uv add httpx
uv add --dev pytest pytest-asyncio
```

`pyproject.toml` 里加命令行入口：

```toml
[project.scripts]
post-summarizer = "post_summarizer.cli:main"
```

项目结构（见[打包与项目结构]({{ '/posts/python-packaging/' | relative_url }})）：

```text
post-summarizer/
├── pyproject.toml
└── src/
    └── post_summarizer/
        ├── __init__.py
        ├── cli.py
        └── core.py
```

## 核心实现

`core.py`：

```python
import asyncio
import json
import re
from dataclasses import dataclass
from pathlib import Path

import httpx

@dataclass(frozen=True)
class Post:
    slug: str
    title: str
    body: str

@dataclass(frozen=True)
class Summary:
    slug: str
    title: str
    summary: str

def load_posts(directory: Path, limit_chars: int = 1500) -> list[Post]:
    posts = []
    for path in sorted(directory.glob("*.md")):
        text = path.read_text(encoding="utf-8")
        if not text.startswith("---"):
            continue
        front, body = text.split("---", 2)[1:]
        title_m = re.search(r"^title:\s*(.+)$", front, re.M)
        if not title_m:
            continue
        posts.append(Post(
            slug=path.stem,
            title=title_m.group(1).strip(),
            body=body.strip()[:limit_chars],   # 控制输入 token
        ))
    return posts

async def summarize_one(
    post: Post,
    client: httpx.AsyncClient,
    sem: asyncio.Semaphore,
    *,
    model: str,
) -> Summary:
    prompt = f"用一句话概括下面文章的核心内容，不超过 50 字。\n\n标题：{post.title}\n\n{post.body}"
    payload = {
        "model": model,
        "messages": [{"role": "user", "content": prompt}],
        "temperature": 0,
    }
    for attempt in range(3):
        async with sem:                       # 限制并发
            try:
                resp = await client.post("/chat/completions", json=payload)
                resp.raise_for_status()
                content = resp.json()["choices"][0]["message"]["content"]
                return Summary(post.slug, post.title, content.strip())
            except (httpx.HTTPError, KeyError, IndexError) as exc:
                if attempt == 2:
                    raise RuntimeError(f"摘要失败：{post.slug}") from exc
                await asyncio.sleep(0.3 * 2 ** attempt)

    raise AssertionError("unreachable")       # 类型收窄用，循环必返回或抛错

async def summarize_all(
    posts: list[Post],
    *,
    api_key: str,
    base_url: str,
    model: str,
    concurrency: int = 3,
) -> list[Summary]:
    sem = asyncio.Semaphore(concurrency)
    async with httpx.AsyncClient(
        base_url=base_url,
        headers={"Authorization": f"Bearer {api_key}"},
        timeout=30,
    ) as client:
        return list(await asyncio.gather(
            *(summarize_one(p, client, sem, model=model) for p in posts)
        ))

def write_report(summaries: list[Summary], path: Path) -> None:
    data = [
        {"slug": s.slug, "title": s.title, "summary": s.summary}
        for s in summaries
    ]
    path.write_text(json.dumps(data, ensure_ascii=False, indent=2), encoding="utf-8")
```

用到的技术全在前面讲过：`pathlib`、`re`、`dataclass(frozen=True)`、`asyncio.Semaphore`、`httpx.AsyncClient`、指数退避、异常链 `raise from`、类型注解。

## CLI 入口

`cli.py`：

```python
import argparse
import asyncio
import os
from pathlib import Path

from .core import load_posts, summarize_all, write_report

def main() -> None:
    parser = argparse.ArgumentParser(description="给 Markdown 文章批量生成摘要")
    parser.add_argument("directory", type=Path, help="文章目录")
    parser.add_argument("-o", "--output", type=Path, default=Path("summaries.json"))
    parser.add_argument("--model", default="gpt-4o-mini")
    parser.add_argument("--base-url", default="https://api.openai.com/v1")
    parser.add_argument("--concurrency", type=int, default=3)
    args = parser.parse_args()

    api_key = os.environ.get("LLM_API_KEY")
    if not api_key:
        parser.error("请设置环境变量 LLM_API_KEY")

    posts = load_posts(args.directory)
    if not posts:
        parser.error("没有找到带 front matter 的 Markdown 文件")

    summaries = asyncio.run(summarize_all(
        posts,
        api_key=api_key,
        base_url=args.base_url,
        model=args.model,
        concurrency=args.concurrency,
    ))
    write_report(summaries, args.output)
    print(f"已生成 {len(summaries)} 条摘要 → {args.output}")
```

环境变量取密钥（不写进代码），`argparse` 自动处理 `--help` 与参数校验。

运行：

```bash
export LLM_API_KEY="你的密钥"
uv run post-summarizer _posts --output summaries.json --concurrency 3
```

换兼容端点（如 DeepSeek）只需 `--base-url https://api.deepseek.com/v1 --model deepseek-chat`。

## 测试：不花真钱

把 LLM 调用隔离后，用 pytest 测纯函数和 mock 掉 API：

```python
import pytest
from pathlib import Path
from post_summarizer.core import load_posts

def test_load_posts(tmp_path):
    (tmp_path / "a.md").write_text(
        "---\ntitle: 测试文章\ntags: [x]\n---\n\n正文内容",
        encoding="utf-8",
    )
    posts = load_posts(tmp_path)
    assert len(posts) == 1
    assert posts[0].title == "测试文章"
    assert posts[0].slug == "a"
    assert "正文内容" in posts[0].body
```

`tmp_path` 是 pytest 内置 fixture，测试结束自动清理。调 API 的部分可注入假 `httpx.MockTransport` 或把 `summarize_one` 里的请求抽成单独函数再 monkeypatch，避免测试发真实请求（见[pytest 入门]({{ '/posts/python-pytest/' | relative_url }})）。

## 还能怎么扩展

| 需求 | 改法 |
| --- | --- |
| 失败不中断整批 | `gather(..., return_exceptions=True)`，跳过失败项并记录 |
| 支持更多模型/提示词 | 把 prompt 和模型配置写进 `pyproject.toml` 或参数 |
| 输出 Markdown 索引 | 在 `write_report` 里额外生成表格 |
| 增量处理 | 记录已处理 slug，只跑新增文章 |
| 接进 Actions | 定时运行并把结果提交回仓库（见[GitHub Actions 教程]({{ '/posts/github-actions-tutorial/' | relative_url }})） |

这个工具的结构也是 [MCP]({{ '/posts/mcp-tutorial/' | relative_url }}) 与 [Agent Tools]({{ '/posts/agent-tools-tutorial/' | relative_url }})里"把能力封装成清晰接口"的现实缩影——只是这里由 CLI 直接调用，没有包进协议。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [数据处理实战]({{ '/posts/python-data-processing/' | relative_url }}) |
| 卷四 · 本篇 | 用 Python 写一个 AI 小工具 |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

> 本篇是「Python 教程系列」最后一期。四卷 17 篇从基础语法、进阶特性、标准库与工程，到 HTTP、数据处理与 AI 实战，完整闭环。

## 踩坑与最佳实践

**API key 写进代码或提交**。用环境变量或 Secret。

**无并发上限**。用 `Semaphore` 限流，保护 API 配额。

**无超时**。网络故障会永久挂起，设 `timeout=30`。

**把整篇文章塞进 prompt**。截断到合理长度，控制 token 成本。

**所有错误都重试**。示例里对 HTTP 错误重试；生产可细化成只重试 429/5xx 与超时。

**测试发真实请求**。用 `tmp_path`、`MockTransport` 或依赖注入隔离外部调用。

## 小结

这个小工具把整个系列串成了一条线：

- `uv` 建项目、管理依赖与 CLI 入口
- `pathlib` + `re` 读取 Markdown，`dataclass` 定义数据结构
- `asyncio` + `httpx` + `Semaphore` 做限流并发请求
- 指数退避与 `raise from` 让错误可恢复、可溯源
- `pytest` 用临时目录和纯函数锁住行为
- 环境变量管密钥，不落地

从一行 `print("Hello")` 到一个能并发调 LLM、带重试、可测试、可打包发布的命令行工具——这就是四卷 17 篇要走完的路。

想深入的话，从这几个地方入手：

- [OpenAI API 文档](https://platform.openai.com/docs/)
- [DeepSeek API 文档](https://api-docs.deepseek.com/)
- [LLM 入门与实战]({{ '/posts/llm-tutorial/' | relative_url }})——本篇背后的模型与参数概念
