---
title: 返回值与输出契约
date: 2026-12-24 15:57:00 +0800
categories: [技术教程]
tags: [Agent Tools, 输出契约]
---

这是「Agent Tools 开发教程系列」卷二第 2 篇。工具返回值会**原样回到上下文**，既影响模型推理，也占 token 预算。好的输出契约是：结构化、精简、可截断、可程序化消费。

## 结构化数据，不拼散文

```json
{
  "matches": [
    {"title": "GitHub Pages 入门与实战", "slug": "github-pages-tutorial"}
  ],
  "total": 1,
  "truncated": false
}
```

优于：

```text
我找到了 1 篇相关文章：GitHub Pages 入门与实战，链接是 /posts/github-pages-tutorial/。
```

理由：

- 模型不用从自然语言里解析 id 与字段
- 程序化调用（PTC / 代码模式）能直接取字段
- 字段稳定，便于测试与渲染卡片

[ DSH 的 `defineTool`]({{ '/posts/dsh-plugin-tool/' | relative_url }})把这件事拆成两层：`output.schema` 定义规范 JSON 值，`output.render` 转成模型可见内容。这个分离值得借鉴。

## 默认限量与截断标记

```json
{
  "items": ["...100 条..."],
  "total": 1247,
  "returned": 100,
  "truncated": true,
  "hint": "结果已截断，请用更具体的 pattern 缩小范围"
}
```

四个字段解决四个问题：

| 字段 | 作用 |
| --- | --- |
| `items` | 当前返回的数据 |
| `total` | 总匹配数（知道还有多少） |
| `truncated` | 是否截断（机器可判） |
| `hint` | 下一步建议（帮模型自修） |

**别静默截断**：只返回前 100 条而不告诉模型还有 1147 条，模型会以为这就是全部，得出错误结论。

## 大结果落盘，只回路径与摘要

当结果天然很大（文件内容、数据库 dump、长日志）：

```json
{
  "path": "/tmp/query-result-123.json",
  "summary": "共 5000 行，其中 ERROR 12 条、WARN 143 条",
  "size_bytes": 284512
}
```

正文写文件，上下文只放元数据与摘要，需要局部时再用读取工具按范围取（见[异步迭代与 Stream]({{ '/posts/javascript-streams/' | relative_url }})里的流式思路）。

## 空结果与"未找到"

```json
{"matches": [], "total": 0, "truncated": false}
```

空结果也是**成功**，返回结构化空集合，不要抛异常，也不要返回含糊的字符串。区分三件事：

| 情况 | 返回 |
| --- | --- |
| 找到了 | 结构化数据 |
| 没找到 | 空集合 + total=0 |
| 执行失败 | 错误（见[错误设计]({{ '/posts/tool-errors/' | relative_url }})) |

## 成功状态里的领域信息

有些"不理想但合法"的结果不该算工具失败：

```json
{"ok": false, "reason": "余额不足", "balance": 30, "required": 100}
```

把业务状态写进规范值，让模型理解原因并决定是否补款；只有传输、权限、参数等执行故障才抛异常。

## 单位、时区与格式一致

- 时间统一 ISO 8601 带时区
- 金额用字符串或最小货币单位整数，避免浮点误差
- 字节数、毫秒等带单位字段名（`size_bytes`、`duration_ms`）
- 同一工具的字段名跨调用保持一致，别有时 `title` 有时 `name`

## 输出 schema 与渲染分离

```json
// output.schema
{"type": "object", "properties": {"count": {"type": "integer"}, "items": {"type": "array"}}}

// output.render（面向模型 / UI 的展示）
"共 3 条匹配：\n- ...\n"
```

好处：程序拿精确数据，人与模型看友好展示，两者互不污染。

## 输出契约清单

```markdown
- [ ] 返回结构化 JSON，字段稳定
- [ ] 有上限与 truncated 标记
- [ ] 空结果返回空集合，不算失败
- [ ] 大结果落盘，只回路径与摘要
- [ ] 时间、金额、单位格式统一
- [ ] 业务状态与执行错误区分
- [ ] 输出 schema 与实现一致，有契约测试
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [参数 Schema 设计]({{ '/posts/tool-schema/' | relative_url }}) |
| 卷二 · 本篇 | 返回值与输出契约 |
| 卷二 · 下一篇 | [错误设计与可恢复性]({{ '/posts/tool-errors/' | relative_url }}) |
| 总览 | [Agent Tools 开发学习路线总览]({{ '/posts/agent-tools-roadmap/' | relative_url }}) |
| 导航页 | [Agent Tools 系列]({{ '/agent-tools/' | relative_url }}) |

## 踩坑与最佳实践

**返回拼好的自然语言**。字段无法程序化消费，模型解析易错。

**静默截断**。模型误以为拿到全部，结论出错。

**没找到就抛异常**。空集合是合法成功结果。

**一次性返回几万行**。撑爆上下文，应落盘 + 摘要。

**字段名与单位各处不一致**。调用方与模型都困惑。

## 小结

- 工具输出应是**结构化、精简、可截断、可程序化消费**的规范值
- 默认限量，配 `total` / `truncated` / `hint` 让模型知道是否要缩小范围
- 空结果用空集合表示；大结果落盘只回摘要
- 业务状态写进返回值，执行故障才抛异常
- 输出 schema 与展示渲染分离

下一篇讲错误：怎么让失败变成模型能自我修正的反馈。

想深入的话，从这几个地方入手：

- [DSH 插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }})
- [参数 Schema 设计]({{ '/posts/tool-schema/' | relative_url }})
