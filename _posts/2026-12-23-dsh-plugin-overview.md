---
title: DSH 插件生态总览：安装、索引与工作流
date: 2026-12-23 19:20:00 +0800
categories: [DSH插件]
tags: [DSH, DSH Plugin, 插件索引]
---

这是「DeepSeek Harness 插件系列」的总入口。前面已经发了 6 篇插件介绍，每一篇都重复写了安装步骤；这篇把公共部分抽出来，并给一张功能对照表，方便按需求挑插件。后面还会补上开发与发布向的文章，形成从使用到上线的完整系列。

## DSH 插件是什么

DeepSeek Harness（DSH）的插件（bundle）是附带配置层的 npm 包，安装到某个 profile 后，会为 Agent 增加侧栏入口、工具能力或配置项。它和 DSH 本身一样基于 Cordis 插件体系：注册是副作用，卸载时会撤销。

目前这批插件主要做两类事：

- **侧栏小工具**：便签、JSON 编辑器、个税计算器、文件管理
- **数据库客户端**：Redis、MySQL，既能手动操作，也把只读能力暴露给 AI

## 安装方式

### 方式一：通过 dsh-market 搜索安装（推荐）

1. 打开 DSH 的**插件**页面，进入 **dsh-market**（「发现」标签页）
2. 搜索插件名称（如「便签」或 `dsh-sticky-notes`）
3. 找到卡片点**安装**，在确认框里核对来源（npm 包与注册表）后确认
4. 安装后从左侧栏打开对应入口

**如果「发现」里还没有插件索引**，先添加索引源：

**插件** → **实验性插件** → 开启**自定义插件索引** → 「已安装」旁的**发现**标签 → **添加索引源**，填入：

```text
https://gougou1993.github.io/gougou1993-dsh-plugin-index-repo/index.json
```

几个要点：

- 索引源属于当前 profile，不是全局的
- 索引是第三方内容，DSH 校验格式但不验证声明，只添加可信来源
- 优先用 `https:` 索引；`http:` 索引在网络路径上可能被篡改，连安装 spec 一起改掉

### 方式二：命令行安装（CLI / 源码环境）

DSH 内部通过 pnpm 把插件作为组合包安装到指定 profile：

```bash
dsh plugin --profile desktop add @oakzhong/dsh-sticky-notes
```

- 把 `desktop` 换成你的 profile 名
- 指定版本：`dsh plugin --profile desktop add @oakzhong/dsh-sticky-notes@1.1.28`
- 启动：`dsh --profile desktop`
- 卸载：`dsh plugin --profile desktop remove @oakzhong/dsh-sticky-notes`

> 需要 Node.js 24.22.3+ 与 DSH 0.2.x。插件包会声明 `dsh.bundle`，安装时自动加入 profile 的组合列表。

## 插件一览

| 插件 | 包名 | 类型 | 一句话 |
| --- | --- | --- | --- |
| [便签]({{ '/posts/dsh-sticky-notes/' | relative_url }}) | `@oakzhong/dsh-sticky-notes` | 侧栏工具 | 彩色卡片随手记，支持 AI 增删查与归档 |
| [文件管理]({{ '/posts/dsh-file-manager/' | relative_url }}) | `@oakzhong/dsh-file-manager` | 侧栏工具 | 浏览、预览、编辑工作区文件 |
| [JSON 编辑器]({{ '/posts/dsh-json-editor/' | relative_url }}) | `@oakzhong/dsh-json-editor` | 侧栏工具 | 实时校验、格式化、树形浏览、导入导出 |
| [个税计算器]({{ '/posts/dsh-income-tax/' | relative_url }}) | `@oakzhong/dsh-income-tax` | 侧栏工具 | 中国个税按月/累计/年度三种算法 |
| [Redis 客户端]({{ '/posts/dsh-redis-client/' | relative_url }}) | `@oakzhong/dsh-redis-client` | 数据库 | 多连接管理、键值浏览、命令执行 |
| [MySQL 客户端]({{ '/posts/dsh-mysql-client/' | relative_url }}) | `@oakzhong/dsh-mysql-client` | 数据库 | 查询标签、表结构、EXPLAIN、用户管理 |

### 按场景选

| 你想做的事 | 用哪个 |
| --- | --- |
| 随手记点东西，让 AI 帮忙列出来 | 便签 |
| 不想离开对话去翻文件 | 文件管理 |
| 检查或美化一段 JSON | JSON 编辑器 |
| 算工资到手多少 | 个税计算器 |
| 看 Redis 里有哪些键、查某个值 | Redis 客户端 |
| 写 SQL、看表结构、分析执行计划 | MySQL 客户端 |

## AI 工具与手动操作的边界

这批数据库插件有个共同设计：**面板里可以手动做完整操作，但暴露给 AI 的能力是只读的**。

以 MySQL 客户端为例，AI 只能调用 `mysql_query` 做 SELECT / SHOW / EXPLAIN / DESCRIBE，写操作会被拒绝；删库、改用户、改密码这类动作必须在面板里手动完成并确认。便签的删除也是软删除（移到废纸篓），可以放回，不会永久丢失。

这是 Agent Tools 设计里"最小权限 + 可逆优先"原则的落地——让 AI 提效，但不让它独自承担不可逆操作的后果。

## 更新与卸载

图形界面里，插件页会显示**已安装**、**有新版本**或**随 DSH 提供**的状态；有新版本时点更新即可。命令行：

```bash
dsh plugin --profile desktop add @oakzhong/dsh-sticky-notes@latest
dsh plugin --profile desktop remove @oakzhong/dsh-sticky-notes
```

遇到"装上了但 AI 看不到新工具"，新开一个对话通常就好——工具目录在会话开始时注入。

## 系列导航

这篇是使用向的总入口。接下来的文章会按下面四卷展开：

| 卷 | 内容 | 适合读者 |
| --- | --- | --- |
| 卷一 · 使用者入门 | 本总览 + 6 篇插件介绍 | 想用起来的人 |
| 卷二 · 插件开发基础 | 第一个插件、工具、Config、打包安装、发布索引 | 想自己写插件的人 |
| 卷三 · 进阶架构 | Cordis 服务与事件、动态 Cordis、LLM 适配器 | 想深入框架的人 |
| 卷四 · 工程实践 | 版本兼容、调试排错、安全边界、完整复盘 | 维护插件的人 |

> 卷二起的手写代码以 DSH 安装版官方文档为准，具体 API 与版本以你本机安装的版本为准。

## 小结

这 6 款插件覆盖日常记事、文件编辑、数据校验、个税计算和两种常用数据库，安装方式统一（dsh-market 或 CLI），安全边界也一致（AI 只读、危险操作手动确认）。

如果你只想用，从上面的对照表挑一个点进去就行；如果你想自己写插件，卷二会从最小插件一路讲到发布到插件索引。

想深入的话，从这几个地方入手：

- [DeepSeek Harness 入门与实战]({{ '/posts/deepseek-harness-tutorial/' | relative_url }})——先理解插件运行在什么框架里
- [Harness 工程入门与实战]({{ '/posts/harness-engineering-tutorial/' | relative_url }})——理解插件与工具、权限、循环的关系
- [Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }})——理解这批插件的工具设计原则
