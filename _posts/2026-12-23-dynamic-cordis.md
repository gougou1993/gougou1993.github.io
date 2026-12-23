---
title: 通过提示词配置持久化插件：动态安装与 MCP 接入
date: 2026-12-23 19:38:00 +0800
categories: [DSH插件开发]
tags: [DSH, Cordis, MCP, Plugin Manager]
---

前面几篇都是"人写代码、手改 `cordis.yml`"。DSH 还有一条很不一样的路径：**直接用自然语言让 Agent 配置持久化插件**，比如把一个新的 MCP 服务器接进当前 profile，并立刻启用它的工具。

这是卷三第 7 篇。对应官方文档 `docs/user/develop/practice/dynamic-cordis.zh.md`，前提是运行中的 profile 提供 **Plugin Manager** 和只读的 **运行时检查**。

## 前提与能力边界

| 模式 | Plugin Manager | `cordis_inspect`（只读检查） |
| --- | --- | --- |
| 标准模式 | 有 | 有 |
| 创造模式 | 有 | 有 |
| PTC 模式 | 有 | 无 |
| 其他 profile | 视组合而定 | 视组合而定 |

插件配置属于**当前 profile**，会影响该 profile 的会话，并**在进程重启后保留**——它不是一次性的临时改动，而是真正写进 profile 的持久化配置。

## 实战：用一句话接入 MCP 服务器

假设有一个可访问、提供 `ping` 工具的 Streamable HTTP MCP 服务器，端点记为 `<endpoint>`。

启动 Web profile 并切到**创造模式**，给 Agent 一句提示词：

```text
将 <endpoint> 处的 MCP 服务器配置到当前 profile，命名为 demo。
立即启用它的工具，然后调用它的 ping 工具并告诉我结果。
```

Agent 会完成这一串动作：

```text
1. 写一份纯配置 bundle，在 patch 中插入 @deepseek-ai/dsh-mcp-client
2. 通过 plugin_manager 的 install_bundle 安装该 bundle
3. 启用 HMR 时，新工具直接出现在当前运行中的会话里
4. 调用 mcp__demo__ping，把结果返回
```

这里没有手写一行 `cordis.yml`——Agent 通过 `plugin_manager` 生成并安装了配置层，这与[卷二第 4 篇]({{ '/posts/dsh-bundle-package/' | relative_url }})讲的 bundle 机制是同一套东西，只是发起者从人变成了 Agent。

## 怎么确认真的生效

检查两类信号：

1. **管理结果**：`application: applied` 表示层已应用并激活
2. **工具调用**：`mcp__demo__ping` 成功返回

如果返回的是 `restart-required`，说明条目已保存但尚未激活，需要重启 profile 才会生效；如果条目失败，先看报错再修配置。

前面几篇提过的 `cordis_inspect` 和 `dsh --profile <name> --dump-config` 在这里同样好用——前者看运行时注册了什么，后者看合成后的配置树里有没有新插入的那一层。

## 修改与清理

改配置前**先读取组合包 patch**，别在未知现状上叠加新行。

停用或移除时，用 Plugin Manager 停用对应条目或移除整个 bundle；`dsh plugin --profile <name> remove <包名>` 也能同时清理依赖与配置层（见[打包与安装]({{ '/posts/dsh-bundle-package/' | relative_url }})）。

## 和 MCP、安全边界的关系

MCP 协议本身在[ MCP 入门与实战]({{ '/posts/mcp-tutorial/' | relative_url }})里讲过：Host / Client / Server 三层，工具通过标准协议暴露给 Agent。这一篇补的是"**怎么在 DSH 运行时里把 MCP Server 配进去并持久化**"。

安全上有几点要留意：

- 通过 `plugin_manager` 安装会修改 profile 配置，属于持久化写入；这类操作在 DSH 里通常需要审批，别让不明来源的提示词触发
- MCP Server 的工具会拿到 Agent 的调用权限，只接入可信端点
- Git 来源的 bundle 如需构建脚本，会涉及 `allowBuilds` 授权（见[打包与安装]({{ '/posts/dsh-bundle-package/' | relative_url }})），要锁 commit 并确认源码可信
- 用 `cordis_inspect` 定期核对当前 profile 实际挂载了哪些条目

> 让 Agent 自己配插件很方便，但"能改配置"和"能改代码"是同一等级的能力。授权前看清它要装什么、来自哪里。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 | [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }}) |
| 卷三 · 前一篇 | [Cordis 框架入门：服务、事件与生命周期]({{ '/posts/cordis-fundamentals/' | relative_url }}) |
| 卷三 · 本篇 | 通过提示词配置持久化插件：动态安装与 MCP 接入 |
| 卷三 · 后续 | 自定义 LLM 适配器、Host 工具 + Client UI 组合 |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**只看提示词说"成功"就以为生效**。核对 `application: applied` 和实际的工具调用结果。

**返回 `restart-required` 却反复重试安装**。已保存但未激活，重启 profile 即可。

**改配置前不读现有 patch**。先读再改，避免覆盖或重复插入。

**在 PTC 模式找 `cordis_inspect`**。该模式没有只读检查工具，用 `--dump-config` 替代。

**对不明来源开放 plugin_manager**。持久化配置写入 + 可执行插件，风险等同改代码，审批要谨慎。

## 小结

DSH 的插件配置不只有"手改 YAML"一条路：在提供 Plugin Manager 的 profile 里，Agent 可以通过自然语言生成配置 bundle、安装进当前 profile、立即启用工具，并把配置持久化到重启之后。

这条路径的基础仍是卷二讲过的 bundle 与层机制，加上卷三刚讲的 Cordis 运行时。理解它，就理解了 DSH 作为"可自我配置的 Harness"和传统静态工具的区别——也更清楚该把审批边界放在哪里。

想深入的话，从这几个地方入手：

- 安装版 `docs/user/develop/practice/dynamic-cordis.zh.md`——本篇对应的官方原文
- 安装版 `docs/user/develop/basic/publish.zh.md`——bundle 与 profile 的分层机制
- [MCP 入门与实战]({{ '/posts/mcp-tutorial/' | relative_url }})——MCP 协议本身
