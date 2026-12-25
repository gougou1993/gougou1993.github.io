---
title: 性能优化与分包
date: 2026-12-25 19:48:00 +0800
categories: [技术教程]
tags: [微信小程序, 性能, 分包]
---

这是「微信小程序开发教程系列」卷三第 2 篇。小程序有严格的**包体积限制**和跨线程 `setData` 开销，性能问题比 Web 更具体。这篇按"启动速度 → 渲染流畅 → 体积控制"拆开讲。

## 启动性能

```text
下载代码包 → 解析 app.json → 启动逻辑层 → 首屏渲染 → 数据就绪
```

优化重点：

| 措施 | 作用 |
| --- | --- |
| 分包加载 | 首包只放首页与公共代码，其余按需下载 |
| 减少 `app.json` 中主包页面 | 降低启动解析量 |
| 首屏数据预请求 | `onLoad` 尽早发请求，别等渲染完 |
| 关键数据本地缓存 | 先渲染缓存再异步刷新（见[状态篇]({{ '/posts/wmp-state/' | relative_url }})） |

## 分包配置

```json
// app.json
{
  "pages": ["pages/index/index"],
  "subpackages": [
    {
      "root": "packageA",
      "pages": ["pages/detail/detail", "pages/profile/profile"]
    }
  ],
  "preloadRule": {
    "pages/index/index": { "network": "wifi", "packages": ["packageA"] }
  }
}
```

规则（以平台当前限制为准）：

- **整个小程序所有分包大小有上限，单个分包/主包也有上限**
- 主包不能引用分包内的 JS/资源
- 分包之间不能互相 `require` 私有资源，公共代码放主包或分包异步化
- `preloadRule` 在空闲或 wifi 下预下载分包，平衡首屏与后续跳转

**按业务域分包**（如 `packageA` 文章、`packageB` 个人中心），别按目录随便切。

## 渲染性能：setData 是第一现场

```js
// ❌ 全量刷新大列表
this.setData({ list: bigList })

// ✅ 只更新变化项的路径
this.setData({ [`list[${index}].liked`]: true })

// ✅ 合并多次调用
this.setData({ a: 1, b: 2 })

// ✅ 输入防抖，避免每敲一字就跨线程传
```

[数据驱动与 setData]({{ '/posts/wmp-setdata/' | relative_url }})已讲过机制，这里补充量化思路：

- 单次 `setData` 数据**建议控制在 256KB 以内**（超过会明显卡顿，以平台文档为准）
- 后台页面暂停 `setData` 与定时器（`onHide` 清理）
- 长列表用 `<scroll-view>` 分页或**虚拟列表**，别一次渲染几千节点

## 图片与资源

| 做法 | 原因 |
| --- | --- |
| 图片走 CDN 与 WebP/AVIF（若支持） | 减小下载体积（见[响应式图片]({{ '/posts/html-responsive-images/' | relative_url }})） |
| 本地资源优先放分包或远程 | 主包体积有限 |
| 列表图懒加载（`lazy-load`） | 减少首屏请求 |
| 大图压缩后再上传 | 省存储与流量 |

## 体积治理清单

```markdown
- [ ] 主包只放启动必需页面与公共代码
- [ ] 按业务域拆分包，配 preloadRule
- [ ] 清理未使用的图片、字体与第三方库
- [ ] 构建工具开启压缩与 tree-shaking（若使用）
- [ ] 定期检查「代码依赖分析」面板
- [ ] 大图片与静态资源迁到 CDN
```

## 性能度量

```text
启动耗时（冷启动 / 热启动）
首屏渲染时间（FCP 思路）
setData 频率与单次数据量
页面切换耗时
内存与帧率（DevTools 真机调试）
```

和[软件工程可观测性]({{ '/posts/se-observability/' | relative_url }})一样：**先量再优化**，别凭感觉砍功能。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [设备与平台能力]({{ '/posts/wmp-capabilities/' | relative_url }}) |
| 卷三 · 本篇 | 性能优化与分包 |
| 卷三 · 下一篇 | [测试、调试与质量门禁]({{ '/posts/wmp-testing/' | relative_url }}) |
| 相关 | [数据驱动与 setData]({{ '/posts/wmp-setdata/' | relative_url }}) · [软件工程可观测性]({{ '/posts/se-observability/' | relative_url }}) |
| 总览 | [微信小程序开发学习路线总览]({{ '/posts/wechat-mp-roadmap/' | relative_url }}) |
| 导航页 | [微信小程序系列]({{ '/wechat-miniprogram/' | relative_url }}) |

## 踩坑与最佳实践

**主包塞满图片和所有页面**。分包 + 远程资源。

**主包引用分包代码**。构建报错或运行失败，公共代码放主包。

**长列表一次 `setData` 几千条**。分页 + 虚拟列表 + 路径更新。

**后台页还在定时更新**。在 `onHide` 清理。

**不量就优化**。用 DevTools 看启动耗时与 setData 数据。

## 小结

- 启动优化靠分包、减少主包、首屏预请求与缓存
- 分包按业务域划分，公共代码留主包，用 `preloadRule` 平衡
- 渲染优化核心是 `setData` 的路径更新、批量合并、防抖与限流
- 图片走 CDN 与懒加载，体积定期用依赖分析治理
- 先度量再优化，关注冷启动、setData 数据量与帧率

下一篇讲测试、调试与质量门禁。

想深入的话，从这几个地方入手：

- [数据驱动与 setData]({{ '/posts/wmp-setdata/' | relative_url }})
- [测试、调试与质量门禁]({{ '/posts/wmp-testing/' | relative_url }})
