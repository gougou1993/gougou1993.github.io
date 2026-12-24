---
title: 验证、检查与调试
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 校验, 调试]
---

这是「HTML 教程系列」卷四第 3 篇。HTML 容错性很强：标签不闭合、嵌套错了，浏览器也会"猜着修"。但这正是问题所在——**页面看着正常，DOM 却和源码不一致**。校验与检查能及早发现这些隐藏问题。

## HTML 校验器

[W3C Nu HTML Checker](https://validator.w3.org/nu/) 可粘贴代码、传 URL 或上传文件，检查：

- 标签是否正确闭合与嵌套
- 属性与元素是否合法
- 重复 `id`、缺失 `alt`、错误 `role`
- `lang`、charset、viewport 等基础项

常见错误示例：

```html
<p>段落里塞了 <div>块级元素</div></p>   <!-- p 不能包含 div，浏览器会自动闭合 p -->
<div id="x"></div><div id="x"></div>    <!-- id 重复 -->
<img src="a.png">                       <!-- 缺 alt -->
```

**浏览器会默默纠正，校验器会明确报错**。把它接进开发流程（编辑器插件或 CI），比上线后排查省事。

## DevTools Elements 面板

浏览器开发者工具里最有用的几个用法：

| 操作 | 用途 |
| --- | --- |
| 选中元素看 DOM 树 | 对照源码，检查浏览器实际怎么解析 |
| 查看计算样式 | 追某条样式来自哪个 CSS 规则 |
| 检查盒模型 | 看 content/padding/border/margin 实际像素（见[盒模型]({{ '/posts/css-box-model/' | relative_url }})） |
| 控制台执行 `$0` | 引用当前选中的 DOM 节点，快速试 JS |
| 编辑属性实时看效果 | 试 `alt`、`aria-*`、`hidden` 等 |
| 查看事件监听器 | 排查重复绑定或内存泄漏 |

一个实用技巧：在 Elements 里选中节点，控制台输入：

```js
$0.outerHTML          // 当前元素的最终 HTML
$0.getAttribute('alt')
getEventListeners($0) // 查看绑定的事件（Chrome）
```

## 可访问性检查

DevTools 的 **Accessibility 面板**显示元素的计算角色、可访问名称、状态与 ARIA 属性。

配合自动工具：

- **axe DevTools**：浏览器扩展，逐条给出违规与修复建议
- **Lighthouse Accessibility**：打分与清单
- 键盘走查与屏幕阅读器（见[可访问性与 ARIA]({{ '/posts/html-a11y/' | relative_url }})）

记住自动工具的边界：能抓缺失 `alt`、低对比度、缺 label，抓不出"alt 写得是否准确""链接文字是否有意义"。

## 链接与死链检查

本站用 `htmlproofer` 在每次部署前检查生成的 HTML：

```bash
bundle exec htmlproofer _site \
  --disable-external \
  --ignore-urls "/^http:\/\/127\.0\.0\.1/,/^http:\/\/0\.0\.0\.0/,/^http:\/\/localhost/"
```

它能抓：

- 内部链接指向不存在的页面（404）
- 图片 `src` 找不到文件
- 空 `href`、损坏的锚点 `#id`

这属于[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})的一环——坏链接根本进不到线上。配置见[ GitHub Actions 教程]({{ '/posts/github-actions-tutorial/' | relative_url }})。

## 自动化检查清单

| 检查 | 工具 | 时机 |
| --- | --- | --- |
| HTML 语法 | Nu HTML Checker / html-validate | 编辑器或 CI |
| 死链与资源 | htmlproofer / lychee | 构建后、部署前 |
| 可访问性 | axe-core / pa11y | CI 或定期 |
| 性能 | Lighthouse CI | PR 或定期 |
| 结构断言 | 测试框架 | 关键页面 |

**按项目规模取用**：个人博客配 htmlproofer 就够；产品级站点可把 axe 与 Lighthouse 接进 CI。

## 常见隐藏问题

| 症状 | 根因 | 怎么查 |
| --- | --- | --- |
| 样式莫名串了 | 标签自动闭合导致 DOM 结构变化 | Elements 对照源码 |
| 锚点跳转无效 | 目标 `id` 不存在或重复 | 校验器 / 控制台 `document.getElementById` |
| 页面跳动 | 图片/iframe 未设尺寸 | Performance 面板看 CLS |
| 读屏读不出控件 | 缺 label 或 ARIA 状态 | Accessibility 面板 / axe |
| 图片 404 | 路径大小写或 baseurl 错 | htmlproofer / Network 面板 |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [HTML 性能与资源优化]({{ '/posts/html-performance/' | relative_url }}) |
| 卷四 · 下一篇 | [HTML 与静态站点实践]({{ '/posts/html-static-sites/' | relative_url }}) |
| 相关 | [CSS 性能与调试实践]({{ '/posts/css-performance/' | relative_url }}) · [软件工程质量门禁]({{ '/posts/se-quality-gates/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**只看页面显示正常就当 HTML 没问题**。浏览器会纠错，DOM 可能与源码不同。

**忽略重复 `id`**。锚点、label 关联、`aria-describedby` 全可能指向错元素。

**只靠 Lighthouse 分数判断可访问性**。补人工键盘与读屏检查。

**死链上线后才发现**。用 htmlproofer 在部署前拦住。

**HTML 与 CSS 混着查**。先确认 DOM 结构对，再查样式。

## 小结

- HTML 容错强，校验器能抓出浏览器默默"修掉"的结构错误
- DevTools Elements 面板看真实 DOM、计算样式与盒模型
- Accessibility 面板 + axe + 人工键盘走查覆盖可访问性
- htmlproofer 在构建阶段拦住死链与缺失资源，纳入[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})
- 排查顺序：先结构、再样式、最后行为

最后一篇把整套系列落到本站真实实践：Jekyll 是怎么生成 HTML 的。

想深入的话，从这几个地方入手：

- [W3C Nu HTML Checker](https://validator.w3.org/nu/)
- [axe DevTools](https://www.deque.com/axe/devtools/)
- [htmlproofer](https://github.com/gjtorikian/html-proofer)
