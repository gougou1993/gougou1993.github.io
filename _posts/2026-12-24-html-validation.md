---
title: 表单验证与原生约束
date: 2026-12-24 15:11:00 +0800
categories: [技术教程]
tags: [HTML, 表单, 验证]
---

这是「HTML 教程系列」卷二第 2 篇。表单验证不必一上来就写一堆 JS 正则：HTML 提供了足够多的**原生约束属性**，浏览器会拦截无效提交并给出本地化提示。

## 原生约束属性

| 属性 | 作用 | 适用 |
| --- | --- | --- |
| `required` | 必填 | 大多数输入 |
| `min` / `max` | 数值或日期范围 | number、range、date |
| `minlength` / `maxlength` | 字符长度 | text、password、textarea |
| `pattern` | 正则表达式（整串匹配） | text、tel、password |
| `type="email"` / `url"` | 内置格式校验 | email、url |
| `step` | 步长 | number、range、date |

```html
<form action="/api/register" method="post">
  <label for="user">用户名（3–20 位字母数字下划线）</label>
  <input id="user" name="user" required
         minlength="3" maxlength="20"
         pattern="[A-Za-z0-9_]+"
         title="只允许字母、数字和下划线">

  <label for="age">年龄</label>
  <input id="age" name="age" type="number" min="18" max="120" required>

  <button type="submit">注册</button>
</form>
```

`title` 在原生校验失败时作为提示文案显示，给 `pattern` 配上它很重要，否则用户只看到"请与请求的格式匹配"，不知道要求是什么。

## pattern 的细节

- 正则**隐式全串匹配**（相当于自动加 `^...$`），不需要自己写锚点
- 用 `title` 说明规则
- 复杂规则别硬塞进 `pattern`，可读性与维护成本高，交给 JS 更清晰

```html
<!-- 匹配 6 位数字验证码 -->
<input type="text" pattern="[0-9]{6}" inputmode="numeric" title="请输入 6 位数字验证码">
```

`inputmode="numeric"` 让移动端弹出数字键盘，比 `type="number"` 更适合固定长度编号（避免上下箭头与小数问题）。

## 校验状态伪类

CSS 可以根据原生校验结果显示视觉反馈（见[ CSS 伪类]({{ '/posts/css-selectors/' | relative_url }})）：

```css
input:valid   { border-color: #16a34a; }
input:invalid { border-color: #dc2626; }
input:user-invalid { border-color: #dc2626; } /* 仅用户交互后 */
```

**`:user-invalid` 比 `:invalid` 更友好**：表单刚打开时必填空输入框就是 `:invalid`，一上来全标红体验很差；`:user-invalid` 只在用户真正填过或提交过之后才标红。

## 用 Constraint Validation API 定制提示

```js
const email = document.querySelector('#email')
email.addEventListener('invalid', e => {
  if (email.validity.valueMissing) {
    email.setCustomValidity('请填写邮箱地址')
  } else if (email.validity.typeMismatch) {
    email.setCustomValidity('邮箱格式不正确，例如 name@example.com')
  } else {
    email.setCustomValidity('')
  }
})
```

`validity` 对象提供 `valueMissing`、`typeMismatch`、`tooShort`、`patternMismatch`、`rangeUnderflow` 等状态。注意：调用 `setCustomValidity('错误文案')` 后，**必须在不错误时清空为 `''`**，否则字段会一直被判无效。

## 关闭原生校验

```html
<form novalidate>
```

需要完全自定义校验（如异步检查用户名是否已占用、跨字段规则）时，加 `novalidate` 禁用浏览器默认拦截，自己用 JS 校验并展示错误。

即便如此，**仍建议保留 `required`、`type="email"` 等属性**：它们提供语义、移动端键盘与读屏信息，只是提交时不让浏览器自动弹气泡。

## 可访问性要点

| 要点 | 做法 |
| --- | --- |
| 错误信息关联字段 | `aria-describedby="email-error"` 指向错误元素；`aria-invalid="true"` |
| 不只靠颜色标错 | 配文字说明与图标 |
| 错误提示靠近字段 | 用户不用全页找哪里错了 |
| 提交失败后聚焦第一个错误 | 键盘与读屏用户能立刻定位 |

```html
<label for="email">邮箱</label>
<input id="email" name="email" type="email" required
       aria-describedby="email-error" aria-invalid="true">
<p id="email-error" role="alert">请输入有效邮箱，例如 name@example.com</p>
```

## 前端校验 vs 服务端校验

**原生校验与 JS 校验都只是用户体验，不能代替服务端校验**：

- 用户可以关闭 JS、改 DOM 属性、直接发 HTTP 请求绕过前端
- 服务端必须对每一行输入做类型、长度、范围、权限与业务规则校验
- 前端校验的意义是**即时反馈、减少无效请求**，不是安全边界

这与[插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})里"输入校验不能只靠界面"的原则一致。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [表单基础与控件]({{ '/posts/html-forms/' | relative_url }}) |
| 卷二 · 本篇 | 表单验证与原生约束 |
| 卷二 · 后续 | [原生交互元素]({{ '/posts/html-native-interactive/' | relative_url }}) · [可访问性]({{ '/posts/html-a11y/' | relative_url }}) |
| 相关 | [Fetch、CORS 与网络请求]({{ '/posts/javascript-fetch-cors/' | relative_url }}) |
| 总览 | [HTML 学习路线总览]({{ '/posts/html-roadmap/' | relative_url }}) |
| 导航页 | [HTML 系列]({{ '/html/' | relative_url }}) |

## 踩坑与最佳实践

**前端校验当安全边界**。服务端必须独立校验所有输入。

**`pattern` 不配 `title`**。用户不知道格式要求。

**`setCustomValidity` 之后不清空**。字段永久无效。

**用 `:invalid` 一上来全标红**。用 `:user-invalid`。

**只靠红色边框报错**。配文字并关联 `aria-describedby`。

**复杂跨字段规则硬塞 `pattern`**。交给 JS 与服务端。

## 小结

- 优先用原生约束：`required`、`min/max`、`minlength/maxlength`、`pattern`、`type=email/url`
- `pattern` 隐式全串匹配，务必配 `title` 说明
- CSS 用 `:user-invalid` 给用户交互后的反馈
- `validity` + `setCustomValidity` 定制提示，记得错误消失时清空
- **前端校验改善体验，服务端校验才是安全边界**

下一篇看浏览器不用 JS 就能提供的原生交互元素。

想深入的话，从这几个地方入手：

- [MDN：表单数据校验](https://developer.mozilla.org/zh-CN/docs/Learn/HTML/Forms/Form_validation)
- [MDN：Constraint Validation API](https://developer.mozilla.org/zh-CN/docs/Web/API/Constraint_validation)
- [MDN：:user-invalid](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:user-invalid)
