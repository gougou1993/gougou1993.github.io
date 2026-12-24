---
title: JavaScript 测试入门
date: 2026-12-24 13:04:00 +0800
categories: [技术教程]
tags: [JavaScript, 测试, Vitest]
---

这是「JavaScript 教程系列」卷四第 3 篇。前面[并发实战]({{ '/posts/javascript-concurrency-tool/' | relative_url }})里用 `assert` 写过几条验证，那是测试的最小形态。这篇系统讲单元测试、mock、异步测试，以及用 Vitest 组织测试套件。

## 为什么写测试

- **防回归**：改一处代码，立刻知道有没有弄坏别处
- **可执行的文档**：测试用例比注释更准确地说明"这个函数该怎么用"
- **敢于重构**：有测试兜底，改结构时不用战战兢兢
- **设计反馈**：一个函数难测，往往说明它职责太杂、耦合太重

## 第一个测试

用 Vitest（与 Vite 同生态，配置几乎零成本）：

```bash
npm install -D vitest
```

`math.js` 与 `math.test.js`：

```js
// math.js
export function add(a, b) { return a + b }

// math.test.js
import { describe, it, expect } from 'vitest'
import { add } from './math.js'

describe('add', () => {
  it('正数相加', () => {
    expect(add(1, 2)).toBe(3)
  })
  it('支持负数', () => {
    expect(add(-1, 1)).toBe(0)
  })
})
```

运行：

```bash
npx vitest run       # 跑一次（CI 用）
npx vitest           # 监听模式，改文件自动重跑
```

## 常用断言

```js
expect(value).toBe(3)                // 严格相等 ===
expect(obj).toEqual({ a: 1 })        // 深度相等
expect(arr).toContain('js')          // 包含元素
expect(fn).toThrow(Error)            // 抛错
expect(() => fn()).not.toThrow()     // 不抛错
expect(mock).toHaveBeenCalledWith(1) // mock 调用参数
expect(n).toBeGreaterThan(0)
```

`toBe` 用 `Object.is`，比较对象要用 `toEqual`。

## 异步测试

`it` 的回调可以是 `async`：

```js
it('并发池遵守上限', async () => {
  let active = 0
  let max = 0
  await mapWithConcurrency([1, 2, 3, 4, 5], 2, async () => {
    active++
    max = Math.max(max, active)
    await new Promise(r => setTimeout(r, 10))
    active--
  })
  expect(max).toBeLessThanOrEqual(2)
})
```

测试超时、取消：

```js
it('取消时抛 AbortError', async () => {
  const controller = new AbortController()
  controller.abort()
  await expect(fetchWithRetry('/api', { signal: controller.signal }))
    .rejects.toMatchObject({ name: 'AbortError' })
})
```

## Mock 与 Stub

测试不该依赖真实网络、数据库或时钟。用 `vi.fn()` / `vi.mock()` 替换外部依赖：

```js
import { vi, it, expect } from 'vitest'

it('请求失败时重试', async () => {
  const fetchMock = vi.fn()
    .mockRejectedValueOnce(new Error('network'))
    .mockResolvedValueOnce({ ok: true, json: async () => ({ id: 1 }) })

  const data = await fetchWithRetry('/api', { fetchImpl: fetchMock })
  expect(fetchMock).toHaveBeenCalledTimes(2)
  expect(data).toEqual({ id: 1 })
})
```

> 上面的 `fetchImpl` 体现了**依赖注入**的价值：把 `fetch` 当参数传入，测试就能注入假实现，不必 mock 全局对象。写函数时顺手留这个口子，测试会轻松很多。

控制时间用 `vi.useFakeTimers()`：

```js
vi.useFakeTimers()
const p = withTimeout(slowPromise, 1000)
vi.advanceTimersByTime(1000)
await expect(p).rejects.toThrow('超时')
vi.useRealTimers()
```

## 测试金字塔

```text
        ┌───────────┐
        │  E2E 测试  │  少、慢、贵（真实浏览器全流程）
        ├───────────┤
        │ 集成测试   │  中（多模块协作）
        ├───────────┤
        │ 单元测试   │  多、快、便宜（单个函数/模块）
        └───────────┘
```

日常重点写单元测试和关键路径的集成测试；E2E 留给用户最核心的几条链路（登录、下单、发布）。

## 好测试的特征

- **确定性**：不依赖当前时间、随机数、真实网络、执行顺序
- **独立**：每个用例能单独跑，Setup 与 Teardown 干净
- **测行为不测实现**：断言输出结果，而不是内部怎么算出来的
- **名字说清场景**：`"并发池遵守上限"` 比 `"test 1"` 有用得多
- **覆盖边界**：空输入、null、超长、失败路径，别只测 happy path

## 与 Evals 的关系

[Agent 评估（Evals）]({{ '/posts/agent-evals-tutorial/' | relative_url }})和单元测试思路相通，只是对象从确定性函数换成了概率性的 Agent：

| | 单元测试 | Agent Evals |
| --- | --- | --- |
| 对象 | 纯函数、模块 | 模型 + 工具 + 循环 |
| 判定 | 精确断言 | 断言 + 裁判 + 人工 |
| 重点 | 正确性、回归 | 成功率、成本、轨迹 |

确定性越强的部分，越该用单元测试锁死；剩下的不确定性才交给 Evals。把两者结合，可靠性才有保障。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [构建工具：Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }}) |
| 卷四 · 本篇 | JavaScript 测试入门 |
| 卷四 · 下一篇 | 代码规范与质量工具（待发布） |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**测试依赖真实时间/网络/随机**。结果忽好忽坏，用 fake timer 与 mock。

**断言内部实现细节**。一重构就全红，应断言行为。

**只测正常路径**。边界与错误场景才是 bug 高发区。

**测试之间共享可变状态**。用例顺序一变就挂，每个用例独立准备数据。

**把 `toBe` 用于对象比较**。引用不同必失败，用 `toEqual`。

**不把测试接进 CI**。写了不跑等于没写（下篇讲 CI 集成）。

## 小结

测试的核心是**用确定性断言锁住行为**：

- Vitest 提供 `describe` / `it` / `expect`，`npm install -D vitest` 即可上手
- 异步测试用 `async` 回调与 `.rejects`；外部依赖用 `vi.fn()` / `vi.mock()` 或依赖注入替换
- 测试金字塔：多写快而便宜的单元测试，关键链路补集成与 E2E
- 好测试确定、独立、测行为、覆盖边界

下一篇把测试、格式化、lint 接进 GitHub Actions，形成提交即检查的流水线。

想深入的话，从这几个地方入手：

- [Vitest 官方文档](https://vitest.dev/guide/)
- [MDN：测试 your code](https://developer.mozilla.org/zh-CN/docs/Learn/JavaScript/Client-side_web_APIs/Testing)
- [Testing Library](https://testing-library.com/)——面向 DOM 的测试工具
