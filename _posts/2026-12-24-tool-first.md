---
title: 从零设计第一个 Agent Tool
date: 2026-12-24 15:57:00 +0800
categories: [技术教程]
tags: [Agent Tools, 实战]
---

这是「Agent Tools 开发教程系列」卷一第 1 篇。不谈框架，直接设计一个工具：`search_posts(keyword)`——让 Agent 在本站文章里按关键词找标题。

## 第 1 步：从真实能力需求出发

先问三件事：

| 问题 | 回答 |
| --- | --- |
| 模型缺什么能力？ | 不知道仓库里有哪些文章、标题是什么 |
| 这个能力是一次动作还是多步流程？ | 一次只读查询 |
| 怎么判断调用成功？ | 返回匹配的文章列表或"未找到" |

**能用一个工具说清的，别拆成五个；需要五步才能完成一件事的，别塞进一个万能工具。**

## 第 2 步：写工具定义骨架

用跨语言通用的 JSON Schema 风格（具体实现可映射到 [DSH 的 `defineTool`]({{ '/posts/dsh-plugin-tool/' | relative_url }})、OpenAI Function Calling 或 [MCP]({{ '/posts/mcp-tutorial/' | relative_url }})）：

```json
{
  "name": "search_posts",
  "description": "按关键词搜索博客文章标题，返回匹配的标题与 slug 列表。只搜索标题，不读取正文；需要读正文请用 get_post。",
  "parameters": {
    "type": "object",
    "properties": {
      "keyword": {
        "type": "string",
        "description": "要匹配的关键词，如 'GoatCounter' 或 'Jekyll'"
      },
      "limit": {
        "type": "integer",
        "description": "最多返回条数",
        "default": 10,
        "minimum": 1,
        "maximum": 50
      }
    },
    "required": ["keyword"]
  }
}
```

四部分齐全：**名称、描述、参数 schema、返回值约定**（返回值在下一节实现）。

## 第 3 步：实现执行函数

```python
from pathlib import Path
import re

POSTS_DIR = Path("_posts")

def search_posts(keyword: str, limit: int = 10) -> dict:
    hits = []
    for path in sorted(POSTS_DIR.glob("*.md")):
        text = path.read_text(encoding="utf-8")
        if not text.startswith("---"):
            continue
        front = text.split("---", 2)[1]
        m = re.search(r"^title:\s*(.+)$", front, re.M)
        if not m:
            continue
        title = m.group(1).strip()
        if keyword.lower() in title.lower():
            hits.append({"title": title, "slug": path.stem.split("-", 3)[-1]})
        if len(hits) >= limit:
            break
    return {"matches": hits, "total": len(hits), "truncated": len(hits) >= limit}
```

几个设计决定：

- **只读**：不写、不删任何文件
- **结构化返回**：`matches` / `total` / `truncated`，调用方与模型都能直接消费
- **有上限**：`limit` 防止一次吐出几十条
- **不拼自然语言**：返回数据而非"找到 3 篇文章：……"的字符串

## 第 4 步：跑通一次完整调用

```text
用户：「找一下讲 GoatCounter 的文章」
模型：调用 search_posts(keyword="GoatCounter")
工具：{"matches": [{"title": "GitHub Pages 入门与实战", "slug": "github-pages-tutorial"}], "total": 1, "truncated": false}
模型：基于结果回答并给出链接
```

检验点：

- 模型**选对了工具**（没有去调 `get_post` 或凭空回答）
- 参数**填对了**（`keyword` 是 "GoatCounter"）
- 结果**可直接用**（有标题和 slug）

## 第 5 步：按真实失败迭代

试着问"GoatCounter 怎么配置"：如果模型发现只搜标题找不到，需要再调 `get_post` 读正文，说明工具职责划分合理——**search 负责定位，get 负责读取**，各司其职。

如果模型频繁把正文搜索也交给 `search_posts`，就该改描述或另加 `search_content`，而不是让一个工具承担两种语义。

## 最小工具检查清单

```markdown
- [ ] 名称是动词+对象，一眼看懂做什么
- [ ] description 说清做什么、何时用、何时别用
- [ ] 参数有类型、有必填、有合理默认值与范围
- [ ] 返回结构化数据，带上限与截断标记
- [ ] 只读优先，无未声明的副作用
- [ ] 有验证用例（选对、填对、结果可用）
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 本篇 | 从零设计第一个 Agent Tool |
| 卷一 · 下一篇 | [工具描述：写给模型的 API 文档]({{ '/posts/tool-description/' | relative_url }}) |
| 概念基础 | [Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }}) |
| 总览 | [Agent Tools 开发学习路线总览]({{ '/posts/agent-tools-roadmap/' | relative_url }}) |
| 导航页 | [Agent Tools 系列]({{ '/agent-tools/' | relative_url }}) |

## 踩坑与最佳实践

**把多个职责塞进一个工具**。按动作拆开，描述才清楚。

**返回拼好的自然语言字符串**。返回结构化数据，解释交给模型。

**没有上限**。大结果会撑爆上下文。

**描述里只写"搜索文章"**。补清"只搜标题"与"读正文用 get_post"。

**顺手加了写操作**。工具职责单一，写操作单独暴露并审批。

## 小结

设计第一个工具的四步：**定职责 → 写定义（name/description/schema）→ 实现只读执行 → 跑通调用并迭代**。

好工具的核心特征：**动作清晰、描述准确、参数有约束、返回结构化、无隐藏副作用**。

下一篇专门打磨 description——模型选对工具的关键。

想深入的话，从这几个地方入手：

- [Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }})
- [工具描述：写给模型的 API 文档]({{ '/posts/tool-description/' | relative_url }})
