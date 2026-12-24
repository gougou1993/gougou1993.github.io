---
title: pnpm 入门与实战
date: 2026-12-22 20:55:00 +0800
categories: [技术教程]
tags: [pnpm, Node.js, 包管理]
---

上一篇讲了 npm。这篇讲它的一个替代品——pnpm。如果你有多个 JavaScript 项目，或者每个项目的 `node_modules` 都占好几个 GB，pnpm 能显著改善这种状况。

> 本篇属于 [JavaScript 教程系列]({{ '/posts/javascript-roadmap/' | relative_url }}) 的卷四工具链，系列目录见 [JavaScript 系列]({{ '/js/' | relative_url }})。

本站的 DSH 插件文章里多次提到"内部由 pnpm 完成安装"——DSH 的插件管理底层用的就是 pnpm。本机也装了 pnpm 10.34.5。理解它，对使用 DSH 和现代前端项目都有帮助。

## pnpm 是什么

pnpm 是 Node.js 的包管理器，和 npm、yarn 是同一类工具。它的口号是"快速、节省磁盘空间的包管理器"。

它解决的核心问题是 npm 的两个痛点：

1. **磁盘占用大**：npm 在每个项目里都复制一份依赖。十个项目用同一个 React，磁盘上就有十份
2. **安装慢**：重复下载和解压相同的包

pnpm 的方案：**所有包只存一份到全局 store，项目里用链接引用**。同一个包的不同版本也只存一份内容。

## 核心原理

pnpm 的省空间来自两个机制：

**1. 内容寻址存储（content-addressable store）**

所有下载的包存到一个全局目录（通常是 `~/.local/share/pnpm/store`）。每个文件按内容哈希命名，内容相同的文件只存一份。

```text
全局 store/
├── 文件A（哈希 abc123）
├── 文件B（哈希 def456）
└── ...
```

十个项目都用 React 18，store 里只有一份 React 18 的文件。

**2. 硬链接 + 符号链接**

安装时，pnpm 从 store 硬链接文件到项目的 `node_modules`。硬链接不复制内容，只是多一个指向同一份数据的引用。

项目里的结构也和 npm 不同：

```text
node_modules/
├── .pnpm/                    # 所有包的实际内容（硬链接到 store）
│   ├── react@18.2.0/
│   └── lodash@4.17.21/
├── react -> .pnpm/react@18.2.0/node_modules/react   # 符号链接
└── lodash -> .pnpm/lodash@4.17.21/node_modules/lodash
```

顶层的 `node_modules` 里只有符号链接，指向 `.pnpm` 里的实际包。这种结构带来两个好处：

- **严格依赖隔离**：项目只能访问 `package.json` 里声明的依赖，不会意外用到"别人装的包"（npm 的扁平结构会有 phantom dependency 问题）
- **节省空间**：同一版本在任何项目里都不重复存储

## 快速上手

### 安装

几种方式：

```bash
# 方式一：通过 corepack（Node.js 自带，推荐）
corepack enable
corepack prepare pnpm@latest --activate

# 方式二：通过 npm 全局安装
npm install -g pnpm

# 方式三：独立脚本（macOS / Linux）
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

本机用 corepack 管理，当前版本：

```bash
$ pnpm --version
10.34.5
```

> 用 corepack 的好处：pnpm 版本跟着项目的 `packageManager` 字段走，团队协作时版本一致。在 `package.json` 里加 `"packageManager": "pnpm@10.34.5"` 即可。

### 基本命令

```bash
pnpm init                    # 初始化 package.json
pnpm add lodash              # 安装到 dependencies
pnpm add -D vite             # 安装到 devDependencies
pnpm install                 # 安装所有依赖
pnpm remove lodash           # 卸载
pnpm run dev                 # 运行脚本
pnpm test                    # 运行 test 脚本（可省略 run）
```

`package.json` 的格式和 npm 完全一样，`pnpm init` 生成的也是标准 JSON。

## 与 npm 命令对照

大部分命令几乎一样，降低迁移成本：

| 操作 | npm | pnpm |
| --- | --- | --- |
| 初始化 | `npm init` | `pnpm init` |
| 安装所有依赖 | `npm install` | `pnpm install` |
| 安装生产依赖 | `npm install <pkg>` | `pnpm add <pkg>` |
| 安装开发依赖 | `npm install -D <pkg>` | `pnpm add -D <pkg>` |
| 卸载 | `npm uninstall <pkg>` | `pnpm remove <pkg>` |
| 运行脚本 | `npm run <script>` | `pnpm run <script>` |
| 全局安装 | `npm install -g <pkg>` | `pnpm add -g <pkg>` |
| 临时运行 | `npx <cmd>` | `pnpm dlx <cmd>` |
| 执行本地命令 | `npm exec <cmd>` | `pnpm exec <cmd>` |
| 锁文件 | `package-lock.json` | `pnpm-lock.yaml` |

最大的区别是 `add` 和 `remove`——pnpm 用这两个词代替了 npm 的 `install <pkg>` / `uninstall`。

## 实用特性

### 严格依赖隔离

pnpm 默认不允许访问未声明的依赖。假设项目只声明了 `express`，但 `express` 依赖了 `lodash`：

```javascript
// npm 下可能能跑（因为 lodash 被扁平化到顶层 node_modules）
const _ = require('lodash');

// pnpm 下会报错，因为项目没有声明 lodash
// 必须显式 pnpm add lodash
```

这是好事——它能在开发阶段就暴露"隐式依赖"问题，避免部署到生产环境后才崩溃。

### pnpm dlx

对应 npm 的 `npx`，临时运行一个包：

```bash
pnpm dlx create-vite@latest my-app
```

从 registry 下载、临时运行，不写进项目依赖。

### pnpm exec

执行项目本地 `node_modules/.bin` 里的命令：

```bash
pnpm exec eslint .
```

和 `pnpm run` 的区别：`run` 执行 `package.json` 里定义的脚本，`exec` 直接执行任意本地命令。

### workspace（monorepo）

pnpm 的 workspace 功能是它最受欢迎的特性之一。一个仓库里管理多个包：

```yaml
# pnpm-workspace.yaml
packages:
  - 'packages/*'
  - 'apps/*'
```

目录结构：

```text
my-monorepo/
├── pnpm-workspace.yaml
├── package.json
├── packages/
│   ├── ui/
│   └── utils/
└── apps/
    └── web/
```

在 workspace 里：

```bash
pnpm add lodash -w              # 装到根 workspace
pnpm add @my/utils --filter web # 装到 web 包
pnpm -r run build                # 递归执行所有包的 build
```

包之间可以互相引用：`pnpm add @my/utils --filter web --workspace`。

> workspace 是 pnpm 相对 npm 的一大优势。npm 从 v7 也支持 workspace，但 pnpm 的实现更成熟、性能更好。

## 结合本站

本站的 DSH 插件文章里都写了这样一句：

```text
如果你用命令行运行 DSH，可以把它作为组合包安装到某个 profile（内部由 pnpm 完成安装）
```

这说明 DSH 的插件管理底层用 pnpm 来装包。当你执行 `dsh plugin --profile desktop add @oakzhong/dsh-sticky-notes` 时，背后是 pnpm 在下载依赖、管理组合包。

本机环境：

```text
Node.js  v24.21.0
npm      11.20.0
pnpm     10.34.5
corepack 0.36.0
```

pnpm 适合这类场景——工具链需要管理大量依赖、要求安装快、磁盘占用小。DSH 作为桌面应用，用 pnpm 能让插件安装更轻量。

本站本身是 Jekyll 站点，不用 pnpm 写文章。但理解 pnpm 能帮你理解 DSH 插件的安装机制，也为以后做前端项目打基础。

## 踩坑与最佳实践

**提交锁文件**。`pnpm-lock.yaml` 必须提交到 git，和 npm 的 `package-lock.json` 一样，确保可复现安装。

**CI 用 frozen-lockfile**：

```bash
pnpm install --frozen-lockfile
```

这个选项在 lock 文件和 `package.json` 不一致时直接报错，而不是悄悄更新 lock 文件。CI/CD 里用它保证构建可复现。

**node_modules 结构不同**。pnpm 的 `node_modules` 不是扁平的，而是符号链接结构。少数工具（尤其是老工具）可能不兼容，假设依赖能被直接 require。遇到问题时：

- 检查是不是 phantom dependency（未声明的依赖）
- 显式声明依赖
- 极少数情况用 `node-linker=hoisted` 配置切回扁平结构

**corepack 启用**。如果 `pnpm` 命令找不到，先 `corepack enable`。Node.js 从 16 起自带 corepack，但默认可能没启用。

**版本锁定**。用 `packageManager` 字段锁定 pnpm 版本：

```json
{
  "packageManager": "pnpm@10.34.5"
}
```

配合 corepack，团队里每个人用的是同一个版本。

**store 位置**。全局 store 默认在用户主目录下。想改位置：

```bash
pnpm config set store-dir /path/to/store
```

**别混用包管理器**。同一个项目不要一会儿 npm install、一会儿 pnpm install。会生成多个锁文件，依赖状态混乱。一个项目只用一种。

## 小结

pnpm 的核心就两点：**全局 store + 链接机制**让它省空间、装得快；**严格依赖隔离**让它更安全。命令和 npm 高度相似，迁移成本低。

本站自己不用 pnpm，但 DSH 插件的底层安装依赖它。理解 pnpm，既能搞懂 DSH 的工作方式，也为前端项目打下基础。

想深入的话，从这几个地方入手：

- [pnpm 官方文档](https://pnpm.io/)
- [pnpm 动机与原理](https://pnpm.io/motivation)——为什么这么设计
- [workspace 指南](https://pnpm.io/workspaces)——monorepo 管理
- 本站的 DSH 插件文章——看 pnpm 在实际工具链里的应用

> 最好的学习方式是拿一个 npm 项目，把 `node_modules` 删掉，用 pnpm 重装一遍，对比磁盘占用和安装速度。差别一眼就能看出来。
