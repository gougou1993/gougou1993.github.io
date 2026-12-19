# Jekyll + Chirpy 个人主页与技术博客 — 设计文档

日期：2026-12-19
仓库：`gougou1993/gougou1993.github.io`（用户主页仓库，域名 `https://gougou1993.github.io`）

## 意图与原因

用户有一个全新的 GitHub Pages 用户主页仓库（当前只有 `README.md`，`main` 分支，工作区干净）。目标是把这个空仓库变成一个「个人主页 + 技术博客」合体站点：首页作为名片展示自我介绍、社交链接与项目，文章用 Markdown 写在 `_posts`，通过 GitHub Actions 构建并自动部署到 GitHub Pages。

用户明确选择了 Chirpy 主题（方案 B），并明确了技术栈为 Jekyll + GitHub Actions + GitHub Pages。

## 目标 / 非目标 / 反目标

**目标**
- 站点能本地预览（`bundle exec jekyll serve`）并在 push 到 `main` 后由 Actions 自动构建上线。
- 首页具备个人名片属性：头像、姓名、简介、社交链接、About 页面。
- 博客具备基本能力：文章列表、标签、分类、归档、RSS、TOC、代码高亮、响应式、深浅色切换。
- 配置与依赖锁定，本地与线上构建结果一致。

**非目标**
- 评论系统、站点统计、自定义域名、CDN 自托管资源——本期不启用，但保留配置项方便以后开启。
- 不迁移任何历史内容（仓库本身为空）。
- 不做主题定制开发（不改 Chirpy 的 layout / CSS）。

**反目标**（即使技术上跑通也视为失败的情况）
- 用 GitHub Pages 内建的「直接读分支 Jekyll 构建」而不用 Actions——用户明确要 Actions 路径。
- 把 `baseurl` 设成仓库名——用户主页仓库必须留空，否则路径错乱。
- 引入需要服务端运行的功能（评论后端、数据库）——Pages 是纯静态托管。

## 约束

- 静态站点，无后端、无数据库。
- 用户主页仓库一个用户只有一个，内容从根路径 `/` 提供；`url` 填 `https://gougou1993.github.io`，`baseurl` 留空。
- Chirpy 当前版本 `~> 7.6`，要求 Ruby `~> 3.1`。本机 Ruby 3.4.13 / gem 3.6.9 / bundler 4.1.2 / jekyll 4.4.1 满足；starter 的 workflow 用 Ruby 3.4。
- Bundler 在本沙箱下提示 `/Users/zhongrushu` 不可写，会临时改用系统临时目录作为 home；本地构建时需要处理（例如 `bundle config set --local path vendor/bundle` 或设置 `BUNDLE_USER_HOME`）。
- 仓库 Pages 的 Source 必须在 GitHub 网页设置中改成 **GitHub Actions**（本工具无法代操作，需用户手动完成）。
- 推送到 `origin/main` 需要用户凭据；实现阶段先在本地提交。

## 方案对比

**主题层面**（已在对话中确认）

| 方案 | 要点 | 取舍 |
|---|---|---|
| A. Minima | Jekyll 默认主题，极简、博客优先 | 依赖最少最稳，但「个人主页」观感需自己改 layout，样式朴素 |
| B. Chirpy | 现代博客主题，自带简介侧栏、项目、标签/分类、搜索、深色模式 | 开箱即「主页+博客」完整形态；配置项多、需按约定填内容 |
| C. 自建 | 手写 layout / CSS | 完全可控，但工作量最大 |

选定 **B**。决定性理由：走 Actions 自己构建，不受 GitHub Pages 内置插件白名单限制，Chirpy 所需插件都能用；且其形态正好匹配「个人主页 + 技术博客」。

**引入方式层面**

| 方案 | 要点 | 取舍 |
|---|---|---|
| B1. 从 `chirpy-starter` 复制关键文件到现有仓库 | 拿到 `_config.yml`、`_plugins`、`_tabs`、`index.html`、CD workflow 等 | 保留现有仓库与历史，文件来源官方、开箱即用；需手动同步以后主题升级 |
| B2. 在现有仓库 `jekyll new` + 装 gem + 手工补关键文件 | 更「原生」 | 步骤多、易漏文件，对空仓库无收益 |

选定 **B1**：仓库已存在且命名正确，复制 starter 文件最省事、最不易出错。

## 已决定的实现方式

- **主题**：`jekyll-theme-chirpy ~> 7.6`，通过 RubyGems 安装，`theme: jekyll-theme-chirpy`。
- **引入**：从 `cotes2020/chirpy-starter` 复制关键文件覆盖到现有仓库，不新建仓库、不启用 `assets/lib` 子模块（默认走 CDN，不需要自托管资源）。
- **语言/时区**：`lang: zh-CN`（主题提供 `zh-CN.yml`），`timezone: Asia/Shanghai`。
- **站点信息**：`url: https://gougou1993.github.io`，`baseurl: ""`；`github.username: gougou1993`。
- **首页即名片**：侧栏头像 + 姓名 + 简介 + 社交链接；`_tabs/about.md` 作为 About 页，项目链接放这里；`index.html` 作为文章列表首页。
- **博客**：`_posts/` 放文章，permalink `/posts/:title/`；`paginate: 10`；标签/分类/归档页由 starter 的 `_tabs` 提供；TOC 开启。
- **外观**：`theme_mode` 留空（跟随系统，侧栏可切换）；PWA 开启（starter 默认）。
- **评论 / 统计 / 自定义域名**：本期不启用，配置项留空，并在 README 注明开启方式。
- **部署**：复制 starter 的 `.github/workflows/pages-deploy.yml`（push 到 `main` 触发；`ruby/setup-ruby` 3.4 + bundler-cache；`bundle exec jekyll build`；`htmlproofer` 检查；`upload-pages-artifact` + `deploy-pages`）。保留 `workflow_dispatch` 以便手动触发。
- **依赖锁定**：提交 `Gemfile.lock`，保证本地与 Actions 一致。

## 留给实现者的细节

1. 从 starter 复制：`Gemfile`、`_config.yml`、`index.html`、`_plugins/`、`_tabs/`、`assets/`、`.nojekyll`、`.gitignore`、`.github/workflows/pages-deploy.yml`。改写现有 `README.md` 为项目说明+本地开发说明。不复制 `.gitmodules`（不启用子模块）。
2. 按上节修改 `_config.yml` 各项；个人信息（姓名、邮箱、简介、社交链接、头像）先用明确标记的占位值，并在交付时列出待用户替换的清单。
3. 写 `_tabs/about.md`（自我介绍 + 项目列表占位）和一篇示例文章到 `_posts/`，用于验证构建链路。
4. 本地 `bundle install` 生成 `Gemfile.lock`，再 `bundle exec jekyll build` / `serve` 验证无报错；若 Bundler home 不可写，用 `bundle config set --local path vendor/bundle` 规避。
5. 本地提交改动。推送到远端和「Pages Source = GitHub Actions」设置由用户在 GitHub 网页完成，交付时给出明确步骤。
6. 不在本期写评论/统计/域名的实际配置，只在 README 记录开启入口。
