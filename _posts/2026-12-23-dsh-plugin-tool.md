---
title: DSH 插件工具开发：从 defineTool 到策略与渲染
date: 2026-12-23 19:35:00 +0800
categories: [DSH插件开发]
tags: [DSH, DSH Plugin, Tools, Cordis]
---

上一篇做出了一个只打日志的插件。要让 Agent 真的能"动手"，得给它注册工具。这一篇讲 DSH 里工具的定义方式、`execute` 的约定、权限策略与结果渲染，最后对照本站那批真实插件看看好工具长什么样。

基于安装版 `docs/user/develop/basic/tool.zh.md` 与 `docs/cookbook/adding-a-tool.zh.md`，具体 API 以你本机版本为准。

## 最小工具：greet

沿用[第一个 DSH 插件]({{ '/posts/first-dsh-plugin/' | relative_url }})的 `scratch-plugin` 目录，把 `my-plugin.ts` 换成：

```ts
import type { Context } from '@deepseek-ai/cordis'
import { defineTool } from '@deepseek-ai/dsh-tools'

export const name = 'greet-tool'
export const inject = ['tools']

export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'greet',
    description: 'Greet someone by name.',
    parameters: {
      name: { type: 'string', required: true, description: 'The name to greet' },
    },
    output: {
      schema: { type: 'string' },
      render: (_args, value) => [{ type: 'text', text: value }],
    },
    async execute(args) {
      return `Hello, ${args.name}!`
    },
  }))
}
```

几个关键点：

- `inject = ['tools']` 让 Cordis 等待工具注册表就绪，`apply` 里可以放心用 `ctx.tools`
- `defineTool` 根据 `parameters` 推导并校验 `args`，`execute` 里的 `args` 已经是带类型的 `{ name: string }`
- `output.schema` 声明规范返回值，`output.render` 把规范值转成面向模型的内容
- 注册是副作用：插件 fiber 释放时工具自动注销

启动并调用：

```bash
pnpm dsh web --patch ./scratch-plugin/cordis.yml
```

在 Web UI 里输入 `Use the greet tool to greet Ada.`，模型就能调用 `greet` 并收到 `Hello, Ada!`。

> schema 会自动流入系统提示词的组装过程——所以**工具名和描述本身就是提示词**，写得含糊，模型就选不对、填不对参数。

## execute() 的约定

生产级工具要遵守几条硬规则（见 `cookbook/adding-a-tool.zh.md`）：

### 参数已校验，但业务约束要自己查

`defineTool` 在 `execute` 前按 `ParameterSchemaSpec` 校验类型、必填键、字面量约束、联合分支和嵌套值。但 schema 表达不了的约束（非空字符串、正数、跨字段规则）仍要在 `execute` 里手动检查，用 `ToolArgsError` 拒绝。

### 返回规范 JSON 值，不返回内容块

`execute` 只返回 `output.schema` 声明的规范值，注册表会快照为无损 JSON、校验并冻结，再交给 `output.render(args, value)`。工具主体不要自己拼内容块，也别逼调用方从自然语言里解析 id 和字段。

### 错误要可恢复

抛异常或返回无效值会被记为 `isError`。每种预期失败应抛出带稳定 `code` 的 `HarnessError` 子类，让模型能据此修正下一次调用。裸 `Error` 丢掉 error code，也不利于排查。

### 遵守 exec.signal

第二个参数 `exec` 携带不可变身份与 `signal`：

```ts
async execute(args, exec) {
  return readFile(args.path, { encoding: 'utf8', signal: exec.signal })
}
```

取消时让 signal 的 reason 或 `AbortError` 直接传播，不要包装成普通 `Error`，注册表会记录为 `ABORTED`。

## 策略与观测：别把权限写死在工具里

一个重要的架构原则：**部署策略内建到工具里，不如放到扩展点上**。DSH 的工具流水线提供了几个钩子：

| 扩展点 | 用途 |
| --- | --- |
| `tools/pre-execute` | 允许 / 拒绝 / 询问，实现权限门禁 |
| `ctx.tools.guard()` | 最终的单调拒绝，后续监听器无法撤销 |
| `tools/execute` | 加截止时间、重试或指标收集 |
| `tools/post-execute` | 替换展示内容、阻止结果、附加上下文 |
| `tools/result` | 只读观测归一化结果 |

这样同一个工具在不同部署里可以有不同权限策略——个人环境全自动放行，企业环境要求审批，不必改工具代码。

本站那批数据库插件正是这个思路的现成案例：`mysql_query` 在工具层声明"仅只读 SQL"，危险操作则由面板手动完成；便签的删除是软删除（移到废纸篓），可逆。这两条都是"最小权限 + 可逆优先"在工具设计上的落地，细节见[Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }})。

## 面向 UI 的渲染

工具的 `output.render` 决定模型看到什么；**UI 卡片**是另一项独立关注点，通过 `presentCall` / `presentResult` 声明：

- `presentCall(args)` → 调用中的卡片（`generic` / `terminal` / `diff`）
- `presentResult(args, { content, isError, meta })` → 完成后的卡片（`generic` / `terminal` / `diff` / `read` / `search` / `web`）

例如文件写入工具用 `diff` 卡片展示改动，grep 工具用 `search` 卡片展示分组匹配并标注是否截断。

硬性规则：**这些展示方法必须是纯函数**——实时流式输出和会话日志回放都会运行它们，因此不做 I/O、不读会话状态、不用时钟或随机数。需要结果期事实（如已应用的 hunk）时，用 `output.presentationMeta(args, value)` 派生并持久化到 `tool/result`，回放时再重建。

## 进阶能力

**后台任务**：长工作通过 producer 配置 `run_in_background`，用 `ctx.jobs.start({ kind, label, owner: exec.agent, run })` 注册，返回类型化句柄如 `{ kind: 'background', jobId }`，由 `job_kill` / `job_output` 统一控制。发布 id 后要用任务自己的取消信号，而不是 `exec.signal`。

**PTC mode**：注册表里的可见工具自动成为 `await tools.<name>(args)` 形式的编程调用，类型从同一组 schema 派生，重新进入正常执行流水线。因此把 `output.schema` 设计成实用的程序化 API 很有价值——直接返回句柄与字段，把给人看的解释放进 `output.render`。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 | [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }}) |
| 卷二 · 前一篇 | [第一个 DSH 插件]({{ '/posts/first-dsh-plugin/' | relative_url }}) |
| 卷二 · 本篇 | 插件工具开发 |
| 卷二 · 下一篇 | 插件配置与持久化（待发布） |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**描述写得太泛**。工具名和 description 会进入系统提示词，写清用途、边界和"什么时候别用"。

**把权限策略写死在 `execute` 里**。用 `tools/pre-execute` 等扩展点，让部署方决定放行还是审批。

**`execute` 返回内容块**。应返回 `output.schema` 声明的规范值，渲染交给 `output.render`。

**吞掉 `AbortError`**。取消信号要原样传播，否则任务无法正确中止。

**展示方法里做 I/O 或读时钟**。它们会在回放时重跑，必须纯函数。

**忽略 schema 表达不了的业务约束**。非空、正数、跨字段规则要在 `execute` 里用 `ToolArgsError` 拒绝。

## 小结

DSH 的工具开发围绕 `defineTool` 展开：`parameters` 定义输入并自动校验，`execute` 返回 `output.schema` 声明的规范值，`output.render` 转成模型可见内容；`inject = ['tools']` 保证注册时机，注册本身是可逆副作用。

再往上，权限与观测交给 `tools/*` 扩展点，UI 卡片交给 `presentCall` / `presentResult`，后台任务交给 `ctx.jobs`。把工具写成"干净的能力接口 + 可配置的策略边界"，才是生产级插件的做法。

本篇对应官方文档的入门章节；想做更复杂的工具，读 `cookbook/adding-a-tool.zh.md` 和 `packages/shell/tool-bash` 这个三包示例。

想深入的话，从这几个地方入手：

- 安装版 `docs/user/develop/basic/tool.zh.md`——本篇对应的官方原文
- 安装版 `docs/cookbook/adding-a-tool.zh.md`——嵌套 schema、策略钩子、PTC、UI 卡片
- [Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }})——从模型视角看工具设计原则
