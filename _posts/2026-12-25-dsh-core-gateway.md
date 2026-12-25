---
title: API Gateway 与 Typert
date: 2026-12-25 20:39:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, 架构]
---

这是「DeepSeek Harness 核心教程系列」卷三第 2 篇。按安装版 `docs/api-gateway.zh.md`，看 Host 上的业务服务如何安全地暴露给 Client 调用——这也是[ Host 服务 + Client UI 组合]({{ '/posts/host-ui-tools/' | relative_url }})背后的机制。

## 编程模型：显式选择暴露面

业务服务通过 `@Remote` 或 `@RemoteScope` 选择对 Client 开放的方法：

| 装饰器 | 含义 |
| --- | --- |
| `@Remote` | 调用根 Host Context 中注册的 Cordis 服务 |
| `@RemoteScope(key)` | 先把 identity 解析为作用域 Context，再从中取服务 |

**未标记的方法不会进入生成的 Client 类型或运行时贡献，也不能通过 `ctx.remote` 调用**。这是默认最小暴露面：Host 内部方法可以很多，跨 wire 的只有显式声明的那些。

## 复杂对象不跨 wire

安装版强调：复杂 Host 对象不能直接跨 wire 传输。业务包必须通过 `TypertLookupMap` 声明它与 wire identity 的关联，并在运行时向 `ctx.typert.lookups` 注册默认解析提供方。

例如 `Agent` 参数在 Host 签名中名为 `agent`，生成的 wire 字段为 `agentId`；Gateway 在调用业务方法前将 id 解析为 Host 对象。Host 组合可用 `ctx.typert.lookups.configure()` 覆盖某个 lookup key 的解析策略，而不改变业务包拥有的参数名、wire 字段或规范类型 symbol。

## 资源与访问控制

`@Remote` 接受 `{ name?, mode?, resources? }`：`resources` 按资源种类给出读取函数，返回一次调用所访问资源的身份，供访问控制使用；每个读取函数以方法的 wire 参数作为输入，类型从被装饰方法推断。

多数方法不声明读取函数，因为 Gateway 还会从声明了 `resource` 的 lookup 参数、作用域 Context 以及 `ctx.typert.resources` 的默认字段或 resolver 读取身份。Typert 子系统负责这一顺序。

**和[审批 seam]({{ '/posts/dsh-core-approval/' | relative_url }})的分工**：Gateway 管"哪些方法可被调用、身份如何解析、资源如何归属"，审批管"这个具体操作能否继续"。

## 与普通会话事件的区别

文档明确：`api-gateway.zh.md` 描述一元与流式 Remote 方法，构建生成 Host/Client 约定，复用 Connection 的 RPC 与 `/api` 路由；**会话事件、增量数据与其他流协议不属于 Remote 方法描述符范围**——它们可以复用同一 Connection，但不走 Remote 描述符。

查看事件与轨迹请回到[轮次生命周期]({{ '/posts/dsh-core-lifecycle/' | relative_url }})与[会话、上下文与压缩]({{ '/posts/dsh-core-session/' | relative_url }})。

## 与工作台、插件的对应

- 工作台面板调用 Host 能力 → 经 Gateway 的显式 `@Remote` 方法（见[ Host 服务 + Client UI]({{ '/posts/host-ui-tools/' | relative_url }})）
- Agent 工具与 UI 共享同一 Host 服务 → 但暴露路径不同，权限边界一致（见[工具安全边界]({{ '/posts/tool-safety/' | relative_url }})）
- 新增跨客户端能力 → 定义 Remote 方法与 lookup，不直接传 Host 对象

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [能力 Seams 与核心服务]({{ '/posts/dsh-core-seams/' | relative_url }}) |
| 卷三 · 本篇 | API Gateway 与 Typert |
| 卷三 · 下一篇 | [版本升级与一次完整轨迹复盘]({{ '/posts/dsh-core-upgrade/' | relative_url }}) |
| 相关 | [Host 服务 + Client UI 组合]({{ '/posts/host-ui-tools/' | relative_url }}) · [Typert 子系统]({{ '/posts/dsh-core-seams/' | relative_url }}) |
| 总览 | [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }}) |
| 导航页 | [DSH 核心系列]({{ '/dsh-core/' | relative_url }}) |

## 踩坑与最佳实践

**把 Host 对象直接序列化传给 Client**。声明 lookup，用 wire identity（如 `agentId`）。

**所有 Host 方法都加 `@Remote`**。默认最小暴露，只标记必要的。

**混淆 Remote 方法与会话事件**。事件不属于 Remote 描述符，另查会话子系统。

**在 Client 侧做权限判断**。资源身份在 Gateway 侧读取并供访问控制使用。

**为跨 wire 调用直接改业务签名**。用 `TypertLookupMap` 与 lookup 配置，不改业务包拥有权。

## 小结

- `@Remote` / `@RemoteScope` 显式声明跨 wire 暴露面，未标记方法不可调用
- 复杂 Host 对象通过 `TypertLookupMap` 映射为 wire identity，调用前解析回 Host 对象
- `resources` 读取函数提供资源身份，供访问控制使用
- Gateway 管一元/流式 Remote 方法，会话事件与增量流复用 Connection 但不走 Remote 描述符

最后一篇把版本升级与一次完整轨迹串起来复盘。

想深入的话，从这几个地方入手：

- [Host 服务 + Client UI 组合]({{ '/posts/host-ui-tools/' | relative_url }})
- [能力 Seams 与核心服务]({{ '/posts/dsh-core-seams/' | relative_url }})
