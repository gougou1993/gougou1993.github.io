---
title: Cordis 框架入门：服务、事件与生命周期
date: 2026-12-23 19:37:00 +0800
categories: [DSH插件开发]
tags: [DSH, Cordis, Service, Events]
---

前面几篇写插件时，反复出现 `apply(ctx)`、`inject`、`ctx.tools.register`、`ctx.effect()`。这些都不是 DSH 独有的约定，而是底层框架 **Cordis** 的能力。

理解 Cordis，就能明白为什么插件可以热替换、为什么卸载不会留垃圾、为什么服务能按依赖顺序自动就绪。这是卷三的第一篇，基于安装版 `docs/user/develop/framework/` 下的三篇文档。

## 插件的生命周期：Fiber 状态机

每个被加载的插件都拥有一个 **Fiber** 作用域，状态流转：

```text
PENDING → LOADING → ACTIVE
                 ↘ FAILED
ACTIVE → UNLOADING → DISPOSED
```

| 状态 | 含义 |
| --- | --- |
| `PENDING` | 已声明，但所需依赖未就绪 |
| `LOADING` | 依赖就绪，正在执行 `apply` |
| `ACTIVE` | 插件运行中 |
| `FAILED` | `apply` 抛出异常 |
| `UNLOADING` | 正在卸载并释放资源 |
| `DISPOSED` | 已完全卸载 |

**依赖驱动加载**是核心：声明 `inject = ['tools', 'llm']` 的插件会等两个服务都就绪才执行 `apply`。如果某个依赖服务消失（例如提供方被替换），插件会被自动卸载（`ACTIVE → DISPOSED`），等服务恢复再重新加载。

## 自动清理：注册即副作用

通过 `ctx` 做的任何注册，在插件卸载时都会自动撤销：

```ts
export function apply(ctx: Context) {
  ctx.on('tools/result', handler)          // 事件监听
  ctx.tools.register(/* ... */)            // 工具注册
  ctx.effect(() => {
    const conn = createConnection()
    return () => conn.close()              // 自定义资源
  })
}
```

一个细节：**处置器按注册顺序的逆序开始调用，但多个异步处置器会并发执行，不保证逐个完成**。如果有顺序依赖的清理步骤，必须放进同一个 `ctx.effect()` 返回的处置器里串行等待。

### 嵌套上下文与 dispose

`ctx.plugin()` 会创建子 Fiber，继承父上下文但有独立生命周期，父插件卸载时子插件一起卸载：

```ts
export function apply(ctx: Context) {
  ctx.plugin(childPlugin)
}
```

需要提前终止某个实例时，拿到 Fiber 并 `await fiber.dispose()`。它保证：

1. 该插件拥有的所有注册被移除
2. 子插件递归卸载
3. Promise 在所有异步清理完成后兑现

### HMR

加载 `@deepseek-ai/dsh-hmr` 后，改插件源文件会触发：卸载旧插件（清理所有注册）→ 重新加载新代码 → 执行新的 `apply`。因为注册会自动清理，热替换不会残留旧实例。

## 服务与依赖

服务是插件向其他插件公开的命名能力，挂在 `ctx` 上：`ctx.tools`、`ctx.llm`、`ctx.agents` 都是服务。

**使用服务**：声明 `inject`，框架保证 `apply` 执行时服务已就绪。

**提供服务**：继承 `Service` 基类：

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

export default class MetricsService extends Service {
  static inject = ['llm'] // 服务本身也可以依赖其他服务

  constructor(ctx: Context) {
    super(ctx, 'metrics') // 服务名
  }

  record(event: string, value: number) {
    // ...
  }
}
```

加载后，其他插件声明 `inject = ['metrics']` 就能用 `ctx.metrics.record(...)`。配合 TypeScript 声明合并，还能让 `ctx.metrics` 获得正确类型。

> 这套"服务定义 / 服务提供方 / 消费方"的分层，是 DSH 能力组织的基础。卷三后续会讲怎么把可替换能力拆成三类包。

## 事件系统

事件是插件间松耦合通信的核心。Cordis 提供四种模式：

| 模式 | 行为 | 适合 |
| --- | --- | --- |
| `emit` | 广播，所有监听器同步执行，忽略返回值 | 通知 |
| `bail` | 顺序执行，第一个非 `null`/`false`/`undefined` 返回值短路 | 门禁、检查 |
| `serial` | 顺序等待异步，第一个非假值终止后续 | 有序阶段 |
| `waterfall` | 流水线，每个监听器可包装下游返回值，**必须调用 `next()`** | 拦截、转换 |

waterfall 是最容易踩坑的：不调用 `next()` 会故意短路整条流水线，用于实现网关或拦截逻辑。

```ts
ctx.on('my-plugin/transform', async (_input, next) => {
  const downstream = await next()
  return downstream.trim()
})
```

通过 `ctx.on()` 注册的监听器也是 effect，卸载时自动移除。用 TypeScript 声明合并可以给自定义事件加类型安全。

### Cordis 事件与会话记录

DSH 的 Cordis 事件遵循 `namespace/action` 命名，如 `agent/pre-step`、`tools/result`、`session/event`。

注意区分：**`turn/*`、`step/*`、`tool/call`、`tool/result`、`compaction/*` 是持久化的会话事件类型，不是同名的 Cordis 事件**。要观察它们，应监听 `session/event` 再检查 `event.type`。

一个日志插件的例子：

```ts
export const name = 'tool-logger'

export function apply(ctx: Context) {
  ctx.on('tools/result', (exec, result) => {
    console.log(`[tool] ${exec.name}(${JSON.stringify(exec.arguments)})`)
  })
}
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 | 五篇已齐（总览见 [插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})） |
| 卷三 · 本篇 | Cordis 框架入门：服务、事件与生命周期 |
| 卷三 · 下一篇 | 通过提示词配置持久化插件（待发布） |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**`waterfall` 监听器忘了 `next()`**。会静默短路整条流水线，除非你本来就要拦截。

**把持久会话事件当成 Cordis 事件监听**。观察 `tool/result` 等内容应监听 `session/event` 并检查 `event.type`。

**在多个 `ctx.effect()` 里写有顺序依赖的清理**。异步处置器并发执行，顺序敏感的步骤放同一个 effect 里串行等待。

**服务名硬编码字符串到处传**。用 `inject` 声明依赖，配合声明合并获得类型安全。

**卸载后还持有外部资源**。定时器、连接等交给 `ctx.effect()` 返回清理函数。

## 小结

Cordis 用一个简洁的契约撑起了整个 DSH：

- **Fiber 状态机**管理加载与卸载，`inject` 让依赖驱动的加载自动有序
- **注册即副作用**，插件卸载时所有注册自动撤销，支撑 HMR 和安全替换
- **服务**挂在 `ctx` 上供其他插件注入，**事件**提供 emit / bail / serial / waterfall 四种扩展点

理解这三点，再回头看[第一个 DSH 插件]({{ '/posts/first-dsh-plugin/' | relative_url }})和[插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }})里的 `inject`、`ctx.effect()`、`tools/pre-execute`，就有了一套统一的解释。

想深入的话，从这几个地方入手：

- 安装版 `docs/user/develop/framework/index.zh.md`——Fiber 状态机与生命周期
- 安装版 `docs/user/develop/framework/service.zh.md`——服务与依赖
- 安装版 `docs/user/develop/framework/events.zh.md`——事件模式与类型安全
- 安装版 `docs/cordis-primer.zh.md`——Cordis 框架入门
