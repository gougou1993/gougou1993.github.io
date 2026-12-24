---
title: 工具描述：写给模型的 API 文档
date: 2026-12-24 15:57:00 +0800
categories: [技术教程]
tags: [Agent Tools, 提示词]
---

这是「Agent Tools 开发教程系列」卷一第 2 篇。工具定义会进入系统提示词，**名字和 description 是模型选择工具时唯一能看到的上下文**。描述写得好不好，直接决定调用准确率。

## 描述的四段式

```text
【做什么】在【什么场景】下使用；【关键限制】；【何时改用其他工具】
```

```json
{
  "name": "redis_keys",
  "description": "按 glob 模式扫描指定 Redis 连接的键名，返回匹配的键列表与总数。适合查找某类键的名称；不要用它读取键的值，读值请用 redis_get。pattern 支持通配符，如 'user:*'。结果默认最多返回 100 条并标注是否截断。"
}
```

拆开看：

| 段 | 作用 |
| --- | --- |
| 做什么 | 扫描键名，返回列表 |
| 场景 | 查找某类键的名称 |
| 关键限制 | 最多 100 条、标注截断 |
| 何时别用 | 读值请用 `redis_get` |

## 名字也是路由

| 名字 | 评价 |
| --- | --- |
| `search_posts` | 清楚：动作 + 对象 |
| `do_operation` | 糟糕：什么都可能是 operation |
| `get_user_info_ext_v2` | 糟糕：实现细节泄漏到接口 |
| `run` | 糟糕：无语义 |

规则：**动词开头、对象跟随、kebab_case 或 snake_case 统一、不含版本号与内部缩写**。

## 参数说明要带语义

```json
"pattern": {
  "type": "string",
  "description": "glob 模式，支持 '*' 与 '?'，例如 'user:*' 匹配所有 user 前缀的键；传 '*' 会扫描全库，建议先缩小范围"
}
```

不只是说"模式字符串"，还说清语法、例子与性能提示。模型据此更不容易填出 `user%` 这类错误格式。

## 常见描述反例

| 反例 | 问题 | 改法 |
| --- | --- | --- |
| "查询数据" | 太泛，与别的查询工具撞车 | 说清查什么、返回什么 |
| "执行 Redis 操作" | 隐含写权限，边界不清 | 明确只读扫描键名 |
| "高级搜索功能" | 无输入输出说明 | 给出参数与返回结构 |
| 复制实现注释 | 含内部细节，模型用不上 | 写调用方视角的契约 |
| 十几个同义关键词堆砌 | 稀释语义 | 选三五个高信号词 |

## 相似工具要互相划线

当工具集里出现职责接近的多个工具时，**在彼此的描述里显式区分**：

```text
redis_keys  → "只返回键名，不读值；读值用 redis_get"
redis_get   → "读取单个键的值；找键名先用 redis_keys"
redis_info  → "服务器运行状态，不遍历键"
```

这比指望模型自己猜边界可靠得多，也减少误调用与参数乱填。

## 描述与 Evals

把描述当可测试对象（见[测试与评估工具]({{ '/posts/tool-evaluation/' | relative_url }})与[ Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }})）：

```yaml
cases:
  - prompt: "看看 Redis 里 user:* 有哪些键"
    expect_tool: redis_keys
  - prompt: "读一下键 session:123 的值"
    expect_tool: redis_get
  - prompt: "Redis 内存占用怎么样"
    expect_tool: redis_info
```

改一处描述，跑一遍用例集，**一次只改一处**，才知道哪个词提升了准确率。

## 描述不是实现文档

别把以下信息塞进 description：

- 内部实现类名、文件路径、SQL 语句
- 认证机制的完整说明
- 长篇业务背景

需要时把这些放 `references/` 或工具文档，描述只保留**模型选工具与填参数所需的最小信息**。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [从零设计第一个 Agent Tool]({{ '/posts/tool-first/' | relative_url }}) |
| 卷一 · 本篇 | 工具描述：写给模型的 API 文档 |
| 卷二 · 下一篇 | [参数 Schema 设计]({{ '/posts/tool-schema/' | relative_url }}) |
| 概念基础 | [Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }}) |
| 总览 | [Agent Tools 开发学习路线总览]({{ '/posts/agent-tools-roadmap/' | relative_url }}) |
| 导航页 | [Agent Tools 系列]({{ '/agent-tools/' | relative_url }}) |

## 踩坑与最佳实践

**描述只写"做什么"不写"何时别用"**。相似工具会互相抢调用。

**把实现细节抄进描述**。增加噪音，模型用不上。

**参数 description 只有类型名**。补语法、格式、例子与限制。

**堆同义词**。选高信号词，保持语义聚焦。

**改描述不跑用例**。无法确认准确率是升是降。

## 小结

- 工具名 + description 是模型的路由依据，按"做什么 + 场景 + 限制 + 何时别用"写
- 名字用动词+对象，不含内部版本与缩写
- 参数说明带语法、例子与性能提示
- 相似工具在描述里互相划线，减少误调用
- 用 Evals 用例验证描述改动，一次改一处

下一篇进入契约细节：参数 Schema 怎么设计。

想深入的话，从这几个地方入手：

- [Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }})
- [测试与评估工具]({{ '/posts/tool-evaluation/' | relative_url }})
