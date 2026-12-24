---
title: 参数 Schema 设计
date: 2026-12-24 15:57:00 +0800
categories: [技术教程]
tags: [Agent Tools, Schema]
---

这是「Agent Tools 开发教程系列」卷二第 1 篇。模型生成的参数是工具最不可控的输入：可能漏字段、错类型、超范围、填出非法组合。Schema 是第一道防线。

## 用 JSON Schema 表达契约

```json
{
  "type": "object",
  "properties": {
    "connection": {
      "type": "string",
      "description": "连接名，如 local、staging"
    },
    "pattern": {
      "type": "string",
      "description": "glob 模式，如 'user:*'"
    },
    "limit": {
      "type": "integer",
      "description": "最多返回条数",
      "default": 100,
      "minimum": 1,
      "maximum": 500
    }
  },
  "required": ["connection", "pattern"],
  "additionalProperties": false
}
```

| 关键字 | 作用 |
| --- | --- |
| `type` | 类型约束（string/integer/number/boolean/array/object） |
| `required` | 必填字段 |
| `default` | 缺省值 |
| `enum` | 限定可选值 |
| `minimum` / `maximum` / `minLength` / `maxLength` | 范围与长度 |
| `pattern` | 字符串格式正则 |
| `items` | 数组元素类型 |
| `additionalProperties: false` | 拒绝未声明字段 |

## 少参数、强类型

参数越多，模型填错概率越高。经验：

- **必填参数只留真正必要的**（通常 1–3 个）
- 可选参数给合理默认值
- 用 `enum` 替代自由字符串：`"view": {"enum": ["active", "archive", "trash"]}`
- 用专门的 `type` 代替"字符串里塞一切"：日期、数字、布尔不要用 string

```json
"view": {
  "type": "string",
  "enum": ["active", "archive", "trash"],
  "default": "active",
  "description": "查看哪个视图：active 主列表、archive 已归档、trash 废纸篓"
}
```

枚举值本身也要自解释，别用 `0/1/2` 之类的魔法数字让模型猜。

## Schema 管不了的业务约束

JSON Schema 擅长结构与范围，以下约束要在执行函数里补校验：

| 约束 | 例子 | 处理 |
| --- | --- | --- |
| 非空字符串 | `keyword` 不能是纯空白 | `if not keyword.strip(): raise ToolArgsError(...)` |
| 跨字段规则 | `start_date <= end_date` | 执行前比较 |
| 资源存在性 | 连接名 `prod` 不在允许列表 | 返回可用连接列表 |
| 组合限制 | `mode=all` 时不能传 `limit` | 显式拒绝并说明 |

**错误信息要可操作**：不要只说"参数错误"，要说"`prod` 连接不存在，可用连接：local、staging"。这样模型能自行修正下一次调用（见[错误设计与可恢复性]({{ '/posts/tool-errors/' | relative_url }})）。

## 别让模型猜隐晦约定

```json
// ❌ 猜格式
"date": {"type": "string", "description": "日期"}

// ✅ 明确格式与例子
"date": {"type": "string", "pattern": "^\\d{4}-\\d{2}-\\d{2}$",
         "description": "日期，格式 YYYY-MM-DD，如 2026-12-24"}
```

能结构化就别字符串化：与其让模型拼 `"user:* AND active"`，不如给 `pattern` 与 `active_only: boolean` 两个明确字段。

## 嵌套对象与数组

```json
"filters": {
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "field": {"type": "string", "enum": ["status", "category"]},
      "value": {"type": "string"}
    },
    "required": ["field", "value"],
    "additionalProperties": false
  },
  "description": "筛选条件列表，条件之间为 AND 关系"
}
```

嵌套别超过两层；太复杂时拆成多个工具或用更简单的参数表达。

## Schema 与实现必须一致

- 声明了 `default` 就要在代码里应用
- 声明了 `enum` 就要在代码里接受这些值
- 声明了 `additionalProperties: false` 就别依赖额外字段
- 改 schema 时同步改测试与文档

不一致会让模型按 schema 填参却被实现拒绝，是最难排查的一类问题。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [工具描述]({{ '/posts/tool-description/' | relative_url }}) |
| 卷二 · 本篇 | 参数 Schema 设计 |
| 卷二 · 下一篇 | [返回值与输出契约]({{ '/posts/tool-output/' | relative_url }}) |
| 相关 | [DSH 插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }}) |
| 总览 | [Agent Tools 开发学习路线总览]({{ '/posts/agent-tools-roadmap/' | relative_url }}) |
| 导航页 | [Agent Tools 系列]({{ '/agent-tools/' | relative_url }}) |

## 踩坑与最佳实践

**所有参数都是自由 string**。用类型、枚举与格式约束。

**必填参数太多**。只留必要的，其余给默认值。

**隐晦约定不写进 schema**。明确格式、例子与单位。

**schema 与实现不一致**。用契约测试同步验证。

**业务约束全塞进正则**。可读性差且难维护，放回代码校验并给可操作错误。

## 小结

- Schema 是工具输入的第一道防线：类型、必填、默认值、枚举、范围、禁止额外字段
- 少参数、强类型、明确格式与例子，别让模型猜
- Schema 表达不了的约束（非空、跨字段、资源存在）在执行函数里补校验，并给可操作错误
- 声明与实现必须一致，用契约测试锁住

下一篇讲输出侧：返回值怎么设计才让模型好用、又不撑爆上下文。

想深入的话，从这几个地方入手：

- [JSON Schema 规范](https://json-schema.org/)
- [DSH 插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }})
