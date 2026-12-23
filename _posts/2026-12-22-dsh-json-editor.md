---
title: JSON 编辑器（dsh-json-editor）
date: 2026-12-22 20:15:28 +0800
categories: [DSH插件]
tags: [DSH, DSH Plugin]
---

在 DSH 侧边栏打开的 JSON 编辑器。编辑、格式化、校验、树形浏览——一边写一边就知道 JSON 对不对，内容自动保存在本机。

> 安装方式、插件索引与全部插件对照见 [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})。

## 安装

### 方式一：通过 dsh-market 搜索安装（推荐）

如果你已经安装并配置好 **dsh-market** 插件，这是最简单的方式：

1. 打开 DSH 的**插件**页面，进入 **dsh-market**（「发现」标签页）。
2. 在搜索框输入插件名称 **JSON 编辑器**（或 `dsh-json-editor`）。
3. 找到对应卡片，点**安装**，在确认框里核对来源后确认即可。
4. 安装后从左侧栏打开「JSON 编辑器」就能用了。

> 如果「发现」里还没有插件索引，先添加索引源：打开**插件**页面 → **实验性插件** → 开启**自定义插件索引** → 「已安装」旁的**发现**标签 → **添加索引源**，填入：
> ```
> https://gougou1993.github.io/gougou1993-dsh-plugin-index-repo/index.json
> ```
> 索引源属于当前 profile；请从可信来源获取，安装前确认框会显示版本来源（npm 包与注册表）。

### 方式二：命令行安装（CLI / 源码环境）

如果你用命令行运行 DSH，可以把它作为组合包安装到某个 profile（内部由 pnpm 完成安装）：

```sh
dsh plugin --profile desktop add @oakzhong/dsh-json-editor
```

- 把 `desktop` 换成你的 profile 名。
- 安装后用 `dsh --profile desktop` 启动即可；`dsh plugin --profile desktop remove @oakzhong/dsh-json-editor` 可卸载。

> 需要 Node.js 24.22.3+ 与 DSH 0.2.x。该包会声明 `dsh.bundle`，安装时自动加入 profile 的组合列表。

## 它能帮你做什么

- **边写边校验**：输入 JSON 时实时显示「合法 / 无效 / 空」，错误直接来自解析器，方便定位。
- **格式化 / 压缩**：一键 2 空格美化，或压成一行。
- **树形浏览**：切到树形视图，按类型着色的可折叠结构，数组显示长度、对象显示键数。
- **文件交换**：从本地 `.json` 文件导入，或把当前内容导出为 `data.json`。
- **复制 / 示例 / 清空**：一键复制内容、载入示例、清空（带确认）。
- **统计与自动保存**：底部显示字符数和键数；内容自动存本机，刷新/重启不丢。

## 快速开始

1. 在 DSH 左侧栏打开「JSON 编辑器」。
2. 在编辑区粘贴或输入 JSON，顶部即时显示是否合法。
3. 点「格式化」美化排版，或切到「树形」标签浏览结构。
4. 用「导入」「导出」和本地文件交换数据。

> 所有内容自动保存在浏览器本地，不用手动保存。
