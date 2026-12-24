---
title: 集成测试与端到端测试
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, 集成测试, E2E]
---

这是「软件工程教程系列」卷三第 3 篇。单元测试保证零件对了，但零件装在一起能不能工作，要靠集成测试；用户从入口走到结果是否顺畅，要靠端到端测试。这两层更容易不稳定，也更需要设计。

## 集成测试：验证组件协作

集成测试检查**模块之间的契约是否成立**：

- 代码 ↔ 数据库：查询、约束、迁移是否正确
- 代码 ↔ 外部 API：请求格式、响应解析、错误码处理
- 代码 ↔ 消息队列：发布与消费是否对得上
- 多个内部模块：编排流程是否正确

```python
def test_save_and_query_order(tmp_db):
    repo = OrderRepo(tmp_db)
    repo.save(Order(id=1, amount=100))
    assert repo.get(1).amount == 100
```

它不像单元测试那样全靠 mock，也不像 E2E 那样拉起整个系统——**用真实数据库但隔离环境**，是性价比很高的一层。

### 测试环境隔离

| 手段 | 说明 |
| --- | --- |
| 内存数据库 | SQLite `:memory:`，快，但与生产引擎有差异 |
| 容器数据库 | Testcontainers 起真实 PostgreSQL，最接近生产 |
| 独立测试库 | CI 建专用 schema/DB，每用例事务回滚 |
| 假服务器 | `httpx.MockTransport` / WireMock 模拟外部 HTTP |

原则：**每个用例独立、自动清理、不碰生产数据**。用 `tmp_path`、事务回滚或容器生命周期保障。

### 外部 API 怎么测

- 用录制的响应或契约 fixture，不依赖第三方在线
- 同时测成功、超时、4xx、5xx 与畸形响应
- 关键集成可加少量契约测试，验证对方没改字段

## 端到端测试：验证用户旅程

E2E 从真实入口出发，走完整流程：

```text
打开页面 → 填表 → 提交 → 校验结果 → 查数据库/页面展示
```

工具常见 Playwright、Cypress、Selenium。一个最小例子（Playwright 风格）：

```js
import { test, expect } from '@playwright/test'

test('发布一篇文章', async ({ page }) => {
  await page.goto('/login')
  await page.fill('input[name=user]', 'tester')
  await page.fill('input[name=pass]', 'secret')
  await page.click('button[type=submit]')

  await page.goto('/posts/new')
  await page.fill('input[name=title]', 'E2E 测试文章')
  await page.fill('textarea[name=body]', '正文')
  await page.click('button:has-text("发布")')

  await expect(page.getByText('E2E 测试文章')).toBeVisible()
})
```

E2E 的价值是**发现跨层断裂**：前端字段改名、后端路由变更、权限中间件漏配——单测都不一定抓得到。

## E2E 为什么容易脆

| 问题 | 表现 | 对策 |
| --- | --- | --- |
| 依赖时序 | 页面没加载完就点 | 用自动等待的断言，别 `sleep` |
| 依赖不稳定选择器 | 改个 class 就全红 | 用语义化定位（role、label、data-testid） |
| 依赖真实外部服务 | 第三方挂了导致误报 | 外部依赖用 stub |
| 测试数据污染 | 多次跑互相影响 | 每用例独立账号/数据，自动清理 |
| 跑得慢 | 几十分钟没人愿意跑 | 只覆盖核心旅程，其余下沉到集成层 |

**别用固定等待 `sleep(2)`**，用 Playwright 的 `expect(...).toBeVisible()` 这类自动重试断言，既快又稳。

## 该测多少 E2E

原则：**覆盖用户最值钱的一两条主干链路**，其余交给集成与单元测试。

以本站为例，真正值得 E2E 的可能是：

- push 后构建 → 部署 → 文章可访问（其实由 CI + htmlproofer 覆盖）
- 文章页评论框能加载、浏览量脚本存在

而"某个 CSS 颜色对不对"绝对不该写 E2E。

## 测试数据管理

| 策略 | 适合 |
| --- | --- |
| 每个用例自建数据 | 最独立，推荐 |
| 共享 fixture + 只读 | 快，但用例不能改数据 |
| 工厂函数生成 | `make_user(active=True)`，按需造数据 |
| 固定种子快照 | 需复杂初始状态时 |

**避免依赖执行顺序**。用例能单独跑、乱序跑，才不会在 CI 并行时莫名失败。

## 稳定性治理

一旦出现 flaky 测试：

1. 先复现并定位真正原因（时序？数据？外部？）
2. 修根因，不要简单加重试次数掩盖
3. 修不了就隔离或移除，别让它污染整套测试的可信度

CI 里可记录 flaky 率作为质量信号。一套"偶尔红一下"的测试，比没有测试更伤团队效率。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [可测性设计]({{ '/posts/se-testability/' | relative_url }}) |
| 卷三 · 本篇 | 集成测试与端到端测试 |
| 卷三 · 后续 | [代码审查]({{ '/posts/se-code-review/' | relative_url }}) · [质量门禁]({{ '/posts/se-quality-gates/' | relative_url }}) |
| 总览 | [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }}) |
| 导航页 | [软件工程系列]({{ '/se/' | relative_url }}) |

## 踩坑与最佳实践

**用 `sleep` 等页面加载**。用自动等待断言。

**CSS class 当选择器**。用语义化定位或 `data-testid`。

**E2E 覆盖所有细节**。慢且脆，只跑核心旅程。

**测试共享可变数据**。并行执行必炸，每用例独立。

**靠加 retry 掩盖 flaky**。定位并修根因。

**集成测试连生产库**。严格隔离，自动清理。

## 小结

- 集成测试验证组件协作（数据库、外部 API、模块编排），用隔离的真实环境
- E2E 验证完整用户旅程，只覆盖最核心链路
- 外部依赖用 stub / fixture，不依赖第三方在线
- 稳定性靠自动等待、语义化定位、独立数据与自动清理
- flaky 测试要修根因，不能靠重试掩盖

有测试之后，还需要人的判断——下一篇讲代码审查。

想深入的话，从这几个地方入手：

- [Playwright 文档](https://playwright.dev/)
- [Testcontainers](https://testcontainers.com/)
- [Martin Fowler: Integration Tests](https://martinfowler.com/bliki/IntegrationTest.html)
