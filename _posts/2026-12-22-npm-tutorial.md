---
title: npm 入门与实战
date: 2026-12-22 20:52:00 +0800
categories: [技术教程]
tags: [npm, Node.js, 包管理]
---

前面几篇教程讲的都是 Git 和静态站点。这篇换个方向——讲 npm，JavaScript 生态的包管理器。这个博客本身是 Jekyll（Ruby）写的，不用 npm，但它的主题 Chirpy 在构建时用到了 npm 工具链。理解 npm，对前端项目是必修课，对本站这类混合技术栈的项目也有帮助。

> 本篇属于 [JavaScript 教程系列]({{ '/posts/javascript-roadmap/' | relative_url }}) 的卷四工具链，系列目录见 [JavaScript 系列]({{ '/js/' | relative_url }})。

## npm 是什么

npm 是 Node.js 的包管理器。它做三件事：

1. **安装和管理依赖**——把别人写好的代码库拉到你的项目里
2. **运行脚本**——把常用命令封装成 `npm run xxx`
3. **发布包**——把你写的代码发布到 npm 仓库供别人使用

它和 Node.js 的关系：装 Node.js 时会自带 npm。本机版本：

```bash
$ node --version
v24.21.0
$ npm --version
11.20.0
```

| 概念 | 是什么 |
| --- | --- |
| npm | 包管理器（命令行工具） |
| Node.js | JavaScript 运行时 |
| registry | 包仓库，默认 `registry.npmjs.org` |
| 包（package） | 可复用的代码模块 |

## 核心概念

理解 npm，先记住三个东西：

```text
package.json      项目清单——声明依赖、脚本、元信息
package-lock.json 锁文件——锁定每个依赖的确切版本
node_modules/     依赖目录——实际安装的包（不提交）
```

它们的关系：`package.json` 声明"我要什么"，`package-lock.json` 记录"实际装了什么版本"，`node_modules` 是"装好的东西"。

### 依赖类型

`package.json` 里有两种常见依赖：

| 类型 | 字段 | 用途 | 例子 |
| --- | --- | --- | --- |
| 生产依赖 | `dependencies` | 运行时需要 | React、Express |
| 开发依赖 | `devDependencies` | 只在开发/构建时需要 | Webpack、ESLint、测试工具 |

区别的意义：部署到生产环境时可以用 `npm install --omit=dev` 只装生产依赖，减小体积。

## 快速上手

### 初始化项目

```bash
mkdir my-project && cd my-project
npm init -y          # 生成默认的 package.json
```

`-y` 表示跳过交互式问答，直接用默认值。

### 安装依赖

```bash
npm install lodash           # 安装到 dependencies
npm install -D vite          # 安装到 devDependencies（-D 是 --save-dev 的缩写）
npm uninstall lodash         # 卸载
```

装完后会生成 `package.json`、`package-lock.json` 和 `node_modules/`。

### 运行脚本

在 `package.json` 里定义脚本：

```json
{
  "scripts": {
    "dev": "vite --host",
    "build": "vite build",
    "test": "vitest"
  }
}
```

然后：

```bash
npm run dev        # 启动开发服务器
npm run build      # 构建
npm test           # 测试（test 是特殊脚本，可省略 run）
```

`npm run` 会自动把 `node_modules/.bin` 加入 PATH，所以脚本里能直接写 `vite` 而不用写完整路径。

## package.json 详解

一个典型的 `package.json`：

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "description": "一个示例项目",
  "main": "index.js",
  "scripts": {
    "dev": "vite --host",
    "build": "vite build"
  },
  "keywords": ["demo"],
  "author": "yourname",
  "license": "MIT",
  "dependencies": {
    "lodash": "^4.17.21"
  },
  "devDependencies": {
    "vite": "^7.0.0"
  }
}
```

关键字段：

- `name` / `version`：包名和版本，发布到 npm 时必需
- `scripts`：可运行的命令集合
- `dependencies` / `devDependencies`：依赖及其版本范围
- `main`：包的入口文件
- `license`：许可证

> 本项目里用 `yourname` 这样的占位符，不写实际用户名。

## 版本与锁文件

### 语义化版本

依赖版本前的符号有含义：

| 符号 | 含义 | 例子 |
| --- | --- | --- |
| `^` | 兼容版本，允许次要版本和补丁更新 | `^4.17.21` 可升到 `4.x.x` |
| `~` | 允许补丁更新 | `~4.17.21` 可升到 `4.17.x` |
| 无符号 | 精确版本 | `4.17.21` 只装这个版本 |
| `*` | 任意版本 | 一般不推荐 |

`^` 是最常见的默认值。它让依赖能在兼容范围内自动升级，获取 bug 修复。

### package-lock.json 必须提交

这是 npm 最容易踩的坑之一。

`package.json` 里的 `^4.17.21` 是一个**范围**，不同时间安装可能装到不同版本。而 `package-lock.json` 记录了**确切版本**——比如 `4.17.21`，确保每次安装结果一致。

类比本站：本站是 Jekyll 项目，用 `Gemfile.lock` 锁定 Ruby gem 的版本，避免本地和 CI 不一致。npm 的 `package-lock.json` 是同一个道理。

**规则：**

- `package.json` 和 `package-lock.json` 都要提交到 git
- `node_modules/` 绝对不要提交（在 `.gitignore` 里忽略）

本站在 `_config.yml` 的 exclude 列表里排除了 `package*.json`——因为 Jekyll 构建时不需要这些文件，避免它们被当作静态资源处理。

## 常用命令速查

| 命令 | 作用 |
| --- | --- |
| `npm init -y` | 初始化 package.json |
| `npm install` | 安装所有依赖 |
| `npm install <pkg>` | 安装到 dependencies |
| `npm install -D <pkg>` | 安装到 devDependencies |
| `npm uninstall <pkg>` | 卸载依赖 |
| `npm update` | 更新依赖到允许的最新版 |
| `npm ci` | 按 lock 文件精确安装（CI 推荐） |
| `npm run <script>` | 运行脚本 |
| `npm list` | 查看已安装的依赖树 |
| `npm audit` | 检查安全漏洞 |
| `npm prune` | 清理多余的包 |
| `npx <cmd>` | 临时运行包里的命令 |

### npm ci vs npm install

这是部署时的关键区别：

- `npm install`：根据 `package.json` 安装，可能更新 lock 文件
- `npm ci`：严格按 `package-lock.json` 安装，不修改 lock 文件，会先删掉 `node_modules`

**CI/CD 和部署时用 `npm ci`**——它保证安装结果和 lock 文件完全一致，可复现。本站的 Jekyll 部署虽然不用 npm，但同样的原则体现在 `bundle install` 依赖 `Gemfile.lock` 上。

### npx

`npx` 能临时运行一个包，不用先安装：

```bash
npx create-vite@latest my-app    # 创建项目，不全局安装
npx http-server                  # 临时起一个静态服务器
```

## 结合本站

本站是纯 Jekyll 站点，依赖用 Bundler 管理（`Gemfile` + `Gemfile.lock`），根目录没有 `package.json`。但 Chirpy 主题在构建时用 npm 工具链做 CSS 优化（Purgecss）——主题的源码里有 `purgecss.js` 和 `package.json`，本站的 `_config.yml` 里把它们排除了：

```yaml
exclude:
  - purgecss.js
  - "*.config.js"
  - "package*.json"
```

这说明一个现实：**即使是 Jekyll 站点，也可能间接依赖 npm 工具链**。不过作为站点使用者，不需要直接操作 npm——主题和 Actions 会处理。

什么时候 Jekyll 项目需要 npm：

- 主题自带前端构建步骤（如 Chirpy 的 CSS 优化）
- 需要自定义 JS/CSS 并用现代工具链（Vite、Tailwind）
- 用 npm 包做静态检查或内容处理

如果只是写 Markdown 文章，npm 完全不用碰。本站的日常更新就是如此——写文章、git 提交、push，Actions 自动构建部署。

## 踩坑与最佳实践

**别提交 node_modules**。它体积巨大、平台相关，应该加到 `.gitignore`：

```gitignore
node_modules/
```

**lock 文件要提交**。前面说过，`package-lock.json` 确保可复现安装。团队开发和 CI 都依赖它。

**部署用 npm ci**。可复现、更快、会校验 lock 文件和 package.json 一致。

**注意安全审计**。定期跑 `npm audit` 检查依赖漏洞：

```bash
npm audit           # 查看漏洞
npm audit fix       # 自动修复能修的
```

**全局安装要谨慎**。`npm install -g` 装到系统全局，可能需要管理员权限，且版本冲突难管理。能用 `npx` 临时运行就别全局装。

**锁文件冲突**。多人协作时 lock 文件容易冲突。解决：删除 `package-lock.json` 和 `node_modules`，重新 `npm install` 生成 lock 文件，再提交。

**版本范围要理解**。`^` 和 `~` 的行为不同，写依赖时心里有数。追求绝对稳定就用精确版本。

## 小结

npm 的核心就三件事：**用 package.json 声明依赖、用 lock 文件锁定版本、用 scripts 管理命令**。掌握这条主线，日常使用就够了。

本站虽然不用 npm 写文章，但理解它能帮你搞定前端项目，也理解 Chirpy 这类主题背后的工具链。Git 管版本、npm 管依赖、Jekyll 管生成、Actions 管部署——现代静态站点的技术栈就是这样拼起来的。

想深入的话，从这几个地方入手：

- [npm 官方文档](https://docs.npmjs.com/)
- [package.json 完整指南](https://docs.npmjs.com/cli/v11/configuring-npm/package-json)
- [语义化版本规范](https://semver.org/lang/zh-CN/)
- 本站的 `_config.yml` exclude 列表——看 Jekyll 站点怎么处理 npm 文件

> 最好的学习方式是建一个测试项目，把 `init`/`install`/`run`/`ci` 都敲一遍，看看 lock 文件怎么变。走一遍就理解了。
