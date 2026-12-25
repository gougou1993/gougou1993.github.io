---
title: 网络请求与登录体系
date: 2026-12-25 19:48:00 +0800
categories: [技术教程]
tags: [微信小程序, 网络, 登录]
---

这是「微信小程序开发教程系列」卷二第 3 篇。`wx.request` 看起来像 Fetch，但多了**域名白名单、无 CORS、登录态管理**三件平台特有的事。

## 域名白名单

与[浏览器 Fetch/CORS]({{ '/posts/javascript-fetch-cors/' | relative_url }})不同：小程序**不走 CORS**，但要求请求域名在公众平台配置为合法域名：

```text
request 合法域名：https://api.example.com
socket / uploadFile / downloadFile 各自独立配置
```

规则：

- 必须是 **HTTPS**（TLS 版本与证书有要求）
- 不能使用 IP 地址或端口（特殊本地调试除外）
- 开发工具可临时勾选"不校验合法域名"，**真机与提审必须配好**

## 封装 wx.request

```js
// utils/request.js
const BASE_URL = 'https://api.example.com'

function request(path, { method = 'GET', data, header = {} } = {}) {
  return new Promise((resolve, reject) => {
    wx.request({
      url: BASE_URL + path,
      method,
      data,
      header: { 'content-type': 'application/json', ...header },
      success: res => {
        if (res.statusCode >= 200 && res.statusCode < 300) resolve(res.data)
        else reject({ code: 'HTTP_ERROR', status: res.statusCode, data: res.data })
      },
      fail: err => reject({ code: 'NETWORK_ERROR', message: err.errMsg })
    })
  })
}

module.exports = { request }
```

对比[工具返回值契约]({{ '/posts/tool-output/' | relative_url }})与[错误设计]({{ '/posts/tool-errors/' | relative_url }})：统一封装、稳定错误码、可操作提示，避免每页重复处理。

### 并发上限与超时

- `wx.request` 并发数有限制（以当前平台为准，通常 10 个），批量请求要限流（见[并发工具]({{ '/posts/javascript-concurrency-tool/' | relative_url }})）
- 设合理 `timeout`，失败按错误类型决定是否重试（只重试超时/5xx，不重试 4xx）

## 登录体系

```text
1. wx.login() → 拿临时 code
2. code 发给业务后端 → 后端换 openid + session_key，生成自有登录态 token
3. 前端保存 token，后续请求带 Authorization 头
4. token 过期 → 重新登录或刷新
```

```js
wx.login({
  success: async ({ code }) => {
    const { token } = await request('/auth/login', { method: 'POST', data: { code } })
    // 保存 token（注意安全存储，见状态篇）
  }
})
```

关键边界：

- **session_key 不能下发到前端**，只在后端保存
- 获取手机号、用户头像昵称等需用户授权，按平台最新规范走（不再能静默拿头像昵称）
- 后端必须独立校验 token 与权限，前端登录态只是体验（见[风险与合规门槛]({{ '/posts/ai-pm-risk/' | relative_url }})）

## 请求拦截与 token 刷新

```js
async function authRequest(path, options) {
  let token = getToken()
  try {
    return await request(path, {
      ...options,
      header: { Authorization: `Bearer ${token}` }
    })
  } catch (e) {
    if (e.status === 401) {
      token = await refreshToken()
      return request(path, { ...options, header: { Authorization: `Bearer ${token}` } })
    }
    throw e
  }
}
```

注意**并发 401 只刷新一次 token**（用共享 Promise 去重），避免多个请求同时刷新把旧 token 顶掉。

## 上传与下载

```js
wx.uploadFile({ url, filePath, name: 'file', success, fail })
wx.downloadFile({ url, success: res => wx.saveFile(...) })
```

- `uploadFile` 的 `res.data` 是**字符串**，通常要 `JSON.parse`
- 大文件走分片上传，别一次塞进请求体

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [本地存储与全局状态]({{ '/posts/wmp-state/' | relative_url }}) |
| 卷二 · 本篇 | 网络请求与登录体系 |
| 卷二 · 下一篇 | [表单、校验与交互反馈]({{ '/posts/wmp-forms/' | relative_url }}) |
| 相关 | [Fetch 与 CORS]({{ '/posts/javascript-fetch-cors/' | relative_url }}) · [并发与重试]({{ '/posts/javascript-concurrency-tool/' | relative_url }}) |
| 总览 | [微信小程序开发学习路线总览]({{ '/posts/wechat-mp-roadmap/' | relative_url }}) |
| 导航页 | [微信小程序系列]({{ '/wechat-miniprogram/' | relative_url }}) |

## 踩坑与最佳实践

**真机报"url not in domain list"**。公众平台配合法 HTTPS 域名，关掉开发工具的不校验选项。

**后端把 session_key 传给前端**。安全红线，只用 code 换自有 token。

**所有错误都重试**。只重试超时与 5xx，4xx 不重试。

**并发 401 各自刷新 token**。共享一个刷新 Promise。

**`uploadFile` 直接当对象用 `res.data`**。它是字符串，需解析。

## 小结

- 小程序不走 CORS，但要求 HTTPS + 合法域名白名单
- 封装 `wx.request` 统一 base URL、错误处理与认证头
- 登录用 `wx.login()` 拿 code，后端换 openid 并签发自有 token；session_key 不下发
- token 刷新要并发去重，后端独立校验权限
- 上传下载的返回格式与请求不同，注意解析

下一篇讲表单、校验与交互反馈。

想深入的话，从这几个地方入手：

- [Fetch、CORS 与网络请求]({{ '/posts/javascript-fetch-cors/' | relative_url }})
- [表单、校验与交互反馈]({{ '/posts/wmp-forms/' | relative_url }})
