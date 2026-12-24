---
title: 插件市场与侧栏面板
date: 2026-12-24 21:56:00 +0800
categories: [技术教程]
tags: [DSH 工作台, 插件]
---

这是「DSH 工作台教程系列」卷二第 1 篇。按安装版 `docs/user/guide/plugin-market.zh.md` 整理插件索引与发现页，并说明插件如何变成侧栏面板。

## 插件与面板的关系

安装版 [Host 服务 + Client UI 组合]({{ '/posts/host-ui-tools/' | relative_url }})讲过一个操作、两个调用方：

- **Host 服务**：提供真实能力与数据
- **Client UI**：把能力渲染成面板，供人直接操作
- **Agent 工具**：同一能力暴露给模型调用

所以侧栏里多出来的面板，不是独立小工具，而是**插件把 Host 服务呈现给人的入口**。

## 打开「发现」

安装版指南写明：

1. 打开**插件**，在**实验性插件**下找到**自定义插件索引**并打开开关
2. **已安装**旁边出现**发现**标签页，Creator 模式也会获得只读的 `plugin_market` 工具
3. 关闭该组合包会再次移除这两者

**DSH 不内置任何索引源**。选择**发现** → **添加索引源**，输入索引文件 URL：

- 必须是 `http:` 或 `https:`，不含用户名、密码或 `#` 片段
- 网络路径上任何人都能修改 `http:` 索引，包括其中列出的安装 spec；不受你控制的网络应使用 `https:`
- 每个索引源属于当前 profile

## 浏览与安装

- 工具栏左侧索引菜单切换索引源，也可**管理索引源…**，其中显示每个源最近一次的错误
- 搜索匹配名称、作者、关键词以及所有语言的标题、描述、分类与标签，并容忍拼写错误
- **标签**菜单、分类按钮与**排序**菜单使用索引声明的元数据；**发布时间**按每个插件最新版本排序

更完整的插件生态工作流见[ DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})，发布自己的索引见[发布插件与插件索引]({{ '/posts/publish-dsh-plugin-index/' | relative_url }})。

## 安全边界

从索引安装等于把扩展装进工作台：

| 检查 | 原因 |
| --- | --- |
| 索引源是否可信 | `http:` 可被中间人篡改安装 spec |
| 插件权限需求 | 是否要求放宽沙箱或审批 |
| 是否声明兼容版本 | 见[版本兼容与 engines.dsh]({{ '/posts/engine-dsh-compatibility/' | relative_url }}) |
| 是否含外部端点 | 是否会静默外发数据 |

安装前先看详情与权限，别只看图标和标题。

## 侧栏面板的日常使用

- 已启用插件在侧栏或插件页出现入口
- 面板与 Agent 共享同一份 Host 服务状态（例如便签面板里新增的便签，Agent 也能查到）
- 面板操作通常带确认，与 Agent 工具遵循同一套审批原则

具体面板实操见[常用内置面板实操]({{ '/posts/dsh-wb-panels/' | relative_url }})。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [第一个真实任务]({{ '/posts/dsh-wb-first-task/' | relative_url }}) |
| 卷二 · 本篇 | 插件市场与侧栏面板 |
| 卷二 · 下一篇 | [常用内置面板实操]({{ '/posts/dsh-wb-panels/' | relative_url }}) |
| 相关 | [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }}) · [Host 服务 + Client UI]({{ '/posts/host-ui-tools/' | relative_url }}) |
| 总览 | [DSH 工作台使用教程总览]({{ '/posts/dsh-wb-roadmap/' | relative_url }}) |
| 导航页 | [DSH 工作台系列]({{ '/dsh-workbench/' | relative_url }}) |

## 踩坑与最佳实践

**找不到「发现」标签页**。先在实验性插件中打开自定义插件索引。

**添加了索引源却搜不到**。在管理索引源里看最近一次错误，检查 URL 与网络。

**用 `http:` 索引图省事**。不受控网络下用 `https:`。

**看到图标就装**。先看权限与兼容版本。

## 小结

- 插件的 Client UI 注册为侧栏面板，背后与 Agent 工具共享 Host 服务
- 自定义插件索引默认关闭，开启后出现「发现」标签页；DSH 不内置索引源
- 索引源按 profile 管理，优先 `https:`，错误可在管理页查看
- 安装插件前核对来源、权限与版本兼容

下一篇实操几个常用内置面板。

想深入的话，从这几个地方入手：

- [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})
- [Host 服务 + Client UI 组合]({{ '/posts/host-ui-tools/' | relative_url }})
