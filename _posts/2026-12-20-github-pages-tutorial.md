---
title: GitHub Pages 入门与实战
date: 2026-12-20 11:15:00 +0800
categories: [技术教程]
tags: [GitHub, GitHub Pages, 静态站点]
---

前面两篇教程分别讲了 GitHub Actions 和 Jekyll，这篇把它们串起来——讲 GitHub Pages，也就是这两个工具最终服务的目标：把站点发布到网上。

GitHub Pages 是 GitHub 自带的免费静态站点托管。放几个文件进仓库，开启一个开关，就能得到一个 `https://用户名.github.io` 的网址。博客、文档、作品集都能用，不用买服务器、不用备案。

## GitHub Pages 是什么

本质上，GitHub Pages 就是一台**免费的静态文件服务器**。它读取你仓库里的 HTML、CSS、JS 文件，通过 `github.io` 域名对外提供访问。

它和传统主机的区别：

| | GitHub Pages | 传统主机 |
| --- | --- | --- |
| 费用 | 免费 | 按配置收费 |
| 服务器维护 | 无需 | 需要打补丁、监控 |
| 后端语言 | 不支持 | 支持 PHP/Node 等 |
| 数据库 | 不支持 | 支持 |
| 部署方式 | push 代码 | FTP / 控制台 |
| HTTPS | 自动免费证书 | 需配置 |

因为只支持静态内容，Pages 特别适合博客、文档、作品集这类"内容固定、访问量大"的场景。本站就是一个典型例子。

三种页面来源：

1. **用户/组织主页仓库** — 特殊命名的仓库，内容从根路径 `/` 提供
2. **项目仓库** — 每个项目可以有自己的 Pages，内容在子路径下
3. **组织主页** — 代表整个组织的门面

下面每种都给一个完整实战。

## 三种站点类型实战

### 类型一：用户主页仓库

这是最常用的一类。仓库名必须是 `用户名.github.io`，比如本站的 `gougou1993.github.io`。

**实战步骤：**

1. 在 GitHub 新建一个仓库，名字严格填 `你的用户名.github.io`（其他名字都不行）
2. 克隆到本地，新建一个 `index.html`：

```html
<!DOCTYPE html>
<html>
  <head><meta charset="utf-8"><title>我的主页</title></head>
  <body><h1>你好，这是我的 GitHub Pages</h1></body>
</html>
```

3. 提交并推送：

```bash
git add index.html
git commit -m "add homepage"
git push
```

4. 打开仓库 → Settings → Pages → Build and deployment → Source 选 **GitHub Actions**（或"Deploy from a branch"选 main），保存
5. 访问 `https://你的用户名.github.io`

**关键注意点：**

- 一个用户只能有一个 `用户名.github.io` 仓库
- 内容从**根路径** `/` 提供，所以资源引用用 `/style.css` 这种绝对路径
- 本站就是这类，配置里 `url: "https://gougou1993.github.io"`、`baseurl: ""`——`baseurl` 必须留空

> 如果 `baseurl` 填了仓库名，用户主页的静态资源路径会全部错乱，页面变成纯文本。这是最常见的坑。

### 类型二：项目仓库

项目仓库也能开 Pages，用来放项目文档、Demo 或作品展示。和主页仓库的区别是：内容在**子路径**下，URL 是 `https://用户名.github.io/仓库名/`。

**实战步骤：**

1. 新建仓库，名字随意，比如 `my-project`
2. 在仓库里建一个 `docs` 文件夹，放入 `index.html`：

```html
<!DOCTYPE html>
<html>
  <head><meta charset="utf-8"><title>我的项目</title></head>
  <body><h1>项目文档</h1></body>
</html>
```

3. 提交推送后，Settings → Pages → Source 选 **Deploy from a branch** → 分支选 `main`、文件夹选 `/docs` → 保存
4. 访问 `https://你的用户名.github.io/my-project/`

**关键注意点：**

- 项目页的 `baseurl` 必须填 `/my-project/`，否则 CSS/JS 路径会指向主页仓库，资源 404
- 除了 `/docs`，还可以选 `gh-pages` 分支作为源——很多工具（如 `ghp-import`）会自动把构建产物推到这个分支
- 也可以用 GitHub Actions 部署（本站的方式），这时路径由 `configure-pages` action 自动处理

> 用 Jekyll 的项目页最容易踩 `baseurl` 的坑：本地开发时 `baseurl` 为空看起来正常，部署到子路径就全乱了。本地测试时设成和线上一致能提前发现问题。

### 类型三：组织主页仓库

组织主页代表整个组织，比如公司或开源社区的门面。它和用户主页的规则几乎一样，只是归属不同。

**实战步骤：**

1. 先创建一个组织：头像 → Your organizations → New organization
2. 在组织下新建仓库，名字必须是 `组织名.github.io`
3. 放入首页内容（同类型一），提交推送
4. Settings → Pages → 选 Source
5. 访问 `https://组织名.github.io`

**关键注意点：**

- 需要组织的管理员权限才能创建仓库和开启 Pages
- 组织主页可以展示组织下的所有项目，适合做导航页
- 组织成员可以协作维护，通过团队的写权限控制谁能改
- URL 规则和用户主页相同，内容从根路径 `/` 提供，`baseurl` 留空

> 组织主页和用户主页可以在同一个账号体系下共存——个人有一个 `用户名.github.io`，组织有一个 `组织名.github.io`，互不冲突。

三种类型对比：

| 类型 | 仓库名 | URL | baseurl |
| --- | --- | --- | --- |
| 用户主页 | `username.github.io` | `username.github.io` | 空 |
| 项目仓库 | 任意 | `username.github.io/repo` | `/repo/` |
| 组织主页 | `org.github.io` | `org.github.io` | 空 |

## 三种部署方式

选定站点类型后，还要决定"怎么把内容发布上去"。Pages 支持三种方式：

### 方式一：从分支直接部署

最简单。在 Settings → Pages 选一个分支和文件夹，Pages 会自动构建（如果是 Jekyll）并发布。改完代码 push 就自动更新。

适合：纯静态文件、或用标准 Jekyll 且不需要额外插件的站点。

### 方式二：GitHub Actions 部署

自己写一个 workflow，构建完用 `actions/upload-pages-artifact` 上传制品，再用 `actions/deploy-pages` 部署。**本站用的就是这种方式。**

适合：需要自定义构建流程、用非标准插件、或需要构建前做检查（本站的 htmlproofer）的站点。

本站的 workflow 关键片段：

{% raw %}
```yaml
permissions:
  pages: write
  id-token: write

jobs:
  build:
    steps:
      - uses: actions/configure-pages@v6
      - uses: actions/upload-pages-artifact@v5
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/deploy-pages@v5
```
{% endraw %}

`configure-pages` 会自动算好 `base_path`，构建时把它拼进输出路径——这样项目页和主页仓库都能用同一套配置。

### 方式三：纯静态文件直接推送

不用 Jekyll，直接把构建好的 HTML 推到仓库（或 `gh-pages` 分支）。适合用 Hugo、Hexo、VitePress 等其他生成器——先在 locally 构建好，再把产物推上去。

### 三种方式对比

| 方式 | 复杂度 | 灵活性 | 适合场景 |
| --- | --- | --- | --- |
| 分支直接部署 | 最低 | 低 | 纯静态、标准 Jekyll |
| GitHub Actions | 中 | 高 | 自定义构建、加检查步骤 |
| 静态文件推送 | 低 | 中 | 非 Jekyll 生成器 |

本站选 Actions，是因为 Chirpy 主题需要 `jekyll-seo-tag`、`jekyll-sitemap` 等插件，还要跑 htmlproofer 检查链接——内置构建满足不了这些需求。

## 实战：本站的 Pages 配置拆解

本站是一个用户主页仓库 + Actions 部署的组合。把关键配置拆开看：

### 仓库与域名

- 仓库名：`gougou1993.github.io`（用户主页仓库，固定格式）
- 访问地址：`https://gougou1993.github.io`
- 配置：`url: "https://gougou1993.github.io"`、`baseurl: ""`

`url` 告诉 Jekyll 站点的完整地址，SEO 标签和 RSS 都用得到；`baseurl` 是子路径，用户主页留空。

### .nojekyll 文件

仓库根目录有个空的 `.nojekyll` 文件。它的作用是告诉 GitHub"不要用内置 Jekyll 处理这个仓库"——当用 Actions 自己构建时，这个文件能避免 Pages 再做一次多余的处理。

### 部署 workflow

本站的 `.github/workflows/pages-deploy.yml` 做了这些事：

1. `configure-pages` 计算站点路径
2. `setup-ruby` 配 Ruby 3.4 并启用依赖缓存
3. `jekyll build` 生成站点，`JEKYLL_ENV=production` 让主题启用生产环境功能
4. `htmlproofer` 检查内部链接
5. `upload-pages-artifact` 上传构建产物
6. `deploy-pages` 部署，`environment.url` 输出最终访问地址

这套流程每次 push 到 `main` 自动跑，也可以手动触发。

## 常用功能

### 自定义域名

不用 `github.io` 子域名，用自己的域名（如 `example.com`）：

1. 在仓库根目录建 `CNAME` 文件，内容是域名（如 `example.com`）
2. 在域名服务商处加一条 CNAME 记录，指向 `用户名.github.io`
3. Settings → Pages → Custom domain 填域名

本站目前没用自定义域名，用的是默认的 `github.io` 地址。

### HTTPS

Pages 自动为所有站点提供免费 HTTPS 证书，开启后强制跳转。在 Settings → Pages 里勾 **Enforce HTTPS** 即可。自定义域名的证书由 Let's Encrypt 自动签发和续期，不用管。

### 自定义 404 页面

在仓库根目录放一个 `404.html`，Pages 会自动把它作为 404 页面。本站的 Chirpy 主题自带这个模板。

### 缓存与 CDN

Pages 的响应带 CDN 缓存，更新后可能要等几分钟才生效。浏览器也可能缓存旧版本，强制刷新（Cmd/Ctrl+Shift+R）能看到最新内容。

## 踩坑与最佳实践

**`baseurl` 配错**。这是 Pages 部署最经典的问题：用户主页填了仓库名、项目页忘了填，都会导致资源 404。记住规则：用户主页留空，项目页填 `/仓库名/`。

**构建失败**。看 Actions 页的日志，从第一个红色错误开始排查。常见原因：YAML 语法错误、依赖版本不匹配、Markdown 文件的 front matter 格式不对。

**`Gemfile.lock` 不同步**。只改 `Gemfile` 不提交 lock 文件，CI 拉到的依赖版本会和本地不一致。本站把 lock 文件提交进仓库，还加了 Linux 平台支持。

**部署延迟**。push 后 Actions 要跑几十秒到几分钟，加上 CDN 刷新，站点更新不是即时的。别刚 push 就刷新看效果。

**构建次数限制**。Pages 每小时有构建次数上限，频繁 push 可能触发限制。可以用 `paths-ignore` 跳过无关文件的构建——本站的 workflow 就忽略了 `README.md`、`LICENSE` 等。

## 小结

GitHub Pages 的核心就三件事：**选对站点类型**（决定 URL 和 `baseurl`）、**选对部署方式**（决定 workflow 怎么写）、**配好域名和 HTTPS**（决定怎么访问）。

本站的组合是：用户主页仓库 + Actions 部署 + 默认域名。这套组合适合大多数个人技术博客，也是 GitHub Pages 最典型的用法。

想深入的话，从这几个地方入手：

- [GitHub Pages 官方文档](https://docs.github.com/pages)
- [配置自定义域名](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site)
- [GitHub Actions 部署 Pages 指南](https://docs.github.com/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow)
- 本站的 `.github/workflows/pages-deploy.yml` 和 `_config.yml`——一份能跑的真实配置

> 最好的学习方式还是找三种类型各建一个测试仓库，亲手走一遍。尤其注意 `baseurl` 的差别——这个坑踩过一次就记住了。
