---
title: 设备与平台能力
date: 2026-12-25 19:48:00 +0800
categories: [技术教程]
tags: [微信小程序, 权限]
---

这是「微信小程序开发教程系列」卷三第 1 篇。小程序能通过 `wx.*` 调用设备与平台能力，但这些能力都涉及**用户授权与隐私边界**，不像 Web API 那样随手可调。

## 授权模型

```text
1. 需要用户授权的能力（定位、相册、相机、麦克风等）
   → 首次调用弹授权框，或 wx.authorize 提前申请
2. 拒绝后可引导至 wx.openSetting 打开设置页
3. 隐私接口需在公众平台「用户隐私保护指引」中声明用途
```

```js
wx.getLocation({
  type: 'gcj02',
  success: res => console.log(res.latitude, res.longitude),
  fail: err => {
    if (err.errMsg.includes('auth deny')) {
      wx.showModal({
        title: '需要位置权限',
        content: '请在设置中允许使用位置信息',
        success: r => { if (r.confirm) wx.openSetting() }
      })
    }
  }
})
```

**不要一进小程序就弹一堆授权**：在用户真正用到某功能时再申请，并说明为什么需要（见[插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})里的"最小必要 + 可解释"）。

## 常用能力一览

| 类别 | API | 授权/前提 |
| --- | --- | --- |
| 位置 | `wx.getLocation`、`wx.chooseLocation` | 位置授权 + 隐私声明 |
| 媒体 | `wx.chooseMedia`、`wx.previewImage` | 相册/相机授权 |
| 扫码 | `wx.scanCode` | 相机授权 |
| 剪贴板 | `wx.setClipboardData` / `getClipboardData` | 提示用户 |
| 文件 | `wx.chooseMessageFile`、`wx.saveFile` | 用户选择 |
| 支付 | `wx.requestPayment` | 企业主体 + 后端下单 |
| 订阅消息 | `wx.requestSubscribeMessage` | 用户逐次同意 |

### 扫码示例

```js
wx.scanCode({
  onlyFromCamera: false,
  success: res => this.handleCode(res.result),
  fail: err => {
    if (!err.errMsg.includes('cancel')) wx.showToast({ title: '扫码失败', icon: 'none' })
  }
})
```

用户取消是正常路径，别当错误弹窗打扰。

### 支付边界

```text
前端 wx.requestPayment(参数)  ← 参数由后端下单生成
             ↓
绝不前端算金额、绝不前端验签
```

支付涉及资金，与[安全红线]({{ '/posts/ai-pm-risk/' | relative_url }})一致：**金额、订单、签名全在后端，前端只负责发起与展示结果**。

## 隐私与合规要点

```markdown
- [ ] 隐私接口在公众平台声明用途，不超范围收集
- [ ] 敏感数据（位置、手机号、身份证）不写入日志或明文 Storage
- [ ] 用户拒绝授权时功能可降级，不阻塞核心流程
- [ ] 涉及个人信息传输使用 HTTPS，后端做好脱敏与保留期
- [ ] 订阅消息一次性授权，不默认勾选、不诱导
```

[风险、安全与合规门槛]({{ '/posts/ai-pm-risk/' | relative_url }})里"红线不参与交易"同样适用：合规要求不是可选项。

## 兼容性处理

```js
if (wx.canIUse('chooseMedia')) {
  wx.chooseMedia({ count: 1, mediaType: ['image'] })
} else {
  wx.chooseImage({ count: 1 })   // 旧基础库回退
}
```

- 用 `wx.canIUse` 或判断基础库版本做能力探测
- `app.json` 可声明 `"requiredPrivateInfos"` 与最低基础库版本
- 低版本用户占比降到可忽略后再移除回退

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [表单、校验与交互反馈]({{ '/posts/wmp-forms/' | relative_url }}) |
| 卷三 · 本篇 | 设备与平台能力 |
| 卷三 · 下一篇 | [性能优化与分包]({{ '/posts/wmp-performance/' | relative_url }}) |
| 相关 | [插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }}) · [风险与合规]({{ '/posts/ai-pm-risk/' | relative_url }}) |
| 总览 | [微信小程序开发学习路线总览]({{ '/posts/wechat-mp-roadmap/' | relative_url }}) |
| 导航页 | [微信小程序系列]({{ '/wechat-miniprogram/' | relative_url }}) |

## 踩坑与最佳实践

**一进首页就申请全部权限**。用户反感且授权率低，按需申请。

**拒绝授权后反复弹框**。引导去设置页一次，并提供降级路径。

**前端算支付金额或验签**。资金逻辑必须后端完成。

**不声明隐私保护指引**。相关接口调用会被拦截或审核驳回。

**不处理用户取消**。取消是正常分支，别弹错误提示。

## 小结

- 设备能力通过 `wx.*` 调用，需按需授权 + 隐私声明 + 拒绝时降级
- 支付与订阅消息涉及资金与合规，后端主导、用户显式同意
- 敏感数据不落明文日志与 Storage
- 用 `wx.canIUse` 做基础库兼容，及时清理过期回退

下一篇讲性能优化与分包，解决小程序最典型的体积与流畅度问题。

想深入的话，从这几个地方入手：

- [插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})
- [性能优化与分包]({{ '/posts/wmp-performance/' | relative_url }})
