---
title: 测试、调试与质量门禁
date: 2026-12-25 19:48:00 +0800
categories: [技术教程]
tags: [微信小程序, 测试, 调试]
---

这是「微信小程序开发教程系列」卷三第 3 篇。小程序有模拟器、真机预览、远程调试与自动化能力，把验证做成门禁，才能守住上线质量。

## 调试手段

| 手段 | 适合 |
| --- | --- |
| 开发者工具 Console / Sources | 逻辑层断点、变量查看 |
| WXML 面板 | 查看渲染层树与数据（对应浏览器 Elements，见[ HTML 调试]({{ '/posts/html-validation-tools/' | relative_url }})） |
| Network 面板 | 请求状态、域名白名单问题 |
| 真机调试 / 远程调试 | iOS/Android 实测、授权与性能 |
| vConsole | 真机上看日志与报错 |

**模拟器通过不等于真机通过**：授权弹窗、键盘、图片、字体、性能在真机上才真实。

## 分层测试

```text
1. 纯函数与工具：Node + Vitest（校验、格式化、请求封装）
2. 组件与页面逻辑：miniprogram-simulate 等模拟框架
3. 端到端：开发者工具自动化测试 / 真机脚本
4. 人工验收：核心流程清单 + 真机回归
```

[测试策略与测试金字塔]({{ '/posts/se-testing-strategy/' | relative_url }})同样适用：**底层多写快测试，顶层少跑关键链路**。

### 可测性设计

```js
// utils/validate.js —— 纯函数，脱离小程序环境也能测
function validatePost(form) {
  const errors = {}
  if (!form.title?.trim()) errors.title = '标题不能为空'
  return errors
}
module.exports = { validatePost }
```

把校验、格式化、数据转换抽成纯函数（见[可测性设计]({{ '/posts/se-testability/' | relative_url }})），无需启动模拟器就能跑单测。

```js
// tests/validate.test.js (Vitest)
const { validatePost } = require('../utils/validate')
test('空标题报错', () => {
  expect(validatePost({ title: '  ' }).title).toBe('标题不能为空')
})
```

## 质量门禁

```bash
npm run lint          # ESLint（若项目配置了 npm 构建）
npm test -- --run     # 单元测试
npm run build         # 构建/上传前的打包检查
```

开发者工具也提供**代码静态检查、代码依赖分析、本地检查**；提交前与 CI 中跑一遍：

```text
PR / 合并前：
  lint → 单元测试 → 构建检查 → 包体积检查 → 密钥扫描
上传前：
  真机预览 → 核心流程人工验收 → 体验版
```

与[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})和[ CI/CD 流水线]({{ '/posts/se-cicd-pipeline/' | relative_url }})一致：**门禁不通过不上传**。

## 核心流程验收清单

```markdown
- [ ] 冷启动首屏正常，无白屏
- [ ] 登录与 token 过期刷新正常
- [ ] 表单校验、错误提示与防重复提交
- [ ] 授权拒绝与重新授权路径
- [ ] 弱网/断网提示与重试
- [ ] iOS 与 Android 真机各跑一遍
- [ ] 包体积在限制内，分包加载正常
```

## 常见故障速查

| 症状 | 先查 |
| --- | --- |
| 模拟器正常真机请求失败 | 合法域名、HTTPS 证书、不校验选项 |
| 授权弹窗不出现 | 隐私声明与 `requiredPrivateInfos` |
| 真机白屏 | 基础库版本、JS 报错、主包超限 |
| 页面卡顿 | `setData` 频率与单次数据量（见[性能篇]({{ '/posts/wmp-performance/' | relative_url }})） |
| 上传报体积超限 | 分包与静态资源（见[性能篇]({{ '/posts/wmp-performance/' | relative_url }})） |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [性能优化与分包]({{ '/posts/wmp-performance/' | relative_url }}) |
| 卷三 · 本篇 | 测试、调试与质量门禁 |
| 卷三 · 下一篇 | [审核、发布与版本运营]({{ '/posts/wmp-release/' | relative_url }}) |
| 相关 | [软件工程：测试策略]({{ '/posts/se-testing-strategy/' | relative_url }}) · [质量门禁]({{ '/posts/se-quality-gates/' | relative_url }}) |
| 总览 | [微信小程序开发学习路线总览]({{ '/posts/wechat-mp-roadmap/' | relative_url }}) |
| 导航页 | [微信小程序系列]({{ '/wechat-miniprogram/' | relative_url }}) |

## 踩坑与最佳实践

**只在模拟器里验收**。必须真机跑授权、键盘、性能。

**校验逻辑写在 Page 方法里**。抽纯函数，单测覆盖。

**不检查包体积直到上传失败**。把体积检查前移到门禁。

**忽略弱网与断网路径**。明确提示与重试，不静默失败。

**错误只打 console**。线上要可观测（见[可观测性]({{ '/posts/se-observability/' | relative_url }})）。

## 小结

- 调试分模拟器、真机、vConsole 三层，真机验收不可省
- 把校验与转换抽成纯函数，单测跑在金字塔底层
- 质量门禁覆盖 lint、单测、构建、包体积与密钥扫描
- 核心流程验收清单 + 真机双端回归，问题按速查表定位

最后一篇讲审核、发布与版本运营。

想深入的话，从这几个地方入手：

- [测试策略与测试金字塔]({{ '/posts/se-testing-strategy/' | relative_url }})
- [审核、发布与版本运营]({{ '/posts/wmp-release/' | relative_url }})
