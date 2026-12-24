---
title: Agent Tools 入门与实战
date: 2026-12-23 12:19:00 +0800
categories: [技术教程]
tags: [Agent, Tools, LLM, AI]
---

上一篇讲 MCP，解决的是"工具怎么标准化接入"。这篇往前一步，讲**工具本身该怎么设计**——同样接入一个工具，描述清楚不清、粒度合不合适、返回值精不精简，Agent 的表现可能天差地别。

Agent（智能体）和普通聊天机器人的区别，就在于它能调工具。模型负责"想"，工具负责"做"。工具设计得好，Agent 可靠；设计得糙，Agent 就会反复调错、参数乱填、被返回结果带偏。

> 本篇是 [Agent Tools 开发教程系列]({{ '/agent-tools/' | relative_url }}) 的概念基础篇；从零设计、契约、错误恢复、评估与治理见[系列总览]({{ '/posts/agent-tools-roadmap/' | relative_url }})。

## Agent 与工具的关系

一个能干活的 Agent，本质上是一个循环：

```text
用户目标
   ↓
模型推理：下一步该做什么？要不要调工具？
   ↓ 需要
生成工具调用（工具名 + 参数）
   ↓
执行工具，拿到结果
   ↓
结果回灌进上下文
   ↓
模型继续推理，直到任务完成
```

```text
Agent = 模型（推理） + 工具（执行） + 循环（迭代）
```

没有工具，模型只能输出文字；有了工具，它能查数据库、读写文件、调外部 API。上一篇的 MCP 是这套工具调用的"通信协议"，本篇关心的是"每个工具本身长什么样"。

### 工具定义的组成

一个工具通常包含四部分：

| 部分 | 作用 |
| --- | --- |
| 名称（name） | 模型据此选择工具 |
| 描述（description） | 说明何时用、能做什么、有什么限制 |
| 参数 schema | 参数名、类型、是否必填、取值范围 |
| 返回值 | 执行结果或错误信息，回灌进上下文 |

这四部分**全部进入模型上下文**。也就是说，工具定义本身就是提示词——这是理解工具设计的关键。

## 工具设计的六条原则

### 1. 描述清晰、可执行

描述是模型判断"该不该调这个工具"的唯一依据。

```text
❌ 差：查询数据

✅ 好：按模式扫描指定 Redis 连接中的键名，返回匹配的键列表。
     适合查找某类键的名称；不要用它读取键的值，读值请用 redis_get。
     pattern 支持 glob 通配符，如 "user:*"。
```

好的描述说清三件事：**做什么、什么时候用、什么时候别用**。

### 2. 参数少而准、类型明确

参数越多，模型填错的概率越高。

```text
❌ 差：search(query, type, limit, offset, sort, filter, include_deleted, ...)

✅ 好：search_posts(keyword: str, limit: int = 5)
```

要点：

- 必填参数只留真正必要的，其余给默认值
- 用枚举而非自由字符串（如 `mode: "light" | "dark"`）
- 类型注解要准确，必要时说明格式（`date: "YYYY-MM-DD"`）
- 别让模型猜隐晦的约定

### 3. 粒度合适

太碎：调一个工具完成一件事要连调五次，上下文被中间结果塞满。
太粗：一个 `do_everything(action, payload)` 把十种能力塞进一个工具，模型光选 action 就晕。

```text
❌ 差：do_everything(action="redis", op="get", payload={"key": "..."})

✅ 好：redis_get(connection: str, key: str)
      redis_keys(connection: str, pattern: str)
      redis_info(connection: str)
```

判断标准：**每个工具对应一个清晰的业务动作，名字能一眼看懂**。

### 4. 返回值精简、结构化

工具返回值会原样回到上下文。一次返回几万字符，不仅贵，还会把模型注意力淹没。

```text
❌ 差：把整个数据库表 dump 成 5000 行文本返回

✅ 好：返回前 20 行 + 总行数 + "结果已截断，可用更具体条件缩小范围"
```

要点：

- 默认限制条数，支持分页或过滤
- 返回结构化数据（JSON / 表格），别返回大段日志
- 大结果写到文件，只返回路径和摘要
- 带上必要元数据（总数、是否截断、时间戳）

### 5. 错误要可恢复

报错信息是给模型看的，要让它能据此修正下一次调用。

```text
❌ 差：Error: 500 Internal Server Error

✅ 好：连接 "prod" 不存在。可用连接：local、staging。
     请改用已有连接名，或先用 redis_test 测试连通性。
```

可操作的错误让 Agent 能自我纠偏；裸堆栈或含糊错误只会让它反复重试同样的错。

### 6. 幂等与安全边界

模型会犯错，工具不能让错误变成灾难：

- **读/写分离**：查询工具只读，修改工具单独列出
- **危险操作加确认**：删除、覆盖、执行任意命令要二次确认
- **可逆优先**：软删除优于硬删除，归档优于清空
- **幂等设计**：同一参数重复调用效果一致，网络重试才安全
- **范围限制**：文件工具锁在工作区内，越界拒绝

本站 DSH 插件文章里的 `mysql_query` 明确"仅只读 SQL，写操作会被拒绝"，`sticky_note_delete` 是"移到废纸篓而非永久删除"——都是这条原则的落地。

## 实战案例

### 案例一：从本站真实工具看好的设计

本站 DSH 插件文章介绍过一批工具，几个设计很值得拆解：

| 工具 | 设计亮点 |
| --- | --- |
| `redis_keys(pattern)` | 用 glob 模式缩小范围，避免全量扫描 |
| `mysql_query(只读 SQL)` | 能力边界写死在工具层，防误改数据 |
| `sticky_note_archive(query)` | 用标题关键词代替 id，用户不用记 UUID |
| `sticky_note_delete` | 软删除，可逆，降低误操作代价 |
| `redis_get(key)` | 单个职责，参数极简 |

共同点：**名字直白、参数少、边界明确、结果可控、操作可逆**。这些不是偶然，而是工具设计原则的具体体现。

### 案例二：把"万能工具"改造成工具集

常见反面设计：

```text
tool: run_operation
params: { module: str, action: str, payload: dict }
```

模型每次都要猜 `module` 和 `action` 有哪些合法值，`payload` 更是无约束的自由格式。稍有偏差就失败。

拆开之后：

```text
redis_get(connection, key)
redis_keys(connection, pattern)
redis_info(connection)
mysql_databases(connection)
mysql_tables(connection, database)
```

每个工具职责单一、参数有类型、描述能说清边界。模型选起来容易，出错率大幅下降。

> 经验法则：如果你需要写一大段文档解释 `payload` 里能放什么，说明这个工具该拆了。

### 案例三：工具编排与并行

复杂任务往往要多个工具配合：

```text
用户："把这篇博客里提到 GoatCounter 的文章找出来，总结配置步骤"

1. search_posts("GoatCounter")       → 得到文章列表
2. get_post(slug)                    → 读具体内容
3. （模型基于内容总结，不需要写工具）
```

独立工具还可以并行调用：

```text
同时调用：redis_info("local") + mysql_info("local")
→ 两个连接状态一次拿齐，省一轮往返
```

好的工具粒度让编排自然发生；太粗或太碎都会让编排变别扭。

### 案例四：一个最小 Agent 循环

用 Python 演示工具定义与调用闭环（呼应 uv 与 MCP 教程）：

```python
import json
from openai import OpenAI

client = OpenAI()

# 工具定义：描述 + 参数 schema
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "查询指定城市的当前天气。仅支持城市名，不支持经纬度。",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {"type": "string", "description": "城市名，如 北京"},
                },
                "required": ["city"],
            },
        },
    }
]

def get_weather(city: str) -> str:
    """模拟天气查询。真实项目里调天气 API。"""
    return json.dumps({"city": city, "temp": 22, "condition": "晴"})

messages = [{"role": "user", "content": "北京现在穿什么合适？"}]

# Agent 循环
for _ in range(5):
    resp = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=messages,
        tools=tools,
    )
    msg = resp.choices[0].message
    messages.append(msg)

    if not msg.tool_calls:
        print("最终回答：", msg.content)
        break

    for call in msg.tool_calls:
        args = json.loads(call.function.arguments)
        if call.function.name == "get_weather":
            result = get_weather(**args)
        else:
            result = "未知工具"
        messages.append({
            "role": "tool",
            "tool_call_id": call.id,
            "content": result,
        })
```

这个循环展示了全部关键环节：工具定义进上下文 → 模型输出 `tool_calls` → 执行函数 → 以 `role: "tool"` 回灌结果 → 模型继续推理。真实 Agent 框架（LangChain、OpenAI Agents SDK、DSH 等）都是在这个骨架上加了调度、错误处理、权限和循环上限。

> 注意循环上限 `range(5)`：防止模型陷入"调工具 → 失败 → 再调"的死循环，这是 Agent 必备的保护。

## 工具选择机制

模型怎么从一堆工具里挑对的那个？

- **靠描述匹配**：工具名和描述与当前任务的语义接近度
- **靠上下文线索**：对话里提到的对象、之前工具的结果
- **靠数量控制**：工具越少越准，超过二三十个就该考虑分组或路由

当工具很多时，常见做法是**按需暴露**：根据任务类型先选一组相关工具，或者用一个 `router` 工具先分流到子工具集。

工具描述里写清"什么时候别用"，能显著减少相似工具之间的误选——比如 `redis_keys` 明确说"不要用它读值，读值用 `redis_get`"。

## 评估与调试

工具调用的质量可以量化：

| 指标 | 含义 |
| --- | --- |
| 选择准确率 | 该调工具时调了、不该调时没调 |
| 参数正确率 | 参数名、类型、取值符合 schema 和语义 |
| 任务完成率 | 多步编排最终达成目标的比例 |
| 失败恢复率 | 出错后能自行修正并完成的比例 |
| 平均调用轮数 | 越少通常越高效 |

调试时重点看日志里的三样东西：

1. 模型为什么选了这个工具（回看当时的上下文和描述）
2. 传了什么参数（是否符合预期）
3. 返回了什么（是否过长、是否可操作）

多数"Agent 变笨"的问题，根因是工具描述含糊或返回值太吵，而不是模型本身。

## 踩坑与最佳实践

**描述含糊**。这是第一大坑。把描述当成给模型看的 API 文档写，写清用途、边界、例子。

**返回值爆炸**。默认截断、分页、摘要，别让一次查询撑爆上下文。

**静默失败**。工具出错却返回空字符串，模型会以为"没找到"而继续编。要返回明确、可操作的错误。

**无限循环**。设置最大轮数，检测重复调用同一工具同一参数，及时中止。

**权限过大**。给只读任务配了写工具，迟早出事。按任务最小化工具集。

**schema 与实现不一致**。声明了 `limit: int` 但代码没处理，或描述说"只读"实际能写——这类不一致会直接破坏信任。

**工具太多**。宁可精挑细选五六个，也别一口气塞三十个。

## 小结

Agent Tools 的核心不是"把函数暴露给模型"那么简单，而是**为模型设计一个清晰、可控、可恢复的能力接口**。

六条原则值得记住：**描述清楚、参数精简、粒度合适、返回可控、错误可恢复、权限有界**。上一篇 MCP 解决"怎么接"，本篇解决"接什么、怎么设计"；再往前，提示词工程管指令、上下文工程管信息、RAG 管知识——四层叠起来，才构成一个可靠的 Agent。

本站的 DSH 插件工具集就是一份现成的参考：`mysql_query` 的只读约束、`sticky_note_*` 的可逆操作、用关键词代替 id，每一条都能在前面的原则里找到对应。

想深入的话，从这几个地方入手：

- [OpenAI Function Calling 文档](https://platform.openai.com/docs/guides/function-calling)
- [Anthropic Tool Use 文档](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
- [MCP 规范中的 Tools 部分](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)
- 本站的 MCP 教程与 DSH 插件文章——看协议与工具设计的配合

> 最好的练习方式是拿一个自己写的功能，按六条原则重写它的描述、参数和返回值，再让 Agent 跑几个真实任务。对比改前改后的调用准确率，差别会很明显。
