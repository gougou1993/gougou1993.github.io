---
title: DSH 插件打包与安装：从 patch 到 bundle
date: 2026-12-23 19:30:00 +0800
categories: [DSH插件开发]
tags: [DSH, DSH Plugin, Bundle, Profile]
---

上一篇用 `--patch` 把本地源码直接挂进 Web UI，适合边写边调。要发给别人用，就得打包成可安装的**组合包（bundle）**，装进某个 profile。

这篇讲清 bundle 与 profile 两个概念、怎么写 manifest、安装后配置树长什么样、多层 patch 的覆盖顺序，以及从 GitHub 安装时容易踩的构建脚本坑。基于安装版 `docs/user/develop/basic/publish.zh.md`，具体行为以你本机版本为准。

## 两个概念，两种 manifest

安装机制建立在两个概念上，都由 `package.json` 描述，但在 `dsh` 字段下声明的 manifest 不同：

| 概念 | manifest | 回答的问题 | 谁拥有 |
| --- | --- | --- | --- |
| 组合包（bundle） | `dsh.bundle` | 这个包贡献什么配置层？ | 插件作者，用来分发 |
| Profile | `dsh.profile` | 这套可启动组合由哪些 bundle 按什么顺序组成？ | 用户，由 CLI 维护 |

**组合包是你编写并分发的东西；profile 是用户用 `dsh --profile <name>` 启动的东西。没有东西同时是两者。**

回忆一下[插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})里的命令：

```bash
dsh plugin --profile desktop add @oakzhong/dsh-sticky-notes
```

这里 `@oakzhong/dsh-sticky-notes` 是 bundle，装进了 `desktop` 这个 profile。

## 创建一个 bundle

沿用上一篇的 `hello-plugin`，目录结构：

```text
hello-plugin/
├── package.json       # 声明 dsh.bundle
├── cordis.patch.yml   # 被 profile 应用时插入的配置层
└── index.js           # patch 引用的插件模块
```

`package.json`：

```json
{
  "name": "dsh-hello-plugin",
  "version": "0.1.0",
  "type": "module",
  "main": "index.js",
  "files": ["index.js", "cordis.patch.yml"],
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  }
}
```

插件入口 `index.js`：

```js
export const name = 'hello-plugin'

export function apply() {
  console.log('[hello-plugin] plugin loaded!')
}
```

`cordis.patch.yml`：

```yaml
- insert:
    - id: hello
      name: dsh-hello-plugin
```

和上一篇 `--patch` 覆盖层的区别：**这里按包名引用插件，而不是相对源码路径**，这样 Node 的模块解析才能找到已安装的代码。

`dsh.bundle.patch` 也接受有序文件列表，例如 `["./base.patch.yml", "./web.patch.yml"]`，launcher 按顺序把它们作为同一层应用。

### 声明版本兼容

用 `engines.dsh` 声明支持的 DSH 版本范围：

```json
{
  "engines": {
    "dsh": ">=0.2.0 <0.3.0"
  }
}
```

安装和 profile 启动时会拒绝运行版本不满足范围的 bundle；没有声明时，改为检查 `@deepseek-ai/dsh*` peer 依赖范围。预发布版本参与 SemVer 匹配，写范围时要留意（卷四会专讲版本兼容）。

> 没有 `dsh.bundle` 声明的包仍可安装，但只作为普通依赖：`dsh plugin` 会打印警告且不激活任何层。如果包是供插件 import 的库，就该用这种格式。

## 安装进 profile

在 `hello-plugin` 所在目录执行：

```bash
dsh plugin --profile demo add ./hello-plugin
```

`dsh plugin --profile <name> <args...>` 在 profile 目录内转发给 pnpm，所以所有 pnpm 子命令都可用。

首次使用会初始化 profile（`@deepseek-ai/dsh-base` 作为第一个 bundle），pnpm 链接该目录，而 `dsh` 因为包声明了 `dsh.bundle`，把它追加进 `dsh.profile.bundles`：

```json
{
  "name": "dsh-profile-demo",
  "private": true,
  "dependencies": {
    "dsh-hello-plugin": "link:/path/to/hello-plugin"
  },
  "dsh": {
    "profile": {
      "bundles": [
        "@deepseek-ai/dsh-base",
        "dsh-hello-plugin"
      ]
    }
  }
}
```

profile 目录里还有 `cordis.patch.yml`，放用户自己的 patch 层，始终在所有 bundle 层之后应用。

### 验证与启动

先不启动，只看合成后的配置树：

```bash
dsh --profile demo --dump-config
```

输出里应该能看到 `# == dsh-hello-plugin` 这一层。确认无误再启动：

```bash
dsh --profile demo
```

卸载：

```bash
dsh plugin --profile demo remove dsh-hello-plugin
```

会同时移除 pnpm 依赖和对应的配置层。

## 加载顺序：谁覆盖谁

生效配置在空根之上按下面顺序逐层组合：

1. `dsh.profile.bundles` 列表里的 bundle patch，按列表顺序（先 `dsh-base`，再按加入顺序）
2. profile 自己的 `cordis.patch.yml`
3. home 级的 `$DSH_HOME/cordis.patch.yml`（各 profile 共享的机器本地偏好）
4. 每个 `--patch <path>` overlay，按命令行参数顺序

**后应用的层按行胜出，且 patch 替换目标行的整个 `config` 值，不是深度合并键。**

这给 bundle 作者两个推论：

- 你的 patch 可以按 `id` 覆盖前面层的行，但**必须重述该行需要的每一个键**，不能只写要改的那个
- 用户可以在自己 profile 的 `cordis.patch.yml` 里覆盖你的行，无需改你的包——所以给合理的默认值，其余交给 schema

> 这也是为什么 `dsh --dump-config` 是排查配置问题的第一工具：它把最终合成结果直接摊开给你看。

## 从 GitHub 安装：构建脚本这道坎

发布到 npm 不是必须的，用户可以直接从 git 安装：

```bash
dsh plugin --profile demo add github:you/hello-plugin
```

但 git 安装拉的是**源码，不是构建产物**：没有任何环节运行 `build` 脚本，TypeScript 包到手时没有编译输出，加载会失败。需要两边配合：

**作者**提供 `prepare` 脚本（pnpm 在 git 安装后运行），从源码构建出发布入口，且必须自包含——不能假设旁边有 monorepo checkout。

**用户**为构建授权。pnpm ≥10 默认拒绝运行 git 依赖的 `prepare` 脚本，首次 `add` 会失败；`dsh` 会提示把 pnpm 打印的包键写进该 profile 的 `pnpm-workspace.yaml`：

```yaml
allowBuilds:
  dsh-hello-plugin: true
```

然后重新执行 `add`。

> 这项授权等于**允许该包的代码在安装时于你的机器上执行**，且不在 agent 沙箱内。只对可信源码授权，并锁定 commit（`github:you/hello-plugin#<sha>`），避免后续推送悄悄改变内容。

不想让用户做这项授权，就分发构建产物：

- **发布到 npm**：`pnpm publish` 时已构建好输出，安装的是预构建代码
- **交付 tarball**：`pnpm pack` 打包，用户执行 `dsh plugin add ./hello-plugin-0.1.0.tgz`

本站那批 `@oakzhong/dsh-*` 插件走的是 npm 分发，所以用户直接 `dsh plugin add` 就能装，不需要授权构建脚本。这也是 [dsh-market 安装]({{ '/posts/dsh-plugin-overview/' | relative_url }})背后的形式。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 | [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }}) |
| 卷二 · 前一篇 | [第一个 DSH 插件]({{ '/posts/first-dsh-plugin/' | relative_url }}) |
| 卷二 · 本篇 | 打包与安装：从 patch 到 bundle |
| 卷二 · 下一篇 | 发布插件与插件索引 |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**patch 里用包名，不用相对路径**。bundle 的 `cordis.patch.yml` 引用的是安装后的包，路径写法和开发态 `--patch` 不同。

**覆盖整行而不是合并键**。改配置时把该行所有必要键重述一遍，否则会丢掉默认值。

**安装前先 `--dump-config`**。确认 bundle 层真的出现在合成结果里，再启动应用。

**声明 `engines.dsh`**。别让用户装上一个和当前 DSH 不兼容的包。

**谨慎授权 git 构建脚本**。优先锁 commit，或改发 npm / tarball。

**按需选分发形式**。个人开发调试用 `--patch` 或本地 link；正式分发用 npm；私有交付用 tarball。

## 小结

从开发态到可安装，路径是清楚的：

```text
--patch 加载本地源码  →  打包成带 dsh.bundle 的 bundle
                      →  dsh plugin add 装进 profile
                      →  --dump-config 验证  →  启动
```

记住两个 manifest 的分工：**bundle 声明"贡献什么层"，profile 声明"按什么顺序叠哪些层"**；以及一条覆盖规则：**后应用的层按行胜出，整行替换**。

下一篇把最后一步补齐：把 bundle 发布到 npm，并写进自定义插件索引，让用户在 dsh-market 里搜得到。

想深入的话，从这几个地方入手：

- 安装版 `docs/user/develop/basic/publish.zh.md`——本篇对应的官方原文
- 安装版 `apps/cli/reference/README.zh.md`——profile 启动与层优先级的权威参考
- [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})——从使用者视角看安装
