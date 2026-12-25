---
title: 测试与工程化
date: 2026-12-25 12:57:00 +0800
categories: [技术教程]
tags: [Vue.js, 测试, 工程化]
---

这是「Vue.js 教程系列」卷三第 3 篇。Vue 组件怎么测、质量门禁怎么搭、构建产物怎么交付。Vitest 基础与 Vite 配置见[ JavaScript 测试入门]({{ '/posts/javascript-testing/' | relative_url }})与[构建工具：Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }})，本篇只讲 Vue 特有部分。

## 组件测试三原则

| 原则 | 说明 |
| --- | --- |
| 测行为不测实现 | 断言渲染结果与交互输出，不碰内部变量 |
| 从用户视角查询 | 按文本、role、label 找元素，不依赖 class |
| 隔离外部依赖 | mock fetch、路由与 Pinia，避免真实网络 |

与[软件工程：测试策略]({{ '/posts/se-testing-strategy/' | relative_url }})一致。

## 安装与第一个测试

```bash
npm install -D vitest @vue/test-utils happy-dom
```

```js
// Counter.spec.js
import { mount } from '@vue/test-utils'
import { describe, it, expect } from 'vitest'
import Counter from './Counter.vue'

describe('Counter', () => {
  it('点击后计数加一', async () => {
    const wrapper = mount(Counter)
    expect(wrapper.get('button').text()).toContain('0')
    await wrapper.get('button').trigger('click')
    expect(wrapper.get('button').text()).toContain('1')
  })
})
```

`trigger` 返回 Promise，**要 `await`** 才能读到更新后的 DOM（Vue 异步批量更新）。

## 测试 props、emits 与 v-model

```js
it('禁用状态不响应点击', async () => {
  const wrapper = mount(Counter, { props: { disabled: true } })
  await wrapper.get('button').trigger('click')
  expect(wrapper.emitted('increment')).toBeFalsy()
})
```

| 要测什么 | 怎么测 |
| --- | --- |
| props 影响渲染 | `mount(Comp, { props })` 后断言 DOM |
| emits 事件 | `wrapper.emitted('submit')` |
| v-model 更新 | 触发输入后断言 `update:modelValue` |
| 插槽内容 | `mount(Comp, { slots: { default: '文案' } })` |

## 测 Pinia 与异步组件

```js
import { createPinia, setActivePinia } from 'pinia'

beforeEach(() => setActivePinia(createPinia()))

it('加载笔记', async () => {
  const store = useNotesStore()
  vi.stubGlobal('fetch', vi.fn().mockResolvedValue({ json: async () => [{ id: 1, title: 'A' }] }))
  await store.load()
  expect(store.items).toHaveLength(1)
})
```

每个用例独立 Pinia 实例，避免状态互相污染（[测试独立性]({{ '/posts/se-testing-strategy/' | relative_url }})）。

## 质量门禁

```bash
npm run lint          # ESLint
npx vue-tsc --noEmit  # 类型检查
npm test -- --run     # 单元测试
npm run build         # 构建
```

接进 [GitHub Actions]({{ '/posts/github-actions-tutorial/' | relative_url }})：

```yaml
- run: npm ci
- run: npm run lint
- run: npx vue-tsc --noEmit
- run: npm test -- --run
- run: npm run build
```

[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})里"快的在前、CI 不可绕过"的原则同样适用。

## 构建与部署要点

- `npm run build` 产出 `dist/`，纯静态资源
- SPA 路由若用 History 模式，托管需配置 fallback（见[Vue Router]({{ '/posts/vue-router/' | relative_url }})）
- 静态资源带内容哈希，可长缓存；`index.html` 短缓存
- 产物体积分析用 `rollup-plugin-visualizer`，优先排查大依赖与未懒加载路由

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [TypeScript 与 Vue]({{ '/posts/vue-typescript/' | relative_url }}) |
| 卷三 · 本篇 | 测试与工程化 |
| 卷三 · 下一篇 | [实战：用 Vue 3 + Vite 做一个内容管理界面]({{ '/posts/vue-journey/' | relative_url }}) |
| 前置 | [JS 测试入门]({{ '/posts/javascript-testing/' | relative_url }}) · [Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }}) |
| 总览 | [Vue.js 学习路线总览]({{ '/posts/vue-roadmap/' | relative_url }}) |
| 导航页 | [Vue.js 系列]({{ '/vue/' | relative_url }}) |

## 踩坑与最佳实践

**`trigger` 后不 `await`**。DOM 还没更新就断言，测试假失败。

**用 class 名查元素**。重构样式就红，用文本/role。

**用例共享 Pinia 实例**。前一条的状态污染后一条。

**测试里发真实请求**。stub fetch，保证确定性与速度。

**只在本地跑测试**。接进 CI 才防得住回归。

## 小结

- Vue 组件测试用 `@vue/test-utils` + Vitest，测行为不测实现
- `trigger` 需 `await`；props/emits/slots/v-model 都有直接验证方式
- Pinia 每用例独立实例，外部请求 stub 掉
- lint + `vue-tsc` + 测试 + 构建接进 CI，构成不可绕过的质量门禁

最后一篇做一个完整实战，把前面十一篇串起来。

想深入的话，从这几个地方入手：

- [JavaScript 测试入门]({{ '/posts/javascript-testing/' | relative_url }})
- [CI/CD 流水线设计]({{ '/posts/se-cicd-pipeline/' | relative_url }})
