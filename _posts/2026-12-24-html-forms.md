---
title: 表单基础与控件
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 表单]
---

这是「HTML 教程系列」卷二第 1 篇。表单是用户向网站输入数据的主要通道：登录、搜索、评论、订阅全靠它。HTML 提供了大量原生控件与校验能力，很多需求不需要 JS 就能实现。

## form 元素

```html
<form action="/api/subscribe" method="post">
  <label for="email">邮箱</label>
  <input id="email" name="email" type="email" required>
  <button type="submit">订阅</button>
</form>
```

关键属性：

| 属性 | 作用 |
| --- | --- |
| `action` | 提交目标 URL |
| `method` | `get`（附在 URL，适合搜索）或 `post`（放请求体，适合写操作） |
| `enctype` | POST 编码方式；上传文件用 `multipart/form-data` |
| `autocomplete` | 是否启用浏览器自动填充（`on` / `off`） |
| `novalidate` | 关闭原生校验（交给自定义 JS 时） |

`name` 决定提交时的字段名，**没有 `name` 的输入不会被提交**（`id` 只用于关联 label 与选择器）。

## label：表单可访问性的核心

```html
<!-- ✅ 显式关联 -->
<label for="username">用户名</label>
<input id="username" name="username">

<!-- ✅ 隐式关联（label 包住控件） -->
<label>用户名 <input name="username"></label>
```

`for` 必须与控件的 `id` 一致。关联后：

- 点击标签文字会聚焦输入框（扩大点击区域）
- 屏幕阅读器会把标签读作控件名称
- 浏览器自动填充更容易识别

**别用 placeholder 代替 label**：placeholder 输入后消失，不是可靠标签，对比度通常也不足。

## input 的常见 type

| type | 用途 | 原生行为 |
| --- | --- | --- |
| `text` | 单行文本 | 默认 |
| `email` | 邮箱 | 格式校验、移动端 @ 键盘 |
| `password` | 密码 | 掩码显示 |
| `number` | 数字 | 数字键盘、min/max/step |
| `tel` | 电话 | 电话键盘 |
| `url` | URL | 格式校验 |
| `search` | 搜索 | 清除按钮 |
| `date` / `time` / `datetime-local` | 日期时间 | 原生选择器 |
| `checkbox` | 复选框 | 可多选 |
| `radio` | 单选 | 同 `name` 互斥 |
| `file` | 文件 | 需 `enctype="multipart/form-data"` |
| `hidden` | 隐藏字段 | 用户不可见但会提交（**别放敏感信息**） |
| `range` | 滑块 | 配 min/max/step |
| `color` | 颜色选择 | 原生取色器 |

```html
<input type="number" name="age" min="0" max="120" step="1">
<input type="file" name="avatar" accept="image/png,image/jpeg">
```

`type` 选对了，移动端键盘、校验与读屏支持都跟着来，比 `type="text"` + JS 正则强得多。

## 其他控件

```html
<!-- 多行文本 -->
<textarea name="bio" rows="4" maxlength="200"></textarea>

<!-- 下拉选择 -->
<select name="city">
  <option value="">请选择</option>
  <option value="sh">上海</option>
  <option value="bj">北京</option>
</select>

<!-- 单选组 -->
<fieldset>
  <legend>订阅频率</legend>
  <label><input type="radio" name="freq" value="daily" checked> 每天</label>
  <label><input type="radio" name="freq" value="weekly"> 每周</label>
</fieldset>

<!-- 带候选输入的文本框 -->
<input list="frameworks" name="framework">
<datalist id="frameworks">
  <option value="Jekyll"><option value="Vite"><option value="Next.js">
</datalist>
```

`fieldset` + `legend` 给一组相关控件一个共同标题，读屏用户能理解这组选项在问什么。

## 按钮

```html
<button type="submit">提交</button>
<button type="reset">重置</button>
<button type="button" onclick="doSomething()">普通按钮</button>
```

**始终显式写 `type`**：在 `<form>` 里 `<button>` 默认是 `submit`，一个不小心就会触发提交。

提交按钮也可以用 `<input type="submit" value="提交">`，但 `<button>` 能放图标与更丰富的结构，现代更常用。

## 常用属性

| 属性 | 作用 |
| --- | --- |
| `placeholder` | 输入提示，不能替代 label |
| `value` | 初始值 |
| `checked` / `selected` | 复选框/单选、下拉的默认选中 |
| `disabled` | 禁用，**不提交** |
| `readonly` | 只读，**会提交**，可聚焦 |
| `required` | 必填（卷二第 2 篇） |
| `autocomplete` | 指定填充类型，如 `email`、`new-password`、`one-time-code` |
| `inputmode` | 提示移动端键盘类型，如 `numeric` |
| `pattern` | 正则校验（卷二第 2 篇） |

`disabled` 与 `readonly` 的区别常被混淆：前者完全不参与交互也不提交，后者只是不能改、仍随表单提交。

## 一个完整表单

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>订阅表单</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 40ch; margin: 40px auto; }
    label { display: block; margin-top: 12px; font-weight: 600; }
    input, button { width: 100%; box-sizing: border-box; padding: 8px; margin-top: 4px; }
    button { margin-top: 16px; background: #2563eb; color: #fff; border: 0; border-radius: 6px; }
  </style>
</head>
<body>
  <h1>订阅更新</h1>
  <form action="/api/subscribe" method="post">
    <label for="name">称呼</label>
    <input id="name" name="name" type="text" autocomplete="name" required>

    <label for="email">邮箱</label>
    <input id="email" name="email" type="email" autocomplete="email" required>

    <label for="topic">感兴趣的主题</label>
    <select id="topic" name="topic">
      <option value="frontend">前端</option>
      <option value="ai">AI 工程</option>
      <option value="tools">工具链</option>
    </select>

    <fieldset>
      <legend>接收频率</legend>
      <label><input type="radio" name="freq" value="weekly" checked> 每周</label>
      <label><input type="radio" name="freq" value="monthly"> 每月</label>
    </fieldset>

    <button type="submit">订阅</button>
  </form>
</body>
</html>
```

存成 `form.html` 打开，试着不填邮箱直接提交，会看到浏览器原生校验提示（下一篇细讲）。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 本篇 | 表单基础与控件 |
| 卷二 · 后续 | [表单验证与原生约束]({{ '/posts/html-validation/' | relative_url }}) · [原生交互元素]({{ '/posts/html-native-interactive/' | relative_url }}) · [可访问性]({{ '/posts/html-a11y/' | relative_url }}) |
| 卷一 · 前篇 | [图片、音视频与嵌入]({{ '/posts/html-media/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**用 placeholder 代替 label**。输入后提示消失，读屏也认不出。

**input 忘写 `name`**。数据不会被提交。

**表单里的 `<button>` 不写 `type`**。默认变成 submit，误触提交。

**所有输入都用 `type="text"`**。失去原生键盘、校验与语义。

**用 `disabled` 想让值随表单提交**。该用 `readonly`。

**`type="hidden"` 放敏感信息**。隐藏字段对用户可见（DevTools 一眼看到），绝不存密钥。

## 小结

- `form` 用 `action` / `method` 定义提交目标，`name` 决定字段名
- `label` 用 `for` 关联 `id`，是表单可访问性的核心
- 按语义选 `input[type]`、`textarea`、`select`、`fieldset` / `legend`，获得原生键盘与校验
- 按钮始终写 `type`；区分 `disabled`（不提交）与 `readonly`（提交）
- 下一步：用原生约束做表单验证

想深入的话，从这几个地方入手：

- [MDN：HTML 表单](https://developer.mozilla.org/zh-CN/docs/Learn/HTML/Forms)
- [MDN：input 类型](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/input)
- [WebAIM: Creating Accessible Forms](https://webaim.org/techniques/forms/)
