# Jekyll + Chirpy 个人主页与技术博客 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 `gougou1993.github.io` 仓库搭建基于 Chirpy 的「个人主页 + 技术博客」站点，本地可预览，push 到 `main` 后由 GitHub Actions 自动部署到 GitHub Pages。

**Architecture:** 从 `cotes2020/chirpy-starter` 复制官方关键文件到现有仓库，通过 RubyGems 安装 `jekyll-theme-chirpy ~> 7.6`；用 `_config.yml` 配置站点身份与中文语言，`_tabs/about.md` 提供个人主页，`_posts` 提供博客内容；GitHub Actions workflow 负责 build → htmlproofer → deploy-pages。

**Tech Stack:** Jekyll 4.4, `jekyll-theme-chirpy ~> 7.6`, Ruby 3.4, Bundler 4.1, GitHub Actions, GitHub Pages

---

## File Structure

| 文件 | 职责 |
|---|---|
| `Gemfile` | 声明 `jekyll-theme-chirpy ~> 7.6` 与 `html-proofer` |
| `Gemfile.lock` | 锁定依赖版本，保证本地与 CI 一致（Task 5 生成） |
| `_config.yml` | 站点身份、语言、时区、URL、评论/PWA 等开关 |
| `index.html` | 博客首页（文章列表），`layout: home` |
| `_tabs/about.md` | 个人主页 / About 页 |
| `_tabs/archives.md`, `categories.md`, `tags.md` | 归档、分类、标签页 |
| `_plugins/posts-lastmod-hook.rb` | 文章最后修改时间钩子 |
| `assets/` |  Chirpy 静态资源目录 |
| `_posts/2026-12-19-hello-world.md` | 示例文章，验证构建链路 |
| `.github/workflows/pages-deploy.yml` | 构建并部署到 GitHub Pages |
| `.nojekyll` | 禁用 Pages 内置 Jekyll 处理 |
| `.gitignore` | 忽略缓存与构建产物；Task 5 移除对 `Gemfile.lock` 的忽略 |
| `README.md` | 改写为项目说明 + 本地开发 + 待替换清单 |
| `LICENSE` | 沿用 starter 的 MIT 许可 |

不复制 `.gitmodules`，不启用 `assets/lib` 子模块（默认走 CDN）。

---

### Task 1: 引入 Chirpy starter 关键文件

**Files:**
- Create: `Gemfile`, `_config.yml`, `index.html`, `.gitignore`, `.nojekyll`, `LICENSE`, `_plugins/`, `_tabs/`, `assets/`, `.github/workflows/pages-deploy.yml`

- [ ] **Step 1: 克隆 starter 到临时目录（不带子模块）**

```bash
CHIRPY_TMP="$(mktemp -d)" && git clone --depth 1 https://github.com/cotes2020/chirpy-starter.git "$CHIRPY_TMP/chirpy-starter" && echo "$CHIRPY_TMP/chirpy-starter"
```

Expected: 输出临时路径，例如 `/var/folders/.../chirpy-starter`；无 `fatal:` 错误。

- [ ] **Step 2: 复制关键文件到仓库**

沿用上一步的 `CHIRPY_TMP`（同一 shell 会话）：

```bash
cd /Users/zhongrushu/GitHub/gougou1993.github.io
cp "$CHIRPY_TMP/chirpy-starter/Gemfile" .
cp "$CHIRPY_TMP/chirpy-starter/_config.yml" .
cp "$CHIRPY_TMP/chirpy-starter/index.html" .
cp "$CHIRPY_TMP/chirpy-starter/.gitignore" .
cp "$CHIRPY_TMP/chirpy-starter/.nojekyll" .
cp "$CHIRPY_TMP/chirpy-starter/LICENSE" .
cp -R "$CHIRPY_TMP/chirpy-starter/_plugins" .
cp -R "$CHIRPY_TMP/chirpy-starter/_tabs" .
cp -R "$CHIRPY_TMP/chirpy-starter/assets" .
mkdir -p .github/workflows
cp "$CHIRPY_TMP/chirpy-starter/.github/workflows/pages-deploy.yml" .github/workflows/
```

注意：不要复制 `.gitmodules`；不要把 `assets/lib` 当作 git 子模块初始化。

- [ ] **Step 3: 核对文件已就位**

```bash
find . -path ./.git -prune -o -type f -print | sort
```

Expected: 能看到 `Gemfile`、`_config.yml`、`index.html`、`.gitignore`、`.nojekyll`、`LICENSE`、`_plugins/posts-lastmod-hook.rb`、`_tabs/*.md`、`assets/` 下文件、`.github/workflows/pages-deploy.yml`，以及原有 `README.md` 和 `docs/` 下的设计与计划文档。

- [ ] **Step 4: 提交**

```bash
git add -- Gemfile _config.yml index.html .gitignore .nojekyll LICENSE _plugins _tabs assets .github/workflows/pages-deploy.yml
git commit -m "feat: import Chirpy starter files"
```

Expected: `1` 个 commit，工作区干净（`docs/` 已有提交）。

---

### Task 2: 配置 `_config.yml`

**Files:**
- Modify: `_config.yml`

- [ ] **Step 1: 设置语言与时区**

用 edit 工具做如下替换：

```yaml
# 旧
lang: en
# 新
lang: zh-CN
```

```yaml
# 旧
timezone:
# 新
timezone: Asia/Shanghai
```

- [ ] **Step 2: 设置站点身份**

```yaml
# 旧
title: Chirpy # the main title
tagline: A text-focused Jekyll theme # it will display as the subtitle
description: >- # used by seo meta and the atom feed
  A minimal, responsive and feature-rich Jekyll theme for technical writing.
# 新
title: gougou1993 # the main title
tagline: 代码与生活 # 首页副标题
description: >- # used by seo meta and the atom feed
  gougou1993 的个人主页与技术博客，记录代码、工具与生活。
```

- [ ] **Step 3: 设置 URL 与 GitHub 用户名（用户主页仓库 baseurl 必须留空）**

```yaml
# 旧
url: ""
# 新
url: "https://gougou1993.github.io"
```

```yaml
# 旧
github:
  username: github_username # change to your GitHub username

twitter:
  username: twitter_username # change to your Twitter username
# 新
github:
  username: gougou1993

twitter:
  username: # 可选：填入 Twitter/X 用户名
```

- [ ] **Step 4: 设置个人信息（占位值，交付时列入待替换清单）**

```yaml
# 旧
social:
  # Change to your full name.
  # It will be displayed as the default author of the posts and the copyright owner in the Footer
  name: your_full_name
  email: example@domain.com # change to your email address
  fediverse_handle: # fill in your fediverse handle. E.g. "@username@domain.com"
  links:
    # The first element serves as the copyright owner's link
    - https://twitter.com/username # change to your Twitter homepage
    - https://github.com/username # change to your GitHub homepage
    # Uncomment below to add more social links
    # - https://www.facebook.com/username
    # - https://www.linkedin.com/in/username
# 新
social:
  # Change to your full name.
  # It will be displayed as the default author of the posts and the copyright owner in the Footer
  name: gougou1993 # TODO: 换成你的姓名
  email: # TODO: 换成你的邮箱；留空则页脚不显示
  fediverse_handle:
  links:
    # The first element serves as the copyright owner's link
    - https://github.com/gougou1993 # 首个链接是版权所有者链接
    # - https://twitter.com/your_handle # TODO: 需要时取消注释并替换
```

- [ ] **Step 5: 设置头像占位（不指向不存在的文件，避免 htmlproofer 内部链接报错）**

```yaml
# 旧
avatar:
# 新
avatar: # TODO: 填入头像路径，例如 /assets/img/avatar.jpg
```

- [ ] **Step 6: 确认本期不启用的开关保持默认**

`baseurl: ""`、`theme_mode:`（留空）、`comments.provider:`（留空）、`analytics` 各 ID（留空）、`pwa.enabled: true` 均沿用 starter 原值，不做改动。

- [ ] **Step 7: 本地构建验证配置无语法错误**

```bash
bundle exec jekyll build --trace
```

Expected: 此时 `Gemfile.lock` 尚未生成、依赖未安装，若报 `Could not find gem 'jekyll-theme-chirpy'` 属预期；本步骤只确认 YAML 解析不报错即可。若出现 `Psych::SyntaxError` 或 `YAML Exception`，回到对应步骤修正缩进。

- [ ] **Step 8: 提交**

```bash
git add -- _config.yml
git commit -m "config: personalize Chirpy site settings"
```

---

### Task 3: 写个人主页与示例文章

**Files:**
- Modify: `_tabs/about.md`
- Create: `_posts/2026-12-19-hello-world.md`

- [ ] **Step 1: 重写 About 页**

将 `_tabs/about.md` 全文替换为：

```markdown
---
icon: fas fa-info-circle
order: 4
---

## 关于我

你好，我是 gougou1993。这里记录我在编程、工具与日常中的思考和笔记。

> 这一段是占位内容，请替换成你自己的介绍。
{: .prompt-tip }

## 我在做什么

- 写代码，做点小工具
- 记录踩坑与解决方案
- 折腾这个站点本身

## 项目

- [gougou1993.github.io](https://github.com/gougou1993/gougou1993.github.io) — 本站源码

## 联系

- GitHub: [@gougou1993](https://github.com/gougou1993)
```

- [ ] **Step 2: 创建示例文章**

创建 `_posts/2026-12-19-hello-world.md`，全文如下：

```markdown
---
title: 你好，世界
date: 2026-12-19 13:44:28 +0800
categories: [随笔]
tags: [Jekyll, GitHub Pages]
---

这是本站的第一篇文章，用来验证 Jekyll + Chirpy + GitHub Actions 的构建链路是否正常。

## 接下来

- 在 `_posts/` 里用 Markdown 写新文章
- 文件名格式 `YYYY-MM-DD-标题.md`
- push 到 `main` 后，GitHub Actions 会自动构建并部署

> 这是一篇示例文章，确认链路后可删除。
{: .prompt-tip }
```

- [ ] **Step 3: 提交**

```bash
mkdir -p _posts
git add -- _tabs/about.md _posts/2026-12-19-hello-world.md
git commit -m "content: add about page and first sample post"
```

---

### Task 4: 改写 README

**Files:**
- Modify: `README.md`

- [ ] **Step 1: 用以下内容完整替换 `README.md`**

````markdown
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
````

- [ ] **Step 2: 提交**

```bash
git add -- README.md
git commit -m "docs: rewrite README with local dev and handoff notes"
```

---

### Task 5: 安装依赖、生成 Gemfile.lock 并验证构建

**Files:**
- Modify: `.gitignore`
- Create: `Gemfile.lock`（由 Bundler 生成）
- Create: `.bundle/config`（由 Bundler 生成，已被 `.gitignore` 忽略）

- [ ] **Step 1: 让 `.gitignore` 不再忽略 `Gemfile.lock`**

用 edit 工具替换：

```gitignore
# 旧
# Bundler cache
.bundle
vendor
Gemfile.lock
# 新
# Bundler cache
.bundle
vendor
# Gemfile.lock is committed for reproducible builds
```

- [ ] **Step 2: 规避沙箱下 Bundler home 不可写**

```bash
cd /Users/zhongrushu/GitHub/gougou1993.github.io
bundle config set --local path vendor/bundle
```

Expected: 无报错；生成被忽略的 `.bundle/config`。

- [ ] **Step 3: 安装依赖**

```bash
bundle install
```

Expected: 解析并安装 `jekyll-theme-chirpy (~> 7.6)`、`html-proofer (~> 5.0)` 等；生成 `Gemfile.lock`。若报网络错误，检查网络后重试一次。

- [ ] **Step 4: 让 lock 文件包含 CI 平台**

```bash
bundle lock --add-platform x86_64-linux
```

Expected: `Gemfile.lock` 的 `PLATFORMS` 段同时包含 `x86_64-darwin-...` 与 `x86_64-linux`。

- [ ] **Step 5: 构建站点**

```bash
bundle exec jekyll build
```

Expected: 输出 `Generating...` 与 `done in X seconds`，无 ERROR；生成 `_site/` 目录。

- [ ] **Step 6: 验证关键产物存在**

```bash
test -f _site/index.html && echo "index OK"
test -f _site/about/index.html && echo "about OK"
test -d _site/posts && find _site/posts -name index.html -print
```

Expected: `index OK`、`about OK`，并至少打印一个 `_site/posts/.../index.html`。

- [ ] **Step 7: 用 htmlproofer 检查内部链接**

```bash
bundle exec htmlproofer _site --disable-external --ignore-urls "/^http:\/\/127\.0\.0\.1/,/^http:\/\/0\.0\.0\.0/,/^http:\/\/localhost/"
```

Expected: 无 failure。若报内部链接 404，按报错路径回去修正对应 Markdown 链接或 `_config.yml` 的 `avatar`。

- [ ] **Step 8: 提交锁文件与 gitignore 改动**

```bash
git add -- .gitignore Gemfile.lock
git commit -m "chore: lock dependencies for reproducible builds"
```

Expected: `_site/`、`vendor/`、`.bundle/` 均未被提交（已被 `.gitignore` 忽略）。

---

### Task 6: 交付校验与手动步骤

**Files:** 无新增或修改，仅校验与交付说明。

- [ ] **Step 1: 校验部署 workflow 内容**

```bash
grep -E "jekyll b|upload-pages-artifact|deploy-pages|ruby-version|workflow_dispatch" .github/workflows/pages-deploy.yml
```

Expected: 能匹配到 `ruby-version: 3.4`、`bundle exec jekyll b`、`actions/upload-pages-artifact`、`actions/deploy-pages`、`workflow_dispatch`。

- [ ] **Step 2: 校验工作区干净、提交齐备**

```bash
git status -sb
git log --oneline -6
```

Expected: 状态显示 `## main...origin/main [ahead N]`，无未提交文件；日志包含设计文档、5 个功能/配置 commit。

- [ ] **Step 3: 交付给用户的手动步骤（在回复中列出，不要代执行）**

1. `git push origin main`
2. GitHub 仓库 → Settings → Pages → Build and deployment → Source 选 **GitHub Actions**
3. 在 Actions 页确认 "Build and Deploy" 运行成功
4. 替换 `_config.yml` 与 `_tabs/about.md` 中标记为 `TODO` / 占位的个人信息
5. 删除或改写 `_posts/2026-12-19-hello-world.md`

---

## Self-Review

- **Spec coverage:** 主题 gem 与 starter 引入 → Task 1；语言/时区/URL/baseurl/身份 → Task 2；首页名片与 About → Task 2/3；博客 `_posts` 与 permalink/paginate → Task 1（defaults 随 starter）+ Task 3；theme_mode/PWA 保持默认 → Task 2 Step 6；评论/统计/域名不启用 → Task 2 Step 6 + Task 4；部署 workflow → Task 1 + Task 6 Step 1；Gemfile.lock → Task 5；占位信息与交付清单 → Task 2/3/4；用户手动 push 与 Pages 设置 → Task 6 Step 3。无遗漏。
- **Placeholder scan:** 计划步骤均含完整命令或完整文件内容；`_config.yml` / `about.md` 中的 `TODO` 是故意交付给用户的占位内容，不是计划占位符。
- **Type consistency:** 文件名、路径、配置项名称在各任务中一致（`_tabs/about.md`、`_posts/2026-12-19-hello-world.md`、`Gemfile.lock`、`.github/workflows/pages-deploy.yml`）。
