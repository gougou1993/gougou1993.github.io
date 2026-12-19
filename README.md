# gougou1993.github.io

个人主页 + 技术博客，基于 [Jekyll](https://jekyllrb.com/) 的 [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 主题，通过 GitHub Actions 构建并部署到 GitHub Pages。

站点地址：https://gougou1993.github.io

## 本地开发

需要 Ruby 3.1+（推荐 3.4）与 Bundler。

```bash
bundle install
bundle exec jekyll serve
```

浏览器打开 http://localhost:4000 。

如果 Bundler 提示 home 目录不可写：

```bash
bundle config set --local path vendor/bundle
bundle install
```

## 写文章

在 `_posts/` 下新建 `YYYY-MM-DD-标题.md`，带 front matter：

```markdown
---
title: 文章标题
date: 2026-12-19 13:44:28 +0800
categories: [分类]
tags: [标签1, 标签2]
---

正文……
```

## 待替换的个人信息

- `_config.yml`：`title`、`tagline`、`description`、`social.name`、`social.email`、`avatar`、`social.links`
- `_tabs/about.md`：自我介绍、项目、联系方式
- `_posts/2026-12-19-hello-world.md`：示例文章，确认链路后可删除

## 可选功能

- 评论：在 `_config.yml` 的 `comments.provider` 填 `giscus` 或 `utterances`，并按对应服务文档填写仓库信息
- 站点统计：在 `analytics` 下填对应服务的 ID
- 自定义域名：在仓库根目录加 `CNAME` 文件，内容为域名，并在 GitHub 仓库 Settings → Pages 中填写同一域名

## 部署

push 到 `main` 触发 `.github/workflows/pages-deploy.yml`。首次使用需在 GitHub 仓库 Settings → Pages → Build and deployment → Source 选择 **GitHub Actions**。
