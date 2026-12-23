---
title: MySQL 客户端（dsh-mysql-client）
date: 2026-12-19 18:06:28 +0800
categories: [DSH插件]
tags: [DSH, DSH Plugin]
---

在 DSH 里管理 MySQL：连数据库、写 SQL、看表结构、管库和账号。不用装 `mysql` 命令行工具，日常操作点一点就能完成，还能让 AI 帮你查数据。

> 安装方式、插件索引与全部插件对照见 [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})。

## 安装

### 方式一：通过 dsh-market 搜索安装（推荐）

如果你已经安装并配置好 **dsh-market** 插件，这是最简单的方式：

1. 打开 DSH 的**插件**页面，进入 **dsh-market**（「发现」标签页）。
2. 在搜索框输入插件名称 **MySQL 客户端**（或 `dsh-mysql-client`）。
3. 找到对应卡片，点**安装**，在确认框里核对来源后确认即可。
4. 安装后打开左侧栏对应入口就能用了。

> 如果「发现」里还没有插件索引，先添加索引源：打开**插件**页面 → **实验性插件** → 开启**自定义插件索引** → 「已安装」旁的**发现**标签 → **添加索引源**，填入：
> ```
> https://gougou1993.github.io/gougou1993-dsh-plugin-index-repo/index.json
> ```
> 索引源属于当前 profile；请从可信来源获取，安装前确认框会显示版本来源（npm 包与注册表）。

### 方式二：命令行安装（CLI / 源码环境）

如果你用命令行运行 DSH，可以把它作为组合包安装到某个 profile（内部由 pnpm 完成安装）：

```sh
dsh plugin --profile desktop add @oakzhong/dsh-mysql-client
```

- 把 `desktop` 换成你的 profile 名。
- 想装指定版本：`dsh plugin --profile desktop add @oakzhong/dsh-mysql-client@1.3.2`。
- 安装后用 `dsh --profile desktop` 启动即可；`dsh plugin --profile desktop remove @oakzhong/dsh-mysql-client` 可卸载。

> 需要 Node.js 24.22.3+ 与 DSH 0.2.x。该包会声明 `dsh.bundle`，安装时自动加入 profile 的组合列表。

## 它能帮你做什么

- **连上数据库**：新建连接，填主机、端口、用户名、密码，支持分组、一键测试连通性。
- **看服务器状态**：一键查看版本、运行时间、连接数、慢查询数等运行指标。
- **写 SQL 查数据**：多个查询标签各自保存 SQL 和结果；选库后写 SQL，按 ⌘/Ctrl+Enter 执行；结果以表格展示，可导出 CSV 或 INSERT 语句。
- **EXPLAIN 分析**：一键为 SQL 加 EXPLAIN，看执行计划。
- **管表结构和索引**：查看字段、索引，通过生成的 ALTER 语句增删改列和索引。
- **管理数据库**：新建/删除数据库（系统库受保护），带搜索和确认。
- **管理用户**：查看账号、新建/删除用户、改密码、授权。
- **让 AI 帮忙**：在对话里用大白话查库、查表、看状态，且都是只读的，不会误改数据。

## 快速开始

1. 在 DSH 左侧栏打开「MySQL 客户端」。
2. 点「新建连接」，填主机（如 `127.0.0.1`）、端口（默认 `3306`）、用户名、密码，保存。
3. 点「测试连接」——绿色表示连通。
4. 选一个数据库，点「新建查询」，写 SQL 后按 **⌘/Ctrl+Enter** 执行。

> 只要目标 MySQL 服务网络可达就行，不用在本地装任何额外工具。

## 连接管理小贴士

- **分组**：给连接设分组名，相关连接归在一起，可整组折叠。
- **密码安全**：密码只存在 DSH 凭证库里，不写在浏览器、不回显；删除连接时会一并清除密码。
- **导出 / 导入**：连接可导出成 JSON（不含密码，可安全分享），导入时可选填密码。
- **关闭连接**：每个连接有「关闭连接」按钮，释放连接、下次查询自动重连——改了密码或数据库重启后用得上。

## SQL 与结果

- 查询标签可重命名（双击或点 ✎）、按名称搜索；每个标签独立保存 SQL、所选库和结果。
- 浏览数据表时点表名，会自动插入 `SELECT * FROM ... LIMIT 100;` 模板。
- 结果最多显示 500 行，超出会提示截断；可导出为 CSV 或 INSERT 语句。

## 表结构与索引

- 点表旁的齿轮图标，在「字段」「索引」标签间切换。
- 通过界面生成 `ALTER TABLE` 语句来新增、修改、删除列（名称、类型、长度、非空、默认值、备注、主键、自增）。
- 创建（可 UNIQUE）和删除索引。

## 让 AI 帮你操作

在对话里用大白话即可，所有 AI 能力都是**只读**的，不会误删或误改数据：

| 你能说 | 对应能力 |
| --- | --- |
| "查一下 SELECT DATABASE()" | `mysql_query`（仅只读 SQL）|
| "列出所有数据库" | `mysql_databases` |
| "列出 xxx 库的表" | `mysql_tables` |
| "看看 MySQL 服务器状态" | `mysql_info` |
| "测一下连接" | `mysql_test` |
| "看看 users 表的字段" | `mysql_describe` |
| "看看 users 表的索引" | `mysql_indexes` |
| "EXPLAIN 这条查询" | `mysql_explain` |
| "列出所有用户" | `mysql_users` |
| "关闭当前连接" | `mysql_close` |

也可以手动输入斜杠命令：

| 命令 | 作用 |
| --- | --- |
| `/mysql databases` | 列出数据库 |
| `/mysql tables <库名>` | 列出表 |
| `/mysql info` | 服务器状态 |
| `/mysql test` | 测试连接 |
| `/mysql query <只读SQL>` | 只读查询（用当前连接）|
| `/mysql describe <库名> <表名>` | 查看表字段 |
| `/mysql indexes <库名> <表名>` | 查看表索引 |
| `/mysql explain <SQL>` | EXPLAIN 分析（用当前连接）|
| `/mysql users` | 列出用户 |
| `/mysql close` | 关闭当前连接 |

> 只读约束：AI 的查询只接受 SELECT / SHOW / EXPLAIN / DESCRIBE，写操作（INSERT/UPDATE/DELETE/DROP）会被拒绝。建删库、用户管理、改密码这些请在面板里手动操作（带确认）。刚装完 AI 看不到能力时，新开一个对话。
