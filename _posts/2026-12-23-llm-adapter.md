---
title: DSH 自定义 LLM 适配器
date: 2026-12-23 19:39:00 +0800
categories: [DSH插件开发]
tags: [DSH, LLM, Adapter, Cordis]
---

DSH 不绑定某一家模型服务：`ctx.llm` 是一个适配器 seam，不同提供方以插件形式挂进来。要接一家新模型（或自建网关），就写一个 **LLM 适配器**。

这是卷三第 8 篇，基于安装版 `docs/user/develop/practice/llm-adapter.zh.md`，具体接口以 `@deepseek-ai/dsh-llm` 导出的 TypeScript 类型为准。

## 适配器是什么

LLM 适配器是一个继承 `LlmAdapter`、实现 `stream()` 方法的类。它的职责是双向转换：

```text
Harness 的提供方无关请求（GenerateOptions）
        ↓ 适配器转换
具体提供方的 API 调用
        ↓ 适配器转换
Harness 的分片协议（StreamChunk）
```

Agent loop 只认 `StreamChunk`，不关心上游是哪家 API。这让模型切换成为配置问题，而不是核心改动。

## 最小实现

```ts
import type { Context } from '@deepseek-ai/cordis'
import Schema from '@deepseek-ai/schemastery'
import { LlmAdapter, type GenerateOptions, type StreamChunk } from '@deepseek-ai/dsh-llm'

class MyAdapter extends LlmAdapter {
  private apiKey: string

  constructor(apiKey: string) {
    super()
    this.apiKey = apiKey
  }

  async *stream(options: GenerateOptions): AsyncIterable<StreamChunk> {
    // 1. 把 options.messages 转成提供方格式
    // 2. 调用流式 API
    // 3. 把响应转成 StreamChunk 序列
  }
}

export interface Config {
  apiKey: string
  providers: string[]
}

export const Config: Schema<Config> = Schema.object({
  apiKey: Schema.string().required(),
  providers: Schema.array(Schema.string()).required(),
})

export const name = 'my-llm-adapter'
export const inject = ['llm']

export function apply(ctx: Context, config: Config) {
  const adapter = new MyAdapter(config.apiKey)
  ctx.llm.registerAdapter(config.providers, adapter)
}
```

`Config` 沿用卷二第 3 篇的写法；`inject = ['llm']` 保证注册表就绪；注册同样是副作用，插件卸载时自动撤销。

## StreamChunk 协议

`stream()` 必须按固定协议生成分片：

```ts
async function* exampleChunks(): AsyncIterable<StreamChunk> {
  // 1. 文本块开始
  yield { type: 'block-start', index: 0, blockType: 'text' }

  // 2. 文本增量
  yield { type: 'text-delta', index: 0, text: 'Hello' }
  yield { type: 'text-delta', index: 0, text: ' world' }

  // 3. 文本块结束，附完整块
  yield {
    type: 'block-end',
    index: 0,
    block: { type: 'text', text: 'Hello world' },
  }

  // 4. 工具调用块
  yield { type: 'block-start', index: 1, blockType: 'tool-call' }
  yield {
    type: 'tool-call-delta',
    index: 1,
    id: brandString<ToolCallId>('call-123'),
    name: 'bash',
    argumentsDelta: '{"command":"ls"}',
  }
  yield {
    type: 'block-end',
    index: 1,
    block: {
      type: 'tool-call',
      id: brandString<ToolCallId>('call-123'),
      name: 'bash',
      arguments: '{"command":"ls"}',
    },
  }

  // 5. token 用量
  yield { type: 'usage', usage: { inputTokens: 100, outputTokens: 50 } }

  // 6. 结束原因
  yield { type: 'finish', reason: { kind: 'stop' } }
  // 或 { kind: 'tool-calls' } 请求执行工具
}
```

关键规则：

- 每个 `block-start` 必须有对应的 `block-end`
- `index` 从 0 递增，标识内容块顺序
- `tool-call-delta` 的 `argumentsDelta` 是原始 JSON 文本增量，可分多个分片
- `usage` 必须在 `finish` 之前生成
- `finish` 必须是最后一个分片

## GenerateOptions 与模型发现

`stream(options)` 接收 `GenerateOptions`，包含模型、推理强度 ID、对话历史、系统提示词、工具 schema、生成参数、停止序列和中止信号。适配器要把支持的字段映射到具体 API；**不支持的字段应抛出带稳定 code 的 `LlmError`，不得静默丢弃**。

还要覆写 `resolveModel(provider, model, signal?)`，在一次查询里返回确切的提供方／模型身份及可选元数据（如 `context`、`reasoning`）。推理元数据包含有序的不透明 ID、展示名称和可选默认值；要保留上游给出的权威可选列表（包括 `off`），不要自作主张提升成核心枚举。异步查询必须响应 `signal`，保证取消能干净停稳。

如果适配器能向选择器公布模型选项，再覆写 `listModels()`。

## 在 cordis.yml 中注册

```yaml
- id: my-llm
  name: './src/my-llm-adapter.ts'
  config:
    apiKey: !!js process.env.MY_API_KEY
    providers:
      - my-provider

- id: agent-loop
  name: '@deepseek-ai/dsh-agent-loop'
```

`apiKey` 用 `!!js process.env.MY_API_KEY` 从环境变量取，不写进配置文件。第一个参数是该适配器处理的提供方路由列表，`GenerateOptions.provider` 据此选择适配器，`model` 则传适配器拥有的模型 id。

循环不会从配置自动启动 Agent；应用插件通过 `ctx.agents.create({ sessionId, agentOptions: { provider: 'my-provider', model: 'my-model-v1' } })` 创建。

## 错误处理与可观测性

传输和协议故障要用带稳定 code 的 `LlmError` 抛出：

- `new LlmError` 只接受 `LLM_FAILURE_CODES` 中的内置 code
- 自定义 code 用 `LlmError.fromFailure(...)` 抛出
- agent loop 会保留 error 及其 code 用于诊断和策略处理，**不要依赖普通 `Error` 被自动转换**

每个提供方 HTTP 请求还必须合并 `attributionHeaders()`，并传递 `options.signal`：

```ts
const response = await fetch(this.endpoint, {
  method: 'POST',
  headers: {
    'content-type': 'application/json',
    ...attributionHeaders(),
  },
  body: JSON.stringify({ model: options.model, messages: options.messages }),
  signal: options.signal,
})
if (!response.ok) {
  throw LlmError.fromFailure({
    message: `Provider API error: ${response.status}`,
    code: 'PROVIDER_HTTP_ERROR',
    status: response.status,
  })
}
```

## 实战参考

仓库里有两个完整实现可对照：

| 适配器 | 特点 |
| --- | --- |
| `packages/llm/llm-deepseek/` | 使用 Messages API 的 DeepSeek 适配器 |
| `packages/llm/llm-pi-ai/` | 不同 API 格式的 Pi AI 适配器 |

对比两者，能直观看到同一套 harness 契约如何落在不同提供方 SDK 之上。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [通过提示词配置持久化插件]({{ '/posts/dynamic-cordis/' | relative_url }}) |
| 卷三 · 本篇 | 自定义 LLM 适配器 |
| 卷三 · 下一篇 | Host 服务 + Client UI 组合（待发布） |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**`block-start` 没有配对的 `block-end`**。流式协议会失败，务必成对生成。

**`finish` 不是最后一个分片**，或 `usage` 跑到了 `finish` 之后。顺序有硬性要求。

**静默丢弃不支持的 `GenerateOptions` 字段**。应抛带稳定 code 的 `LlmError`，否则行为难以排查。

**用普通 `Error` 报 API 故障**。agent loop 不保留普通错误的 code，用 `LlmError` / `fromFailure`。

**漏传 `options.signal` 与 `attributionHeaders()`**。前者影响取消，后者影响请求归属。

**把 apiKey 写进配置文件**。用环境变量注入。

## 小结

自定义 LLM 适配器的核心是**把提供方差异收进一个 `stream()` 方法**：接收 `GenerateOptions`，按 `StreamChunk` 协议产出文本、工具调用、用量与结束原因；`resolveModel` 负责模型与推理能力发现；`LlmError` 与 `attributionHeaders()` 保证错误可诊断、请求可归属。

配合 `ctx.llm.registerAdapter()` 与 `Config` 配置，换模型就只是换一段插件配置——这正是 Cordis 服务 seam 的价值。

想深入的话，从这几个地方入手：

- 安装版 `docs/user/develop/practice/llm-adapter.zh.md`——本篇对应的官方原文
- 安装版 `docs/subsystems/llm-streaming.zh.md`——消息与流式词汇表
- 安装版 `packages/llm/llm-deepseek/` 与 `llm-pi-ai/`——两个真实适配器实现
