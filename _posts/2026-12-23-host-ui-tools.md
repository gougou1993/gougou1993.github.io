---
title: Host 服务 + Client UI 组合：一个操作，两个调用方
date: 2026-12-23 19:40:00 +0800
categories: [DSH插件开发]
tags: [DSH, Client UI, Cordis, Agent Tools]
---

卷三最后一篇，讲一个很实际的设计问题：很多插件既在侧栏提供面板让人手动操作，又把能力暴露给 AI 工具调用。比如本站介绍过的便签可以手动新建、也能让 AI 记一条；Redis 客户端既能点界面查键，也能让 AI 调 `redis_keys` 查。

**同一个操作，怎么避免写两套逻辑？** DSH 的答案是"一个操作，两个调用方"。

本篇基于 DSH 安装版文档 `references/user-actions.md` 与 `references/ui-plugin.md` 的架构约定，以及 `docs/architecture.zh.md` 的桌面/客户端模型，不推测具体插件的源码实现。

## 核心原则：一个操作，两个调用方

```text
                ┌─ UI 动作（Client 调用 Host 入口）──┐
Host 服务方法 ──┤                                    ├─ 同一份状态
（实现一次）     └─ Agent 工具（调用同一方法）────────┘
```

具体三步：

1. **实现一次**：把对应用户数据或配置的操作实现为 Host 服务方法，返回明确结果或状态，失败要带原因
2. **UI 动作调用它**：通过 Client 可调用的 Host 入口（如由 `ctx.remote.commands.execute()` 执行的 session command）触发，并把返回失败显示给用户
3. **Agent 工具调用它**：工具用匹配的参数与语义调同一个方法，把结果作为工具结果返回

纯视图交互（切换标签、展开详情）不需要工具；只有涉及数据或配置的操作才需要走这套结构。

> 硬规则：**不要在 UI 和工具路径里维护两套操作逻辑**。否则两边状态会漂移，工具成功但界面没变、或界面改了但工具读到旧值，都是常见 bug。

## 授权类操作只留给用户

有一类操作永远不该交给 Agent：**授予或确认权限**——批准一次工具调用、回答 Agent 提出的问题、放宽策略、确认危险动作。

这些必须是 user-only。Agent 工具侧不能执行或代为授权，验证时也要专门确认"Agent 无法越权"。

这也是本站数据库插件那条设计线的根源：面板里可以手动删键、改密码（带确认），暴露给 AI 的则只有只读工具。操作本身可以共享，授权边界必须分开。

## Client 插件侧怎么做

UI 部分通过 `dsh.client` 声明，是一个独立的浏览器模块：

- `package.json` 增加 `dsh.client` 段（`platform`、`immediately`、`inject`），并在 `./client` 导出对应产物
- Client 模块注册一个 lazy factory，id 等于包名，通过 `ctx.slots.inject` 与 `ctx.slots.register` 挂到已有 Slot（如 `conversation.composer.dock`）
- React 来自浏览器模块表，不要重复安装 React、引 CDN 或找 UMD
- 工厂保持无副作用；样式、定时器、监听器等资源在 `apply` 里用 `ctx.effect` / `ctx.on` 注册并返回清理函数
- 容器与控件继承宿主主题；可见文案走 Client locale 服务
- 不要替换应用根节点，也不要往 `document.body` 追加第二个应用
- 不要读别的插件的 DOM、样式或组件源码来猜位置——选一个已经分配好空间的 Slot

选 Slot 时，用 `cordis_inspect` 的 `Slots.listSubTree` 查看实时槽位与契约（卷四的调试篇会细讲这个工具），别凭空猜。

## 验证方法

对"两个调用方共享"的操作：

1. 单独通过 Agent 工具执行一次
2. 与 UI 动作对比状态变化、返回值和失败表现
3. 确认两边一致

对 user-only 的授权操作：

1. 确认 Agent 工具列表里没有对应能力
2. 确认即使通过提示词诱导，Agent 也无法执行或批准

这套验证可以直接沉淀成 Evals 用例（见[Agent 评估入门与实战]({{ '/posts/agent-evals-tutorial/' | relative_url }})），每次改插件跑一遍。

## 与本站插件系列的关系

回看[插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})里的那批插件，几乎都是这个模式的变体：

| 插件 | 面板（用户） | AI 工具 |
| --- | --- | --- |
| 便签 | 新建、颜色、归档、废纸篓 | 增删查、归档、恢复 |
| Redis 客户端 | 多连接、命令执行、删键 | `redis_ping` / `info` / `keys` / `get`（只读） |
| MySQL 客户端 | 写 SQL、管库管用户 | `mysql_query`（仅只读 SQL）等 |
| 文件管理 | 浏览、编辑、删除 | 按工作区边界的受控工具 |

注意共同点：**能力同源，边界不同**。面板承担完整操作与授权，AI 承担低风险、只读或可逆的部分。这正是"一个操作，两个调用方"加上"授权 user-only"的组合效果。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 | [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }}) |
| 卷三 · 前一篇 | [自定义 LLM 适配器]({{ '/posts/llm-adapter/' | relative_url }}) |
| 卷三 · 本篇 | Host 服务 + Client UI 组合 |
| 卷四 · 下一篇 | 版本兼容与 `engines.dsh`（待发布） |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**UI 和工具各写一套逻辑**。状态漂移的根源，务必共享同一个 Host 服务方法。

**把授权动作也暴露成工具**。审批、确认、放宽策略必须 user-only。

**工厂函数里做副作用**。Client lazy factory 应保持无副作用，资源在 `apply` 里注册并清理。

**读别的插件 DOM 来定位**。选已分配空间的 Slot，用 `cordis_inspect` 查实时契约。

**重复打包 React 或替换 app root**。React 来自浏览器模块表，插件只挂自己的槽位。

**不做双路径验证**。工具与 UI 的结果一致性、授权边界，都应纳入回归测试。

## 小结

带侧栏面板的插件，本质是"同一份 Host 能力，两个调用方"：

- **Host 服务方法**实现一次，返回明确结果与失败原因
- **UI 动作**通过 Client 可调用的 Host 入口触发，展示失败
- **Agent 工具**用匹配的参数与语义调用同一方法
- **授权与确认**只留给用户，Agent 不可代劳

Client 侧通过 `dsh.client` 声明 lazy factory，挂到已有 Slot，保持工厂无副作用、资源可清理、继承宿主主题。

至此卷三四篇齐了：Cordis 服务与事件、通过提示词配置持久化插件、自定义 LLM 适配器、Host 服务 + Client UI 组合。卷四转向工程实践与运维。

想深入的话，从这几个地方入手：

- DSH 安装版 `references/user-actions.md`——"一个操作，两个调用方"的权威约定
- DSH 安装版 `references/ui-plugin.md`——Client 插件的 slot、factory 与清理
- 安装版 `docs/architecture.zh.md`——Desktop / Web 客户端与 Host 的分工
- 本站的 [Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }})——从模型视角看工具边界
