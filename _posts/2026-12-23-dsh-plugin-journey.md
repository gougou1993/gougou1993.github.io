---
title: 从想法到上线：以 dsh-sticky-notes 为例
date: 2026-12-23 19:50:00 +0800
categories: [DSH插件开发]
tags: [DSH, DSH Plugin, 实战复盘]
---

卷四最后一篇，也是整个「DeepSeek Harness 插件系列」的收官：拿一个真实插件走一遍全流程，把前面十几篇串起来。

选 [便签（dsh-sticky-notes）]({{ '/posts/dsh-sticky-notes/' | relative_url }})。它的功能从公开介绍里能完整看到：侧栏彩色便签、自动保存、置顶与搜索、归档与废纸篓、批量操作、导入导出、让 AI 帮忙记查整理，以及一组斜杠命令。

> 本文基于该插件的公开使用说明与 DSH 官方架构约定做流程复盘，不推测其内部源码结构。

## 1. 需求：从真实痛点出发

痛点很具体：在 DSH 里对话时，经常想随手记一句话、记个清单，又不想为此开新会话或切到外部工具。

需求拆开：

- 人能直接在侧栏新建、编辑、分色、置顶、搜索
- 删掉不能立刻消失，要能找回
- AI 在对话里也能记、列、归档、删除

这个需求决定了插件形态：**侧栏 UI + 一组面向 AI 的工具**，正好对应卷三第 9 篇的"一个操作，两个调用方"。

## 2. 设计：能力同源，边界不同

把便签的操作列出来，分配调用方：

| 操作 | 面板（用户） | AI 工具 |
| --- | --- | --- |
| 新增 | 新建卡片 | `sticky_note_add` |
| 查看 | 主列表 / 归档 / 废纸篓 | `sticky_note_list` |
| 归档 / 取消归档 | 按钮 | `sticky_note_archive` / `unarchive` |
| 删除 / 放回 | 按钮 | `sticky_note_delete` / `restore` |
| 颜色、置顶、搜索、缩放、导入导出 | 面板交互 | 不暴露 |

几个设计判断，和卷二、卷三的原则一一对应：

- **可逆优先**：删除是移到废纸篓而非永久删除，归档也能取消——符合[ Agent Tools 设计原则]({{ '/posts/agent-tools-tutorial/' | relative_url }})
- **人机都好用的标识**：找便签可以传标题关键词，不用记 id；AI 工具和斜杠命令都支持，降低参数出错率
- **纯视图交互不暴露工具**：换颜色、调缩放、切换视图属于 UI 操作，不需要给模型增加工具目录噪音
- **共享 Host 服务方法**：面板与 AI 工具调同一份操作逻辑，避免状态漂移（见[ Host 服务 + Client UI 组合]({{ '/posts/host-ui-tools/' | relative_url }})）

## 3. 工具定义：描述即提示词

以 `sticky_note_add` 为例，按[插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }})的约定，工具定义要写清三件事：**做什么、参数是什么、有什么限制**。

```text
sticky_note_add(heading?, text, color?)
在新便签里记录内容。heading 可选；text 为正文；
color 不填时用默认色。内容自动保存在本机。
```

- 参数少而准，类型明确
- 描述里说明"自动保存"，模型就知道不需要再提醒用户保存
- 只读与可逆操作可以自动放行，永久删除根本不提供

`sticky_note_list(view, limit)` 则用 `view` 枚举（`active` / `archive` / `trash`）约束范围，避免模型误把废纸篓当主列表。

## 4. 配置与持久化

按[插件配置与持久化]({{ '/posts/dsh-plugin-config/' | relative_url }})的原则，凡是不同部署可能不同的参数都应做成配置：默认颜色、卡片缩放、可见性等，而不是写死在代码里。配置属于 profile，重启保留，改动触发 HMR 热替换。

便签数据本身保存在本地，刷新或重启 DSH 不丢——这是插件的业务状态，与插件配置是两回事。

## 5. 打包、发布与发现

从开发态到用户安装，走的是卷二第 4、5 篇的路径：

```text
--patch 调试  →  打包 bundle（dsh.bundle + cordis.patch.yml）
              →  engines.dsh 声明兼容范围
              →  pnpm publish 到 npm
              →  写进自定义插件索引 index.json
              →  部署到静态主机
```

用户侧看到的就是[插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})里的两种方式：dsh-market 搜索安装，或 `dsh plugin --profile desktop add @oakzhong/dsh-sticky-notes`。

## 6. 安全与边界

对照[插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})：

- **最小权限**：AI 工具集只覆盖可逆操作，没有永久删除
- **数据本地**：便签内容保存在本机，不往外发
- **批量操作确认**：面板里的批量删除带确认
- **来源可信**：npm 预构建分发，用户不需要授权 `allowBuilds` 构建脚本

## 7. 调试、评估与迭代

上线后靠卷四第 2 篇的手段验证：

- `cordis_inspect` 看工具是否注册到当前 Agent
- `session_event_trace` 看"帮我记一条便签"到底调了哪个工具、参数对不对
- 用[ Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }})的方法建基准用例：新增 → 列出 → 归档 → 取消归档 → 删除 → 放回，逐步断言状态变化

发现"刚装完 AI 看不到这些能力"时，新开一个对话即可——工具目录在会话开始时注入，这是[插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})里记下的实际使用经验。

## 全系列回顾

| 卷 | 主题 | 对应篇目 |
| --- | --- | --- |
| 卷一 | 使用者入门 | [生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }}) + 6 篇插件介绍 |
| 卷二 | 开发基础 | [第一个插件]({{ '/posts/first-dsh-plugin/' | relative_url }}) · [工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }}) · [配置]({{ '/posts/dsh-plugin-config/' | relative_url }}) · [打包安装]({{ '/posts/dsh-bundle-package/' | relative_url }}) · [发布索引]({{ '/posts/publish-dsh-plugin-index/' | relative_url }}) |
| 卷三 | 进阶架构 | [Cordis 框架]({{ '/posts/cordis-fundamentals/' | relative_url }}) · [提示词配置持久化插件]({{ '/posts/dynamic-cordis/' | relative_url }}) · [LLM 适配器]({{ '/posts/llm-adapter/' | relative_url }}) · [Host + Client UI]({{ '/posts/host-ui-tools/' | relative_url }}) |
| 卷四 | 工程实践 | [版本兼容]({{ '/posts/engine-dsh-compatibility/' | relative_url }}) · [调试排错]({{ '/posts/dsh-debugging/' | relative_url }}) · [安全边界]({{ '/posts/dsh-plugin-security/' | relative_url }}) · 本篇复盘 |

从一行 `console.log` 的插件，到能被用户在 dsh-market 搜到、能被 AI 稳定调用、可逆且安全的便签，这中间没有魔法——就是 Cordis 的插件契约、工具设计原则、bundle 分发机制，以及一层层明确的权限边界。

## 小结

做插件的完整路径可以浓缩成一句话：**从真实痛点确定能力边界，用 Cordis 契约实现一次、暴露给两个调用方，按可逆与最小权限设计工具，打包发布到索引，再用检查与评估持续验证。**

本站的 [dsh-sticky-notes]({{ '/posts/dsh-sticky-notes/' | relative_url }}) 是这套路径的一个实例；[dsh-json-editor]({{ '/posts/dsh-json-editor/' | relative_url }})、[dsh-redis-client]({{ '/posts/dsh-redis-client/' | relative_url }}) 等也可以用同一套视角去读。

想自己动手，从[第一个 DSH 插件]({{ '/posts/first-dsh-plugin/' | relative_url }})开始，照着[系列导航页]({{ '/plugins/' | relative_url }})一路往下走就行。
