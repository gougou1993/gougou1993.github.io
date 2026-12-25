---
title: 数据驱动与 setData
date: 2026-12-25 19:48:00 +0800
categories: [技术教程]
tags: [微信小程序, setData, 性能]
---

这是「微信小程序开发教程系列」卷一收官篇。双线程模型决定了小程序的数据更新必须跨线程传输，而 `setData` 正是那个通道——它也是小程序性能优化的第一现场。

## setData 做了什么

```js
Page({
  data: { count: 0 },
  onTap() {
    this.setData({ count: this.data.count + 1 })
  }
})
```

调用 `setData` 时：

```text
逻辑层 JS 对象 → 序列化为 JSON → 传输到渲染层 → 更新对应视图
```

因此有三条硬约束：

1. **只能传可 JSON 序列化的数据**（函数、Symbol、循环引用会出错或被忽略）
2. **有传输开销**，频繁或大数据量会卡渲染
3. **必须调用 `setData` 视图才更新**，直接 `this.data.count++` 无效

## 局部更新与路径语法

```js
// ❌ 改一个大对象的整个字段，传输整个对象
this.setData({ user: { ...this.data.user, name: 'Grace' } })

// ✅ 只传变化的路径
this.setData({ 'user.name': 'Grace' })

// 数组单项更新
this.setData({ [`items[${i}].active`]: true })
```

**路径更新只传最小数据**，是 `setData` 优化最直接的手段（见[性能优化与分包]({{ '/posts/wmp-performance/' | relative_url }})）。

## 批量更新

```js
// ❌ 多次调用，多次跨线程传输
this.setData({ a: 1 })
this.setData({ b: 2 })
this.setData({ c: 3 })

// ✅ 合并为一次
this.setData({ a: 1, b: 2, c: 3 })
```

循环里逐项 `setData` 尤其危险：

```js
// ❌ N 次传输
list.forEach((item, i) => this.setData({ [`items[${i}]`]: item }))

// ✅ 一次传整个数组（构建好再设）
this.setData({ items: list })
```

## 与 Vue 响应式的对照

| | Vue 3 | 微信小程序 |
| --- | --- | --- |
| 机制 | Proxy 自动追踪依赖 | 显式 `setData` |
| 改数据 | `count.value++` | `this.setData({ count: ... })` |
| 视图更新 | 自动、细粒度 | 依赖 `setData` 的路径与数据量 |
| 大对象局部改 | 自动代理到字段 | 需手写路径 `'user.name'` |

[响应式基础]({{ '/posts/vue-reactivity/' | relative_url }})里的心智模型可借用，但**不要指望自动追踪**，路径与批量要手动控制。

## 哪些数据不该进 data

```js
Page({
  data: {
    // ✅ 需要渲染的：标题、列表、 loading、表单值
  },
  // ❌ 不进 data：仅逻辑使用的定时器、请求实例、临时缓存
  _timer: null,
  _controller: null
})
```

**`data` 里只放要渲染的数据**：其余放页面实例属性，避免无谓的跨线程传输与内存占用。

## 异步与回调

```js
this.setData({ loading: true }, () => {
  // 渲染层更新完成后的回调
  doNext()
})
```

需要"等视图更新完再操作"时用第二个参数回调，不要靠 `setTimeout` 猜时间。

## 常见性能反模式

| 反模式 | 后果 | 改法 |
| --- | --- | --- |
| 每次输入都 `setData` 整页大对象 | 卡顿 | 路径更新 + 防抖 |
| 循环里反复 `setData` | N 次传输 | 合并为一次 |
| 把大基64 图片塞进 `data` | 传输爆量 | 用云存储 URL / 本地路径 |
| 后台页面持续 `setData` | 浪费资源 | `onHide` 里暂停 |
| `data` 塞不渲染的临时数据 | 无谓传输 | 放实例属性 |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [页面生命周期与路由]({{ '/posts/wmp-lifecycle-routing/' | relative_url }}) |
| 卷一 · 本篇 | 数据驱动与 setData |
| 卷二 · 下一篇 | [自定义组件与通信]({{ '/posts/wmp-components/' | relative_url }}) |
| 相关 | [Vue 响应式基础]({{ '/posts/vue-reactivity/' | relative_url }}) · [性能优化与分包]({{ '/posts/wmp-performance/' | relative_url }}) |
| 总览 | [微信小程序开发学习路线总览]({{ '/posts/wechat-mp-roadmap/' | relative_url }}) |
| 导航页 | [微信小程序系列]({{ '/wechat-miniprogram/' | relative_url }}) |

> 卷一「基础与页面」四篇到此完成。卷二进入组件、状态与网络。

## 踩坑与最佳实践

**直接改 `this.data` 不调 `setData`**。视图不会更新。

**`setData` 传函数或不合法数据**。只传可 JSON 序列化内容。

**循环逐项 `setData`**。构建好数组一次设置。

**改深层字段却传整个大对象**。用路径语法 `'a.b[0].c'`。

**把定时器、大缓存塞进 `data`**。放页面实例属性。

## 小结

- `setData` 是逻辑层到渲染层的序列化传输通道，必须显式调用
- 用**路径语法**做局部更新，用**合并调用**减少传输次数
- `data` 只放要渲染的数据，其余放实例属性
- 回调参数可确认视图更新完成
- 性能问题的第一排查点就是 `setData` 的频率与数据量

卷一立住了双线程与数据驱动的心智模型。卷二组装组件、状态与网络能力。

想深入的话，从这几个地方入手：

- [Vue 响应式基础]({{ '/posts/vue-reactivity/' | relative_url }})
- [性能优化与分包]({{ '/posts/wmp-performance/' | relative_url }})
