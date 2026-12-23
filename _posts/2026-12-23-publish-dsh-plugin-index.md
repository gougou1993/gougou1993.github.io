---
title: 发布插件与插件索引：让用户在 dsh-market 搜到你
date: 2026-12-23 19:32:00 +0800
categories: [DSH插件开发]
tags: [DSH, DSH Plugin, Plugin Index, GitHub Pages]
---

上一篇把 bundle 装进了 profile，但这还只是"本地能装"。要让别人在 dsh-market 里搜到、点一下就安装，还差两步：**把包发布到 npm**，以及**把版本信息写进插件索引**。

这是卷二最后一篇，也是起手四篇的收官。会用到本站之前的 GitHub Pages 和 Actions 教程——插件索引本身就是一个部署在静态主机上的 JSON 文件。

## 整体链路

```text
写插件 → 打包 bundle → pnpm publish 到 npm
                              ↓
                    索引文件列出包名与版本
                              ↓
                    部署到静态主机（如 GitHub Pages）
                              ↓
                    用户添加索引源 → dsh-market 搜索安装
```

DSH 不内置任何索引源。用户开启「自定义插件索引」后，自己添加信任的 `index.json` 地址；索引属于当前 profile。

## 第一步：发布到 npm

在 bundle 的 `package.json` 里确认几件事：

- `name`：npm 包名，在索引内唯一
- `version`：精确 SemVer 版本
- `files`：包含 `index.js`、`cordis.patch.yml` 和编译输出
- `dsh.bundle.patch`：指向 patch 文件
- `engines.dsh`：支持的 DSH 版本范围
- `prepare` 或 `prepublishOnly`：确保发布的是**构建好的代码**

然后：

```bash
pnpm publish --access public
```

为什么要强调构建产物：npm 安装拿到的是 tarball，没有构建环节。如果发布的是 TypeScript 源码而没有编译输出，用户装上会直接加载失败。这和上一篇讲 git 安装时 `prepare` 脚本那道坎是同一回事——npm 分发的好处就是**构建在发布前完成，用户不需要授权构建脚本**。

> 私有插件可以不发 npm，改用 `pnpm pack` 打 tarball 分发，或在索引里写 Git source（需锁 commit 并由用户授权构建）。

## 第二步：认识插件索引

插件索引是一个 UTF-8 编码的 JSON 文件，默认不超过 128 MiB，以 2xx 状态码返回且不经过重定向。放到任意静态主机即可——GitHub Pages、GitLab Pages、对象存储都行。

本站的 DSH 插件索引就放在一个独立的 GitHub Pages 仓库里：

```text
https://gougou1993.github.io/gougou1993-dsh-plugin-index-repo/index.json
```

### 索引格式

一个最小索引：

```json
{
  "format": 1,
  "title": { "en": "My plugins", "zh": "我的插件" },
  "plugins": [
    {
      "name": "@team/dsh-foo",
      "title": "Foo",
      "description": "Adds the foo tool",
      "icon": "icons/foo.svg",
      "author": "Team",
      "homepage": "https://example.com/dsh-foo",
      "repository": { "url": "https://github.com/team/dsh-foo" },
      "versions": [
        {
          "version": "1.1.0",
          "publishTimestamp": 1790476800,
          "source": { "type": "npm" },
          "engines": { "dsh": ">=0.2.0-rc.2" }
        }
      ]
    }
  ]
}
```

三层字段：

| 层级 | 必填字段 | 说明 |
| --- | --- | --- |
| 根 | `format`（固定 `1`）、`plugins` | `title`、`description` 可选，为 `LocalizedText` |
| 插件 | `name`、`versions` | `title`、`description`、`icon`、`author`、`homepage`、`repository`、`metadata` 可选 |
| 版本 | `version`、`publishTimestamp`、`source` | `engines.dsh` 可选 |

`LocalizedText` 可以是字符串，也可以是 `{"en": "...", "zh": "..."}` 这样的对象（必须含 `en`）。`publishTimestamp` 是 Unix 秒。

`source` 有两种形式：

```json
{ "type": "npm", "registry": "https://registry.npmjs.org/" }
{ "type": "git", "url": "https://github.com/team/repo", "commit": "40位SHA", "path": "packages/foo" }
```

DSH 校验很严格，违反规则会**拒绝整个索引**，并在「管理索引源…」里显示具体原因和 JSON 路径。

### 图标

图标可以内联成 `data:` URL（SVG/PNG/JPEG/WebP，不超过 32 KiB），也可以是单独文件。相对 URL 相对于索引文件解析——把 `icons/` 目录和 `index.json` 并排放在静态主机上，无需改路径。跨源绝对图标 URL 必须是 `https:`。

## 用参考生成器生成索引

手写 JSON 容易出错，DSH 仓库自带参考生成器。准备一份 `plugins.txt`，每行一个 npm 包名或 https Git 仓库 URL，空行和 `#` 开头的行忽略：

```text
@team/dsh-foo
https://github.com/team/dsh-bar
```

在 DSH 源码仓库运行：

```bash
pnpm --filter @deepseek-ai/dsh-plugin-market-generator start \
  --input plugins.txt --output site/index.json --title "Team plugins"
```

生成器会：

- 对 npm 包列出所有未弃用、非私有且声明了 `dsh.bundle` 的版本
- 对 Git 仓库查找默认分支上非私有的组合包，以及对应标签处的版本
- 从最高版本取标题、描述、图标、作者、主页
- 只下载和读取文件，**不安装包、不运行代码**
- 采集 GitHub star（`GITHUB_TOKEN`）与 npm 周下载量指标

把输出的 `site/index.json` 连同 `icons/` 部署到静态主机即可。

## 部署到 GitHub Pages

这正是本站 [GitHub Pages 入门与实战]({{ '/posts/github-pages-tutorial/' | relative_url }}) 里"用户主页仓库"之外的另一种用法——**项目仓库发布静态资源**。

把 `index.json` 和 `icons/` 推到一个项目仓库，开启 Pages（分支直接部署或 GitHub Actions 都可以），就得到一个可公开访问的索引 URL。

配合 [GitHub Actions 教程]({{ '/posts/github-actions-tutorial/' | relative_url }})，还能每次发布新版本自动重新生成索引并部署：

```text
pnpm publish → 触发 workflow → 运行生成器 → 提交 index.json → Pages 更新
```

这样插件发版后，用户在 dsh-market 里刷新就能看到新版本，不用手动维护 JSON。

## 用户怎么装

用户侧的步骤在 [插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }}) 里写过：

1. **插件** → **实验性插件** → 开启**自定义插件索引**
2. **发现** → **添加索引源** → 填 `index.json` 的 URL
3. 搜索插件，点**安装**
4. 在确认框核对来源：npm 包与注册表，或 Git 仓库、commit、目录

确认框是关键的安全环节：索引是第三方内容，DSH 校验格式但不验证声明，**只添加你信任的索引源，安装前核对来源**。

> 索引源属于当前 profile。URL 必须是 `http:` 或 `https:`，不能含用户名、密码或 `#` 片段；网络路径上的 `http:` 索引可能被中间人篡改，优先用 `https:`。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 | [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }}) |
| 卷二 · 前一篇 | [打包与安装：从 patch 到 bundle]({{ '/posts/dsh-bundle-package/' | relative_url }}) |
| 卷二 · 本篇 | 发布插件与插件索引 |
| 卷三 · 下一篇 | Cordis 框架入门：服务与事件 |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**发布未构建的代码**。npm 安装不跑 build，务必发布编译产物。

**索引 JSON 写错一个字段导致整个索引被拒**。用参考生成器或索引校验器，别手工拼装复杂字段。

**用 `http:` 索引**。优先 `https:`，避免传输过程被篡改。

**图标跨源用了 `http:`**。跨源绝对图标 URL 必须是 `https:`。

**不声明 `engines.dsh`**。索引里的 `engines.dsh` 应与包自身一致，DSH 安装时会再次检查。

**索引长期不更新**。把生成器接进发布流程，发版即更新索引。

**在索引里放不可信来源**。索引声明不受验证，用户信任的是你，只收录你自己确认过的包。

## 小结

发布插件的最后一步不是 `pnpm publish`，而是**让用户能发现它**：

- 把构建好的 bundle 发到 npm
- 用参考生成器或手写合规 JSON 产出 `index.json`
- 部署到静态主机（GitHub Pages 就很合适）
- 用户在 dsh-market 添加索引源，搜索、核对来源、安装

至此卷二打通了"从零写一个插件到发布上线"的完整路径：最小插件 → 工具与配置（待补）→ 打包安装 → 发布索引。卷三开始深入 Cordis 框架本身。

想深入的话，从这几个地方入手：

- 安装版 `docs/user/guide/plugin-market.zh.md`——索引格式与生成器的权威文档
- 安装版 `docs/user/develop/basic/publish.zh.md`——打包与分发
- 本站的 [GitHub Pages 入门与实战]({{ '/posts/github-pages-tutorial/' | relative_url }}) 与 [GitHub Actions 入门与实战]({{ '/posts/github-actions-tutorial/' | relative_url }})——索引托管与自动化
