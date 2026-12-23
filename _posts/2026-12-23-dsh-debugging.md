---
title: DSH 插件调试与可观测性
date: 2026-12-23 19:48:00 +0800
categories: [DSH插件开发]
tags: [DSH, Debugging, Observability, Cordis]
---

插件装上没生效、工具没出现在列表、行为忽好忽坏——这类问题靠猜很慢。DSH 提供了一组只读的检查与回放工具，能把"运行时到底装了什么、Agent 到底做了什么"摊开来看。

这是卷四第 2 篇，基于安装版 `docs/tool-catalog.zh.md` 与 `docs/architecture.zh.md`，工具清单以你本机版本的目录为准。

## 第一层：看配置树

```bash
dsh --profile <name> --dump-config
```

输出的每一层按加载顺序排列，能看到 bundle 层、profile patch、home 级 patch 和 `--patch` overlay 的合成结果。改了 `cordis.yml` 不确定是否生效，先跑这个。

它对应的是[打包与安装]({{ '/posts/dsh-bundle-package/' | relative_url }})里的层顺序规则：后应用的层按行胜出，且整行替换 `config`。

## 第二层：看运行时

`cordis_inspect` 是只读的运行时检查工具（标准模式、创造模式和 SDK profile 提供）。省略 `query` 得到 provider 目录，传入具体查询拿到契约：

| Platform | Provider | 看什么 |
| --- | --- | --- |
| `host` | `Runtime` | `getVersion` 运行版本 |
| `host` | `Service` | 已挂载的服务与方法签名 |
| `host` | `Event` | 事件目录与监听器签名 |
| `host` | `Config` | 已挂载插件的 Config schema 与 `packageDir` |
| `host` | `Tool` | 当前 Agent 可调用的工具 schema |
| `client` | `Slots` | 实时 Slot / Factory 拓扑（做 UI 插件时找槽位） |
| `client` | `Theme` | 当前主题 token |
| `client` | `Service` / `Event` / `Builtin` | 客户端侧能力 |

例如查当前 Agent 能用的工具：

```json
{ "platform": "host", "provider": "Tool", "method": "listTools" }
```

查某个插件的配置 schema：

```json
{ "platform": "host", "provider": "Config", "method": "listConfigs", "input": { "name": "包名" } }
```

`cordis_inspect` 是只读的，不能调用业务 Service 方法，也不能改配置——持久化变更要写成组合包，再通过 `plugin_manager` 安装（见[通过提示词配置持久化插件]({{ '/posts/dynamic-cordis/' | relative_url }})）。

## 第三层：看会话轨迹

当问题出在"Agent 行为不对"而不是"插件没加载"，要看会话日志。安装版工具目录提供一组只读查询工具（部分需按 profile 启用）：

| 工具 | 作用 |
| --- | --- |
| `session_event_read` | 读取会话事件 |
| `session_event_search` | 搜索事件 |
| `session_event_trace` | 追踪调用链 |
| `session_search` / `session_trace` | 检索与追踪会话 |

关键区分（见[ Cordis 框架入门]({{ '/posts/cordis-fundamentals/' | relative_url }})）：

- `turn/*`、`step/*`、`tool/call`、`tool/result`、`compaction/*` 是**持久化会话事件类型**，存在 `session/event` 里
- `agent/pre-step`、`agent/request`、`tools/*` 是实时 Cordis 事件，用于观察或拦截进行中的工作

所以要回放"当时发生了什么"，消费 `session/event`；要拦截"下一步怎么走"，监听 `agent/*`。

审批审计也能查：`approval/asked` 与 `approval/decided` 通过同一个 `ApprovalRequestId` 配对，能核对某次危险操作到底是谁、以什么策略批准的。

## 第四层：看后台任务与日志

后台命令和 PTY 任务通过 `job_list`、`job_output`、`job_kill` 统一管理：

```text
job_list            → 看有哪些后台任务在跑
job_output(id)      → 读输出与状态
job_kill(id)        → 停止任务
```

插件自身的 `console.log` 和启动日志则在终端输出里；开发态用 `--patch` 启动时最容易看。

## 一套排查流程

把问题分层，从外到内收窄：

```text
1. 插件没加载？
   → --dump-config 看层在不在 → cordis_inspect Config 看 schema/状态

2. 加载了但工具不可见？
   → cordis_inspect Tool.listTools 看当前 Agent 的工具清单
   → 检查 inject 是否声明、工具是否注册到当前 scope

3. 工具可见但调用失败？
   → session_event_trace 看参数与返回值
   → 检查 schema 校验、业务约束、错误 code

4. 行为对了但慢/贵？
   → 看 usage 与轮数、工具结果是否过大、上下文是否该压缩

5. 涉及审批？
   → 查 approval/asked 与 approval/decided 配对
```

多数"Agent 变笨"的问题，根因在配置、工具描述或上下文，而不在模型本身。轨迹能让你少走很多弯路。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [版本兼容与 engines.dsh]({{ '/posts/engine-dsh-compatibility/' | relative_url }}) |
| 卷四 · 本篇 | 调试与可观测性 |
| 卷四 · 下一篇 | 插件安全与权限边界（待发布） |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**用 `session_event` 当 Cordis 事件监听**。要回放持久事实，消费 `session/event` 并检查 `event.type`。

**把持久化变更交给 `cordis_inspect`**。它是只读的，写配置用组合包 + `plugin_manager`。

**只看最终答案不看轨迹**。工具选错、参数填错、循环重试，都只有轨迹里看得见。

**在 PTC 模式找 `cordis_inspect`**。该模式没有只读检查工具，用 `--dump-config` 和会话查询替代。

**后台任务失联**。用 `job_list` 找到 id，别重复启动同一任务。

## 小结

DSH 的调试手段按层次分得很清楚：

- **配置层**：`--dump-config` 看合成结果
- **运行时层**：`cordis_inspect` 看服务、事件、Config、工具与 Slot
- **轨迹层**：`session_event_*` / `session_trace` 回放持久事实，审批事件对可审计
- **任务层**：`job_*` 管理后台执行

排查时从外到内逐层收窄，先看"装没装进去"，再看"能不能看见"，最后看"为什么这么调"。这条顺序能解决绝大多数插件问题。

想深入的话，从这几个地方入手：

- 安装版 `docs/tool-catalog.zh.md`——所有工具与检查能力
- 安装版 `docs/architecture.zh.md`——事件域、轮次流程与可观测性设计
- 安装版 `docs/subsystems/approval.zh.md`——审批审计事件
