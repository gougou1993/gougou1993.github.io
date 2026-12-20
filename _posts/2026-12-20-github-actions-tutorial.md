---
title: GitHub Actions 入门与实战
date: 2026-12-20 10:50:00 +0800
categories: [技术教程]
tags: [GitHub, GitHub Actions, CI/CD, 自动化]
---

写代码的人大概都干过这些事：改完代码手动跑一遍测试、把构建产物传上服务器、发版前改一堆配置。重复、枯燥、还容易漏。GitHub Actions 就是干掉这类重复劳动的——把流程写成一个配置文件，推代码时自动跑。

这篇教程分两部分：前半讲清楚核心概念，后半带你逐行拆解本站真正在用的部署 workflow。看完你应该能自己读懂、改写一个 workflow。

## GitHub Actions 是什么

一句话：GitHub 自带的自动化平台。你在仓库里放一个 YAML 文件，定义"发生什么事的时候，做什么"，GitHub 就帮你在一台临时服务器上执行。

它和 Jenkins 这类传统 CI 工具最大的区别是**不用自己管服务器**——运行器（runner）由 GitHub 提供，`ubuntu-latest` 直接用。因为和仓库原生集成，权限、Webhook、制品、Pages 部署都是现成的，配置量比自建 CI 少很多。

常见用途：

- 持续集成：push 后自动跑测试、lint、类型检查
- 持续部署：构建产物自动发到 Pages、服务器或包仓库
- 定时任务：每天自动生成报表、抓取数据
- 仓库自动化：给 issue 打标签、自动回复、同步内容

## 核心概念

先把几个词理清，后面看配置才不会懵：

| 概念 | 是什么 | 类比 |
| --- | --- | --- |
| Workflow（工作流） | 一个 `.yml` 文件，完整的自动化流程 | 一份菜谱 |
| Event（事件） | 触发工作流的动作，如 push、PR | "开火"这个动作 |
| Job（任务） | 工作流里的一个独立执行单元，跑在一台 runner 上 | 一道菜 |
| Step（步骤） | Job 里的每一步，可以跑命令或用 action | 一个操作步骤 |
| Action（动作） | 可复用的 step 封装，别人写好的 | 现成的调料包 |
| Runner（运行器） | 执行 job 的机器 | 灶台 |

它们的关系：

```yaml
name: 我的第一个工作流        # workflow 的名字

on: push                     # event：push 时触发

jobs:                        # 一个 workflow 可以有多个 job
  greeting:                  # job id
    runs-on: ubuntu-latest   # 指定 runner
    steps:                   # step 列表，按顺序执行
      - name: 打印一句话
        run: echo "Hello, GitHub Actions!"
      - name: 用现成的 action
        uses: actions/checkout@v7
```

把这个文件存成 `.github/workflows/hello.yml`，push 到仓库，去 Actions 页就能看到它跑起来了。这就是一个最小的完整 workflow。

> 注意：`on:` 在 YAML 里会被解析成布尔值 `true`，这是 YAML 1.1 的历史遗留。GitHub 对此做了兼容处理，照常写 `on:` 就行，不用加引号。

## 触发器详解

`on` 决定工作流什么时候跑。常用的几种：

```yaml
on:
  push:                      # 推送到分支或标签
    branches: [main]
    paths-ignore:            # 这些文件变化时跳过
      - README.md
  pull_request:              # PR 创建/更新时
    branches: [main]
  schedule:                  # 定时触发（UTC 时间）
    - cron: '0 8 * * *'      # 每天 16:00（北京时间）
  workflow_dispatch:         # 手动触发，Actions 页会出现 Run 按钮
```

本站的 workflow 同时用了 `push` 和 `workflow_dispatch`：

```yaml
on:
  push:
    branches:
      - main
      - master
    paths-ignore:
      - .gitignore
      - README.md
      - LICENSE
  workflow_dispatch:
```

`paths-ignore` 的用处是：改 README 这种不影响构建的改动，没必要重新部署一遍站点，直接跳过。

## 实战：拆解本站的 Pages 部署 workflow

下面是本站 `.github/workflows/pages-deploy.yml` 的真实内容（略有精简）。我们逐段看。

### 全局配置

```yaml
name: "Build and Deploy"

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: true
```

`permissions` 是**最小权限原则**：只给 workflow 需要的权限——读代码、写 Pages、OIDC 令牌换取部署权限。默认给全部权限是安全隐患，养成显式声明的习惯。

`concurrency` 防止并发部署：如果用户连续 push 两次，第二次部署会把第一次覆盖。设了同一个 `group` 后，新任务会把旧的取消（`cancel-in-progress: true`），保证站点状态永远对应最新的提交。

### build job：构建站点

{% raw %}
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - name: Setup Pages
        id: pages
        uses: actions/configure-pages@v6

      - name: Setup Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: 3.4
          bundler-cache: true

      - name: Build site
        run: bundle exec jekyll b -d "_site${{ steps.pages.outputs.base_path }}"
        env:
          JEKYLL_ENV: "production"

      - name: Test site
        run: bundle exec htmlproofer _site --disable-external

      - name: Upload site artifact
        uses: actions/upload-pages-artifact@v5
        with:
          path: "_site${{ steps.pages.outputs.base_path }}"
```
{% endraw %}

几个关键点：

- `fetch-depth: 0` 拉取完整 git 历史。Jekyll 的一些插件（比如计算文章最后修改时间）需要读 git 记录，浅克隆会拿不到。
- `bundler-cache: true` 自动缓存 `bundle install` 的结果，下次构建直接复用，省去装几十个 gem 的时间。
- `JEKYLL_ENV: "production"` 让主题启用只在生产环境才有的功能——本站的 GoatCounter 统计和 PWA 就只在 production 下注入。本地默认 development，所以看不到这些脚本，这是正常的。
- `htmlproofer` 是构建后的检查步骤，扫一遍生成的 HTML，抓出失效的内部链接。任何死链都会让这一步失败，避免把坏链部署上线。
- `upload-pages-artifact` 把 `_site` 打包成制品，交给后面的 deploy job。

### deploy job：部署

{% raw %}
```yaml
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```
{% endraw %}

`needs: build` 表示依赖 build job——只有 build 成功才会执行 deploy，并且能拿到 build 上传的制品。

`environment` 声明部署环境，`url` 引用部署步骤的输出，这样在 Actions 页和 PR 里能直接看到部署地址。

### 为什么要拆成两个 job

一个常见疑问：build 和 deploy 放在一个 job 里不也行吗？

拆开的好处：

- **职责清晰**：build 失败时 deploy 不会跑，日志里一眼看出是哪一步的问题
- **权限隔离**：可以给 build 和 deploy 配不同的权限和 environment 保护规则
- **制品可追溯**：制品单独上传，能在 Actions 页下载、检查

## 进阶话题

### 环境变量与 Secrets

不要在 workflow 里写死密码、token。用仓库的 Secrets（Settings → Secrets and variables → Actions）：

{% raw %}
```yaml
env:
  API_TOKEN: ${{ secrets.MY_API_TOKEN }}

steps:
  - name: 用 token 调接口
    run: curl -H "Authorization: Bearer $API_TOKEN" https://api.example.com
```

`${{ secrets.XXX }}` 在运行时替换，日志里会打码。
{% endraw %}

### 缓存

除了 `bundler-cache`，通用的缓存 action 是 `actions/cache`：

{% raw %}
```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
```
{% endraw %}

`key` 用 lock 文件的哈希，依赖不变就命中缓存，变了才重新下载。

### 矩阵构建

一份配置跑多个版本/平台：

{% raw %}
```yaml
strategy:
  matrix:
    node: [18, 20, 22]
    os: [ubuntu-latest, macos-latest]
runs-on: ${{ matrix.os }}
steps:
  - uses: actions/setup-node@v4
    with:
      node-version: ${{ matrix.node }}
```
{% endraw %}

GitHub 会自动展开成 3×2=6 个 job 并行跑。

### 条件执行

```yaml
steps:
  - name: 只在 main 分支发版
    if: github.ref == 'refs/heads/main'
    run: echo "release"
```

## 踩坑与最佳实践

**锁定 action 版本**。`uses: actions/checkout@v7` 里的 `@v7` 是大版本标签，可能因上游更新导致行为变化。追求绝对稳定可以锁到完整 commit SHA，代价是要手动更新。

**注意 action 的版本兼容**。本站的 Chirpy 主题要求较新的 Ruby，而老版本的主题对 Ruby 版本有限制。遇到 `Could not find compatible versions` 这类错误，先看主题的 Ruby 要求和 workflow 里的 `ruby-version` 是否匹配。

**改 `Gemfile` 记得同步 lock 文件**。只改 `Gemfile` 不提交 `Gemfile.lock`，CI 拉到的依赖版本会和本地不一致，构建可能失败。本站把 `Gemfile.lock` 提交进仓库就是为了避免这个问题。

**调试技巧**：

- 在 Actions 页点开某次运行，每个 step 的日志都能展开看
- 临时加 `run: env` 打印环境变量（注意别打印 secret）
- 本地复现：装好相同版本的 Ruby/Node 后跑一遍 workflow 里的命令

**安全**：

- 给 workflow 最小权限，别用默认的 `permissions: write-all`
- 第三方 action 会拿到你的代码和 token，尽量用官方或可信来源
- PR 触发的 workflow 要小心 `pull_request_target`，它有写权限

## 小结

GitHub Actions 的核心就三件事：**什么时候触发**（`on`）、**做什么**（jobs/steps）、**在哪做**（runs-on）。把这三件事想清楚，大部分 workflow 都写不出来。

本站的部署 workflow 是一个典型的"构建 + 部署"两阶段模式：build 负责生成和校验产物，deploy 负责上线，中间用制品传递。这个模式可以套用到几乎所有静态站点部署场景。

想深入的话，从这几个地方入手：

- [GitHub Actions 官方文档](https://docs.github.com/actions)
- [Workflow 语法参考](https://docs.github.com/actions/reference/workflows-and-actions/workflow-syntax)
- [Actions Marketplace](https://github.com/marketplace/actions)——找现成的 action
- 本站的 `.github/workflows/pages-deploy.yml`——一份能跑的真实配置

> 最好的学习方式是拿一个真实的 workflow 读一遍，然后照着改。本站的部署配置就是现成的素材。
