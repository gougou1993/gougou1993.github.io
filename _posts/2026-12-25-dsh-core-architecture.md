---
title: DSH 核心架构：Cordis、Profile 与组合树
date: 2026-12-25 20:39:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, 架构]
---

这是「DeepSeek Harness 核心教程系列」卷一第 2 篇。按安装版 `docs/architecture.zh.md`，讲清 DSH 最根本的结构原则：**一切皆插件，运行中的实例是一棵按序叠加的插件树**。

## Cordis：一切皆插件

Cordis 是 DSH 底层的框架：插件向共享上下文贡献**服务、类型化事件与可逆的副作用**。

```text
插件 A → 贡献 ctx.xxx 服务 / 监听事件 / 注册工具
插件 B → 贡献 ctx.yyy 服务 / 替换 A 的某个接缝
      ↓
共享 Context（服务 + 事件 + 配置）
```

关键含义：

| 原则 | 说明 |
| --- | --- |
| 无特权内核 | 模型适配器、工具注册表、会话日志、Agent loop 本身都是插件 |
| 可替换 | 每个能力都是接缝，可从配置替换（见[能力 Seams]({{ '/posts/dsh-core-seams/' | relative_url }})） |
| 副作用可逆 | 注册随插件卸载撤销，支持热更新与组合重放 |

[ Cordis 框架入门]({{ '/posts/cordis-fundamentals/' | relative_url }})讲了服务、事件与生命周期，这里把它们放到 DSH 整机架构里看。

## Profile 与组合包

运行中的 `dsh` 是一棵插件树，由启动时按序叠加的各层组合而成：

```text
Harness home 中的具名 profile
   ├─ 列出叠放的组合包（bundle）
   ├─ 存放自己安装的树外插件
   └─ 用户自己的 cordis.patch.yml
```

| 概念 | 作用 |
| --- | --- |
| **Profile** | 具名组装：组合包列表 + 树外插件 + 个人 patch |
| **组合包（Bundle）** | Cordis 配置项及其挂载代码的分发格式，插入内容始终可被上层 patch |
| **`dsh.profile` / `dsh.bundle`** | 在 `package.json` 中声明 profile 的组合包列表，或组合包指向的 patch 文件 |

多数随附 profile 在 `dsh-base`（提供模型适配器、工具、持久化、沙箱与审批策略、设置、凭据、遥测与插件管理器）之上叠放应用模式组合包；独立 profile 可以不应用 `dsh-base`，自行拥有完整显式配置树。

安装版文档提到 `dsh-official-bundles` 维护随附 profile 与组合包元组的权威列表；各层按固定顺序应用在空条目列表之上，最终 YAML 组合决定 `dsh-hmr` 是否监视配置——**未启用时更改需重启生效**。确切分层优先级与各 profile 默认 HMR 策略以 CLI profile 启动参考为准。

## 为什么要这样设计

| 收益 | 解释 |
| --- | --- |
| 可替换 | 想换模型适配器、审批 UI 或工具执行实现，不必改内核 |
| 可组合 | 桌面端、Web 端、headless 是不同 profile 叠放同一批组合包 |
| 可重放 | 组合树由声明式 patch 决定，便于复制、分发与排障（见[环境分发]({{ '/posts/ade-distribution/' | relative_url }})） |
| 可热更 | 启用 HMR 时，配置与插件变化可局部生效 |

这也是[ DSH 工作台]({{ '/dsh-workbench/' | relative_url }})里 Profile、Bundle 与插件安装能统一运作的原因（见[插件打包与安装]({{ '/posts/dsh-bundle-package/' | relative_url }})）。

## 一次启动的概念流程

```text
加载 profile 与组合包列表
  → 按固定顺序叠加各层 patch
  → 形成最终配置树（声明服务、事件、挂载代码）
  → 挂载插件，建立共享 Context
  → 决定 HMR 是否监视后续配置变化
```

**排障时先看最终配置树**，而不是猜某个插件"应该"生效了——同名覆盖、分层顺序与 HMR 状态是"改了却没生效"的常见根因。

## 与插件开发的衔接

- 写插件时通过 `cordis.patch.yml` 挂载（见[第一个 DSH 插件]({{ '/posts/first-dsh-plugin/' | relative_url }})）
- 动态安装与 MCP 接入本质是修改 profile 的组合（见[动态 Cordis]({{ '/posts/dynamic-cordis/' | relative_url }})）
- 版本兼容通过 `engines.dsh` 约束宿主范围（见[版本兼容]({{ '/posts/engine-dsh-compatibility/' | relative_url }})）

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [DeepSeek Harness 入门与实战]({{ '/posts/deepseek-harness-tutorial/' | relative_url }}) |
| 卷一 · 本篇 | DSH 核心架构：Cordis、Profile 与组合树 |
| 卷一 · 下一篇 | [Agent 轮次与步骤生命周期]({{ '/posts/dsh-core-lifecycle/' | relative_url }}) |
| 相关 | [Cordis 框架入门]({{ '/posts/cordis-fundamentals/' | relative_url }}) · [能力 Seams]({{ '/posts/dsh-core-seams/' | relative_url }}) |
| 总览 | [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }}) |
| 导航页 | [DSH 核心系列]({{ '/dsh-core/' | relative_url }}) |

## 踩坑与最佳实践

**把内核当成不可改的黑盒**。核心组件也是插件，可通过接缝替换。

**改了配置没生效就反复重装**。先查分层优先级与 HMR 是否开启。

**手工打补丁改特权内核**。正确方式是在 profile 上层叠加 patch。

**Profile 与 Bundle 混为一谈**。Profile 是组装，Bundle 是可 patch 的分发单元。

## 小结

- Cordis 让 DSH 的一切能力以插件形式贡献服务、类型化事件与可逆副作用
- 运行实例是按固定顺序叠加组合包与个人 patch 形成的插件树
- Profile 管组装，Bundle 管分发，最终配置树决定实际行为与 HMR
- 无特权内核、可替换接缝，是理解后续所有机制的起点

下一篇看 Agent 循环一轮到底怎么跑。

想深入的话，从这几个地方入手：

- [Cordis 框架入门]({{ '/posts/cordis-fundamentals/' | relative_url }})
- [Agent 轮次与步骤生命周期]({{ '/posts/dsh-core-lifecycle/' | relative_url }})
