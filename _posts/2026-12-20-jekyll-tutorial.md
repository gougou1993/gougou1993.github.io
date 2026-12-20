---
title: Jekyll 入门与实战
date: 2026-12-20 11:00:00 +0800
categories: [技术教程]
tags: [Jekyll, 静态站点, GitHub Pages]
---

写完 GitHub Actions 教程后，顺手把支撑这个博客的 Jekyll 也梳理一遍。Jekyll 是 GitHub Pages 的官方引擎，这个站点就是它生成的——没有数据库、没有后端，全靠一堆 Markdown 和配置文件。

这篇教程分两部分：前半讲清 Jekyll 的核心机制，后半带你逐项拆解本站的真实配置。看完你应该能读懂一个 Jekyll 站点，并动手改自己的。

## Jekyll 是什么

Jekyll 是一个**静态站点生成器**。它读取 Markdown、HTML 和 Liquid 模板，在构建时把它们渲染成一堆纯静态的 HTML 文件，丢到服务器上就能访问。

它和 WordPress 这类动态博客的根本区别：

| | Jekyll | WordPress |
| --- | --- | --- |
| 内容存储 | Markdown 文件 | 数据库 |
| 页面生成 | 构建时一次性生成 | 每次请求动态生成 |
| 服务器要求 | 任意静态托管（如 Pages） | PHP + 数据库 |
| 安全维护 | 几乎为零 | 需打补丁、防注入 |
| 适合场景 | 博客、文档、作品集 | 需要后台编辑的站点 |

对技术人来说，Jekyll 的杀手锏是：**内容就是纯文本，全在 git 里**。写文章 = 新建一个 `.md` 文件，版本管理、回滚、协作全都白送。

## 核心概念

理解 Jekyll，先记住它的工作流：

```
Markdown 文件 + 配置文件 + Liquid 模板
        ↓  jekyll build
   静态 HTML 文件
```

几个核心概念：

| 概念 | 是什么 |
| --- | --- |
| Front Matter | 文件顶部的 YAML 块，决定布局、标题、日期等元数据 |
| Liquid | Jekyll 用的模板语言，输出变量、循环、判断 |
| Layout | 页面骨架模板，文章和页面套用 |
| Include | 可复用的模板片段，如侧栏、页脚 |
| Collection | 一组自定义内容，如本站的 `_tabs` |
| Data File | `_data` 下的 YAML/JSON，供模板引用 |
| Plugin | 扩展功能，如生成 sitemap、归档 |

### Front Matter

任何文件只要顶部有 `---` 包裹的 YAML 块，Jekyll 就会处理它。没有的话就当普通静态文件原样复制。

一篇典型的文章：

```markdown
---
title: 我的第一篇文章
date: 2026-12-20 11:00:00 +0800
categories: [技术]
tags: [Jekyll, 入门]
---

正文从这里开始……
```

`title`、`date`、`categories`、`tags` 都是自定义变量，模板里能取到。Jekyll 还内置了 `layout`、`permalink`、`published` 等特殊变量。

## 从零开始

### 安装

Jekyll 是 Ruby 写的，先装 Ruby（建议 3.1+），然后：

```bash
gem install jekyll bundler
jekyll new myblog
cd myblog
bundle install
bundle exec jekyll serve
```

打开 `http://localhost:4000` 就能看到默认站点。

### 目录结构

一个典型 Jekyll 站点：

```text
myblog/
├── _config.yml      # 全局配置
├── _posts/          # 文章，文件名格式 YYYY-MM-DD-标题.md
├── _drafts/         # 草稿（不发布）
├── _layouts/        # 布局模板
├── _includes/       # 可复用片段
├── _data/           # 数据文件
├── _sass/           # Sass 源码
├── assets/          # 图片、CSS、JS
├── index.html       # 首页
└── Gemfile          # 依赖声明
```

> 本站的结构略有不同：没有 `_layouts` 和 `_includes`，因为主题 Chirpy 把这些放在 gem 里了。后面会讲。

## 实战：拆解本站配置

### Gemfile：主题即依赖

本站的 `Gemfile`：

```ruby
source "https://rubygems.org"

gem "jekyll-theme-chirpy", "~> 7.6"
gem "html-proofer", "~> 5.0", group: :test
```

主题以 gem 形式引入，好处是升级方便——`bundle update` 就能拉到新版主题。`~> 7.6` 表示锁定在 7.x 系列。

配合 `Gemfile.lock` 锁定所有依赖版本，保证本地和线上构建一致。这个项目把 lock 文件提交进了仓库，就是为了避免"本地能跑、CI 报错"。

### _config.yml：站点大脑

本站的关键配置：

```yaml
theme: jekyll-theme-chirpy
lang: zh-CN
timezone: Asia/Shanghai
title: gougou1993
tagline: 代码与生活
url: "https://gougou1993.github.io"
baseurl: ""
paginate: 10
```

几个要点：

- `lang: zh-CN` 让主题用中文界面（主题自带多语言包）
- `timezone` 影响文章时间的显示
- `url` 和 `baseurl` 决定站点地址。**用户主页仓库 `baseurl` 必须留空**，否则路径会错乱
- `paginate: 10` 首页每页显示 10 篇文章

配置里还有一段 `defaults`，给文章和页面统一设置布局：

{% raw %}
```yaml
defaults:
  - scope:
      type: posts
    values:
      layout: post
      permalink: /posts/:title/
  - scope:
      type: tabs
    values:
      layout: page
      permalink: /:title/
```
{% endraw %}

这表示：所有文章用 `post` 布局、固定链接是 `/posts/标题/`；所有 tab 用 `page` 布局、链接是 `/标题/`。不用每篇文章都重复写这些。

### _posts：文章

文章文件名必须是 `YYYY-MM-DD-标题.md`。本站的 `_posts/` 下现在有 6 篇，比如 `2026-12-20-jekyll-tutorial.md` 就是这篇。

Jekyll 会从文件名解析日期，嵌入 front matter 的 `date` 会覆盖它。文章列表默认按日期倒序排列。

### _tabs：集合页面

本站用 `_tabs` 集合做导航页——关于、归档、分类、标签：

```markdown
---
icon: fas fa-info-circle
order: 4
---

## 关于我

你好，我是 gougou1993……
```

配置里声明了这个集合：

```yaml
collections:
  tabs:
    output: true
    sort_by: order
```

`output: true` 让 Jekyll 把集合里的每个文件都输出成页面，`sort_by: order` 按 front matter 里的 `order` 排序。导航顺序就这么定了。

### _data：数据文件

`_data/` 下的 YAML 文件可以在模板里引用。本站有 `contact.yml` 和 `share.yml`，分别控制侧栏的联系方式图标和文章底部的分享按钮。

比如 `contact.yml`：

```yaml
- type: github
  icon: "fab fa-github"
- type: rss
  icon: "fas fa-rss"
```

改这个文件就能增删侧栏图标，不用碰模板代码——这就是数据文件的价值。

### index.html：首页

本站的首页出奇简单：

```html
---
layout: home
---
```

内容全靠 `layout: home` 这个布局模板生成。主题负责渲染文章列表、侧栏、搜索框，站点这边只声明"用哪个布局"。

### 为什么没有 _layouts 和 _includes

前面说过，本站没有这两个目录，因为主题把它们打包在 gem 里了。用 `bundle info --path jekyll-theme-chirpy` 能找到 gem 的安装路径，里面有完整的 `_layouts`、`_includes`、`_sass`。

这带来一个取舍：主题升级方便，但想深度定制模板就得把文件从 gem 里拷出来覆盖。Chirpy 的 starter 项目就是这么做的——把关键文件（`_config.yml`、`_plugins`、`_tabs`、`index.html`）放到站点里，其余留在 gem。

## Liquid 模板入门

Jekyll 用 Liquid 做模板。虽然本站没自定义模板，但理解它有助于看懂主题、排查问题。

### 变量输出

用双花括号输出变量：

{% raw %}
```liquid
站点标题：{{ site.title }}
文章标题：{{ page.title }}
```
{% endraw %}

`site` 是全局配置对象（`_config.yml` 的内容），`page` 是当前页面的变量。

### 标签与控制流

用百分号花括号包裹的标签做逻辑控制：

{% raw %}
```liquid
{% for post in site.posts %}
  <h2>{{ post.title }}</h2>
  <p>{{ post.date | date: "%Y-%m-%d" }}</p>
{% endfor %}
```
{% endraw %}

这段遍历所有文章，输出标题和格式化后的日期。

判断用 `if`：

{% raw %}
```liquid
{% if page.published %}
  <span>已发布</span>
{% else %}
  <span>草稿</span>
{% endif %}
```
{% endraw %}

### 过滤器

管道符 `|` 后面接过滤器，对变量做转换：

{% raw %}
```liquid
{{ post.date | date: "%Y-%m-%d" }}
{{ site.title | upcase }}
{{ page.content | strip_html | truncate: 100 }}
```
{% endraw %}

日期格式化、转大写、去 HTML 标签再截断——都是常用操作。

### raw 标签：一个真实的坑

这里有个坑，我写上一篇教程时亲踩过：如果在 Markdown 里直接写双花括号变量，Jekyll 构建时会把它当成真模板解析，结果代码里的变量被替换成空值，教程就显示错了。

解决办法是用 `raw` 标签包住要原样展示的内容——用 `raw` 开始、`endraw` 结束，中间的 Liquid 语法不会被解析。本篇教程里所有展示 Liquid 语法的代码块都用了 `raw` 保护，所以你能看到完整的示例代码。

> 同理，如果要在 Jekyll 站点里写 GitHub Actions 的表达式，也必须放进 `raw`，否则会被 Liquid 吃掉。上一篇 GitHub Actions 教程就是这么处理的。

## 常用功能

### 草稿

`_drafts/` 下的文章不会发布，文件名也不用带日期：

```bash
bundle exec jekyll serve --drafts   # 本地预览草稿
```

写好了再移到 `_posts/` 并加上日期前缀。

### 插件

Jekyll 通过 `plugins` 配置启用插件。本站用的主题已经内置了常用插件——sitemap、SEO、归档、分页、代码高亮等，不需要单独配。

想加插件就在 `Gemfile` 里加 gem，再在 `_config.yml` 的 `plugins` 里声明。

### 永久链接

permalink 决定文章的 URL。本站的配置是 `/posts/:title/`，所以 `2026-12-20-jekyll-tutorial.md` 的链接是 `/posts/jekyll-tutorial/`——注意 Jekyll 的 `:title` 会自动去掉文件名里的日期前缀。

### 分页

`paginate: 10` 配合首页的 `layout: home`，主题会自动生成分页。第二页、第三页的链接由主题处理，不用自己写。

## 踩坑与最佳实践

**提交 `Gemfile.lock`**。只改 `Gemfile` 不更新 lock 文件，CI 拉到的依赖版本会和本地不一致。本站的 lock 文件在仓库里，还额外加了 Linux 平台（`bundle lock --add-platform x86_64-linux`），保证 Actions 的 Ubuntu 环境能正确安装。

**本地和线上保持一致**。本地构建用 `JEKYLL_ENV=production bundle exec jekyll build` 能模拟线上环境——本站的统计脚本和 PWA 只在 production 下注入，本地默认 development 看不到。

**`baseurl` 要按仓库类型填**。用户主页仓库（`username.github.io`）留空；项目仓库要填成 `/仓库名/`，否则静态资源路径全错。

**小心 Liquid 与模板语法冲突**。写技术教程时，代码里的双花括号变量和百分号标签都要用 `raw` 包住。本站的 GitHub Actions 教程和这篇都踩过这个坑。

**改配置后记得本地构建验证**。跑一遍 `bundle exec jekyll build`，再用 `htmlproofer` 检查链接：

```bash
bundle exec htmlproofer _site --disable-external
```

死链、错误的资源路径都能抓出来，避免部署上线后才发现。

## 小结

Jekyll 的核心就一条线：**Markdown 写内容，YAML 配站点，Liquid 做模板，构建时生成静态 HTML**。本站把这套机制用到了极致——主题以 gem 引入，配置集中在 `_config.yml`，导航页用集合，数据用 `_data`，文章用 front matter 描述。

想深入的话，从这几个地方入手：

- [Jekyll 官方文档](https://jekyllrb.com/docs/)
- [Liquid 模板语言文档](https://shopify.github.io/liquid/)
- [Chirpy 主题文档](https://github.com/cotes2020/jekyll-theme-chirpy/wiki)
- 本站的 `_config.yml`、`Gemfile`、`_tabs/`——一份能跑的真实配置

> 最好的学习方式还是读一个真实站点的源码。本站的所有配置文件都在仓库里，改一改、构建看看效果，比看文档来得快。
