---
title: MCP 入门与实战
date: 2026-12-23 12:17:00 +0800
categories: [技术教程]
tags: [MCP, LLM, Agent, AI]
---

前面三篇讲了提示词工程、上下文工程和 RAG。它们解决的是"怎么让模型说得好、看得准"。但 AI 要真正干活，还得能**动手**——查数据库、读文件、调接口。

MCP（Model Context Protocol）就是干这个的：它给"AI 怎么连接外部工具和数据"定了一套统一标准。本篇从使用者和开发者两个角度各给一个实战。

## MCP 是什么

没有统一标准时，每个 AI 应用要自己对接每个工具：

```text
AI 应用 A ──┬── 文件系统
            ├── 数据库
            └── Git

AI 应用 B ──┬── 文件系统   ← 重复造轮子
            ├── 数据库
            └── Git
```

N 个应用 × M 个工具 = N×M 套适配代码。这就是"集成地狱"。

MCP 的思路是加一层标准协议：

```text
AI 应用 A ─┐
AI 应用 B ─┼── MCP 协议 ── MCP Server（文件系统 / 数据库 / Git / ...）
AI 应用 C ─┘
```

工具方只需实现一个 MCP Server，任何支持 MCP 的客户端都能直接用；客户端也不用为每个工具单独写适配。**M×N 变成 M+N**。

MCP 由 Anthropic 于 2024 年开源，现在已成为事实标准，主流 AI 客户端和开发工具都在支持。

### 架构三角色

| 角色 | 是谁 | 职责 |
| --- | --- | --- |
| Host | AI 应用（如 DSH、Claude Desktop、IDE） | 管理连接、发起调用、呈现结果 |
| Client | Host 内部的协议客户端 | 与某个 Server 保持一对一连接 |
| Server | 提供能力的小程序 | 暴露工具、资源、提示词 |

### 三类核心能力

| 能力 | 英文 | 由谁控制 | 例子 |
| --- | --- | --- | --- |
| 工具 | Tools | 模型决定调用 | `redis_get`、`sticky_note_add` |
| 资源 | Resources | 应用按需读取 | 文件内容、数据库 schema |
| 提示词 | Prompts | 用户主动触发 | 预设的任务模板 |

最常用的是 **Tools**——模型根据对话判断该调用哪个工具、传什么参数，拿到结果后继续回答。

### 传输方式

- **stdio**：本地进程，通过标准输入输出通信，适合本机工具，最简单
- **Streamable HTTP**：远程服务，适合云端或团队共享的 MCP Server

## 和前面几篇的关系

这几篇其实是一条完整的链：

| 主题 | 解决的问题 |
| --- | --- |
| 提示词工程 | 怎么把指令说清楚 |
| 上下文工程 | 怎么给模型组装恰好够用的信息 |
| RAG | 怎么从知识库检索资料 |
| MCP | 工具和数据怎么标准化接入 |

RAG 解决"读什么"，MCP 解决"能做什么"。两者都服务于上下文工程——检索结果和工具返回值，最终都会变成上下文的一部分。

本站的 DSH 插件文章里介绍的 `sticky_note_add`、`redis_keys`、`mysql_query` 等能力，本质上就是"暴露给 AI 的工具"。如果按 MCP 标准来组织，任何 MCP 客户端都能直接复用，而不用为 DSH 单独适配一遍。

## 实战一：使用现成的 MCP Server

作为使用者，通常只需要在客户端配置文件里声明 server。一个典型的 stdio 配置：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/workspace"]
    },
    "blog": {
      "command": "uv",
      "args": ["run", "--directory", "/path/to/blog-mcp", "server.py"]
    }
  }
}
```

配置里每个 key 是一个 server 名字，`command` + `args` 告诉客户端怎么启动它。客户端启动后会和 server 握手，自动发现它提供的工具列表。

工具调用的完整流程：

```text
1. 客户端连接 server，调用 tools/list 获取工具清单和参数 schema
2. 把工具定义放进上下文，模型就知道"有哪些能力可用"
3. 用户提问，模型判断需要调用某个工具，生成结构化参数
4. 客户端调用 tools/call，server 执行并返回结果
5. 结果回到上下文，模型据此生成最终回答
```

注意第 2 步：**工具描述和参数 schema 本身就是上下文的一部分**。描述写得清不清楚，直接决定模型会不会调对工具。这和提示词工程是同一个道理。

> 参考本站 DSH 插件的写法：每个工具都说明了"能做什么、参数是什么、有什么限制"，比如 `mysql_query` 明确标注"仅只读 SQL"——好的工具描述能显著减少误调用。

## 实战二：手写一个最小 MCP Server

下面用 Python + 官方 `mcp` SDK，做一个连接本站博客的 server，暴露两个工具：

- `search_posts(keyword)`：按关键词搜索文章
- `get_post(slug)`：读取指定文章的标题和摘要

### 初始化项目

沿用前面 uv 教程的方式：

```bash
uv init blog-mcp
cd blog-mcp
uv add "mcp[cli]"
```

### 编写 server.py

```python
from pathlib import Path
from mcp.server.fastmcp import FastMCP

POSTS_DIR = Path("/path/to/blog/_posts")
mcp = FastMCP("blog")


def _front_matter(text: str) -> dict[str, str]:
    """解析简单的 YAML front matter（仅取标量字段）。"""
    if not text.startswith("---"):
        return {}
    block = text.split("---", 2)[1]
    result = {}
    for line in block.strip().splitlines():
        if ":" in line:
            key, value = line.split(":", 1)
            result[key.strip()] = value.strip()
    return result


@mcp.tool()
def search_posts(keyword: str) -> str:
    """按关键词搜索博客文章，返回标题和 slug 列表。"""
    hits = []
    for path in sorted(POSTS_DIR.glob("*.md")):
        text = path.read_text(encoding="utf-8")
        meta = _front_matter(text)
        title = meta.get("title", path.stem)
        if keyword.lower() in text.lower():
            slug = path.stem.split("-", 3)[-1]
            hits.append(f"- {title} (/posts/{slug}/)")
    return "\n".join(hits) if hits else "未找到匹配的文章"


@mcp.tool()
def get_post(slug: str) -> str:
    """按 slug 读取一篇文章的标题、标签和正文前 300 字。"""
    matches = list(POSTS_DIR.glob(f"*-{slug}.md"))
    if not matches:
        return f"未找到文章：{slug}"
    text = matches[0].read_text(encoding="utf-8")
    meta = _front_matter(text)
    body = text.split("---", 2)[-1].strip()
    return (
        f"标题：{meta.get('title', slug)}\n"
        f"标签：{meta.get('tags', '')}\n"
        f"正文：{body[:300]}"
    )


if __name__ == "__main__":
    mcp.run(transport="stdio")
```

几个关键点：

- `FastMCP` 是 SDK 提供的高层封装，用装饰器 `@mcp.tool()` 就能把一个函数注册成工具
- **函数的 docstring 就是工具描述**，模型靠它判断何时调用——务必写清楚
- **类型注解生成参数 schema**，客户端据此校验参数
- 返回值是字符串，尽量简短、结构化，别把整篇文章一股脑倒进上下文
- `transport="stdio"` 适合本地使用

### 客户端配置

把刚写的 server 加进客户端配置：

```json
{
  "mcpServers": {
    "blog": {
      "command": "uv",
      "args": ["run", "--directory", "/path/to/blog-mcp", "server.py"]
    }
  }
}
```

重启客户端，问一句"搜索一下关于 GoatCounter 的文章"，模型就会调用 `search_posts`，再用 `get_post` 读细节，最后基于结果回答。

### 调试

用官方 CLI 直接测，不用连客户端：

```bash
uv run mcp dev server.py
```

它会起一个调试界面，能单独列出工具、手动传参调用、看返回值。

## 安全与权限

MCP 让模型获得了**执行外部操作的能力**，这比纯文本生成风险高得多：

- **最小权限**：server 只暴露必要的工具，能只读就别给写权限。本站 DSH 的 `mysql_query` 明确只接受只读 SQL，就是这个思路
- **危险操作确认**：删除、写入、执行命令这类工具，应该有二次确认或人工审批
- **沙箱隔离**：文件工具限定在指定工作区目录内，越界拒绝
- **防工具链注入**：检索到的外部内容里可能藏有"调用某工具删除文件"的指令，工具参数要校验，别让模型无条件执行内容里的命令
- **凭据隔离**：API key、数据库密码通过环境变量传入，不写进 server 代码或工具描述
- **审计与日志**：记录谁在什么时候调了什么工具，便于追溯

> 给模型一个工具，等于给它一只手。先想清楚这只手能碰到什么，再决定接不接。

## 生态与常见坑

**工具描述质量**。这是影响准确率最大的因素之一。描述含糊、参数说明不清，模型就会调错或漏调。写描述时像给同事写 API 文档一样具体。

**返回值噪音**。一个工具返回 5000 行日志，会直接撑爆上下文。server 侧应该做截断、摘要、分页——和 RAG 里控制工具结果膨胀是同一个原则。

**工具数量过多**。一次塞几十个工具，模型选择困难，还占 token。按场景启用相关工具集。

**server 安装与来源**。第三方 MCP Server 能执行本地代码，装之前确认来源可信，优先官方或开源审查过的。

**版本兼容**。协议和 SDK 仍在演进，客户端与 server 的版本要匹配，遇到连接失败先看双方日志。

## 小结

MCP 的核心价值是**把"AI 接工具"从 N×M 的重复适配，变成一套统一协议**。

- 作为使用者：在客户端配置 `mcpServers`，剩下的交给协议自动发现
- 作为开发者：用 SDK 把函数注册成工具，写好描述和参数类型，就能被任何 MCP 客户端使用
- 作为设计者：记住工具即能力，最小权限、控制返回体积、防注入

它和前面三篇拼在一起：提示词工程让指令清晰，上下文工程让信息精准，RAG 让知识可查，MCP 让能力可接。四层合起来，才是一个完整的 AI 应用上下文。

本站的 DSH 插件工具和工作区里的分层配置，都是这套思路的现实映射。想亲自动手，就用上面的 `blog-mcp` 示例，把本站 `_posts/` 接进去跑一遍——能从 zero 到 one 体会协议怎么工作。

想深入的话，从这几个地方入手：

- [MCP 官方文档](https://modelcontextprotocol.io/)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP Server 示例集](https://github.com/modelcontextprotocol/servers)
- 本站的 DSH 插件文章——看真实工具是怎么描述和约束能力的

> 最好的学习方式是先当使用者接一个现成 server，感受工具自动发现的过程；再照着上面的例子手写一个，用 `mcp dev` 单独调通。两遍下来，协议就清楚了。
