---
title: 第一个 DSH 插件
date: 2026-12-23 19:27:00 +0800
categories: [DSH插件开发]
tags: [DSH, DSH Plugin, Cordis]
---

这是「DeepSeek Harness 插件系列」卷二的第一篇，面向想自己写插件的读者。我们从零做一个最小插件，用 `--patch` 覆盖层加载进 Web UI，再顺带搞懂插件的生命周期、依赖声明和三种写法。

内容基于 DSH 安装版官方文档 `docs/user/develop/basic/index.zh.md`，具体操作与 API 以你本机安装版本为准。

## 插件是什么

在 DSH 里，插件就是一个**导出 `apply` 函数的 TypeScript 模块**。框架加载时调用 `apply`，传入共享上下文 `ctx`，你通过 `ctx` 注册能力：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'my-plugin'

export function apply(ctx: Context) {
  // 在这里注册能力
}
```

就这么简单，没有额外的配置文件或基类要求。

`ctx` 是 Cordis 的上下文对象，所有服务都挂在它上面——`ctx.tools`、`ctx.llm`、`ctx.sessions`、`ctx.skills` 等。插件通过它向框架贡献服务、监听事件、注册工具。

## 前置准备

官方开发教程从**源码检出**开始（需要 Node.js 24.22.3+ 与 pnpm，具体见安装版 README 的"从源码运行"章节）。下面的路径用 `<repoRoot>` 表示仓库检出根目录，实际运行时换成绝对路径。

> 如果你只是想安装别人做的插件，不用走这条路——看[插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})即可。本篇是写给插件作者的。

## 创建插件文件

在仓库根目录建一个临时项目：

```bash
mkdir -p scratch-plugin/src
```

创建 `scratch-plugin/src/my-plugin.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello-plugin'

export function apply(ctx: Context) {
  console.log('[hello-plugin] plugin loaded!')
}
```

这个插件只做一件事：加载时打一行日志。别小看它——它已经验证了模块能被 loader 解析、`apply` 被正确调用。

## 用 patch 覆盖层加载

在仓库根目录创建 `scratch-plugin/cordis.yml`，作为插入本地插件的 Web 覆盖层：

```yaml
- insert:
    - id: hello
      name: '/absolute/path/to/deepseek-harness/scratch-plugin/src/my-plugin.ts'
```

把 `name` 换成你本机 `<repoRoot>/scratch-plugin/src/my-plugin.ts` 的**绝对路径**。

> 插件路径必须是绝对路径。patch 文件只贡献配置，不会改变 loader 解析模块路径时使用的 profile 目录。

带覆盖层启动 Web UI：

```bash
pnpm dsh web --patch ./scratch-plugin/cordis.yml
```

启动过程中终端会打印 `[hello-plugin] plugin loaded!`，说明插件已生效。

## 自动清理：注册即副作用

Cordis 的一个核心设计是**注册都是可逆副作用**：通过 `ctx` 注册的事件监听、工具、定时器，在插件卸载时都会被自动清理，不需要手动 `removeListener` 或 `clearInterval`。

如果你有需要手动释放的资源（比如网络连接），用 `ctx.effect()` 告诉框架怎么清理：

```ts
import type { Context } from '@deepseek-ai/cordis'

export function apply(ctx: Context) {
  ctx.effect(() => {
    const timer = setInterval(() => {
      console.log('heartbeat')
    }, 5000)

    // 插件卸载时执行
    return () => clearInterval(timer)
  })
}
```

`ctx.effect()` 返回的函数会在卸载时调用。这让插件可以安全地热重载和卸载，不会留下泄漏的后台任务。

## 声明依赖：inject

如果插件要用其他服务（如 `tools`、`llm`），需要声明 `inject`：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'my-tool-plugin'
export const inject = ['tools']

export function apply(ctx: Context) {
  // 此时 ctx.tools 已经就绪
  ctx.tools.register(/* ... */)
}
```

框架会确保依赖的服务就绪后才加载你的插件，所以 `apply` 里可以放心直接用 `ctx.tools`。依赖声明也是插件加载顺序的依据。

## 插件的三种形态

除了函数形式，还支持对象和类形式。

**对象形式**（把元信息和 apply 收在一个对象里）：

```ts
import type { Context } from '@deepseek-ai/cordis'

export default {
  name: 'my-plugin',
  inject: ['tools'],
  apply(ctx: Context) {
    // ...
  },
}
```

**类形式**（需要向其他插件提供服务时用）：

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

export default class MyService extends Service {
  static inject = ['tools']

  constructor(ctx: Context) {
    super(ctx, 'myService')
    // 在构造函数中做同步初始化
  }
}
```

大多数情况函数形式就够了；要提供自己的 `ctx` 服务时再用类形式（见后续卷三的服务与事件篇）。

## 从本地加载到可安装插件

上面用 `--patch` 加载的是开发态，适合边写边调。要发给别人用，需要打包成**组合包（bundle）**——一个带 `dsh.bundle` manifest 的 npm 包，配 `cordis.patch.yml` 和入口文件，再用 `dsh plugin add` 安装到 profile。

这正是卷二第 4 篇的主题。可以先记住这条路径：

```text
--patch 加载本地源码  →  打包为 bundle  →  安装到 profile  →  发布到插件索引
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 | [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }}) |
| 卷二 · 本篇 | 第一个 DSH 插件 |
| 卷二 · 下一篇 | 插件工具开发（`ctx.tools`、工具 schema 与权限） |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**路径要写绝对路径**。`cordis.yml` 里本地插件的 `name` 必须是绝对路径，相对路径不会被正确解析。

**别忘声明 `inject`**。直接用 `ctx.tools` 却没声明依赖，加载会失败或拿不到服务。

**异步清理放进 `ctx.effect()`**。定时器、连接、文件句柄都交给框架管理，卸载时才不会泄漏。

**先用 `--patch` 调试，再打包**。开发态改完重载快，别一上手就折腾 npm 打包。

**版本以本机为准**。Cordis 与 DSH 仍在演进，写代码前核对你安装版本的 `docs/user/develop/`。

## 小结

DSH 插件的最小形态是 `apply(ctx)` 函数：框架在加载时调用它，通过 `ctx` 提供所有服务；`inject` 声明依赖，`ctx.effect()` 处理手动清理；函数、对象、类三种写法按需要选。

这个只打一行日志的插件，就是后面所有插件的起点——下一步给它注册一个真正的工具。

想深入的话，从这几个地方入手：

- 安装版 `docs/user/develop/basic/index.zh.md`——本篇对应的官方原文
- 安装版 `docs/cordis-primer.zh.md`——Cordis 框架入门
- 安装版 `docs/user/develop/cordis-tutorial/index.zh.md`——在临时目录动手构建，不需要 API 密钥
