---
title: 可测性设计
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, 可测性, 设计]
---

这是「软件工程教程系列」卷三第 2 篇。经常听到"这段代码没法测"，多半不是测试工具不够，而是设计把外部依赖、时间和状态硬焊死在了里面。**可测性不是事后加的，是设计时顺手留下的口子。**

## 为什么"难测"是设计信号

```python
# ❌ 难测：直接连数据库、读时钟、发邮件、读全局配置
def create_order(user_id, amount):
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    if datetime.now() > DEADLINE:
        raise Error("已截止")
    db.execute("INSERT INTO orders ...")
    send_email(user.email, "下单成功")
```

要测这个函数，得起数据库、控制时钟、拦截邮件——每一步都慢且脆弱。

根本原因：**它同时做了业务决策与四个外部 I/O**，违反了[单一职责]({{ '/posts/se-design-principles/' | relative_url }})。

## 手段一：纯函数承载核心逻辑

把决策抽成无副作用的函数：

```python
def can_create_order(user, amount, now):
    if not user.active:
        return False, "用户未激活"
    if now > DEADLINE:
        return False, "已截止"
    if amount <= 0:
        return False, "金额无效"
    return True, ""
```

纯函数给定输入必得同样输出，不读时钟、不碰网络、不改全局状态——**测试只需一行断言**，还能穷举边界。

外层编排函数负责取数据、调纯函数、执行副作用：

```python
def create_order(user_id, amount, *, repo, notifier, clock):
    user = repo.get_user(user_id)
    ok, reason = can_create_order(user, amount, clock())
    if not ok:
        raise ValueError(reason)
    order = repo.save_order(user_id, amount)
    notifier.send(user.email, "下单成功")
    return order
```

## 手段二：依赖注入

外部依赖通过参数传入，不在函数内部硬创建（呼应[依赖倒置]({{ '/posts/se-design-principles/' | relative_url }})）：

```python
# ❌ 内部写死实现
def sync():
    client = HttpApiClient()   # 测试时没法替换

# ✅ 从外部注入
def sync(client: ApiClient):
    return client.fetch()
```

测试时传入假实现：

```python
class FakeClient:
    def fetch(self):
        return [{"id": 1}]

def test_sync():
    assert sync(FakeClient()) == [{"id": 1}]
```

不需要 patch 全局对象，也不需要起真实服务。

## 手段三：把时间当参数

时间是最常见的隐性依赖：

```python
# ❌ 直接读系统时钟
def is_expired(token):
    return token.expires_at < datetime.now()

# ✅ 时钟由调用方传入
def is_expired(token, now):
    return token.expires_at < now
```

测试直接传固定时间，边界（恰好等于过期时间）一测就准。需要整段逻辑用时钟时，注入 `clock: Callable[[], datetime]`。

## 手段四：接口隔离与可替换边界

在真正会变的边界留抽象（存储、网络、消息队列、文件系统），别在纯计算逻辑里到处套接口：

```text
┌──────────────────────────────┐
│ 纯业务逻辑（无需 mock）        │
└──────────────┬───────────────┘
               │ 接口边界
┌──────────────▼───────────────┐
│ 数据库 / HTTP / 文件系统 / 时钟 │ ← 可替换假实现
└──────────────────────────────┘
```

判断标准：**这个依赖在测试里会不会慢、不稳定或不可控？** 会才抽接口，不会就别多此一举。

## 可测性反模式

| 反模式 | 问题 | 改法 |
| --- | --- | --- |
| 直接 `new` 外部客户端 | 无法替换 | 注入依赖 |
| 模块级全局可变状态 | 测试互相污染 | 显式传状态 |
| 函数里读 `datetime.now()` | 时间不可控 | 时间作参数 |
| 私有方法藏核心逻辑 | 只能绕着测 | 提成纯函数 |
| 过长函数混合 I/O 与计算 | 必须起全套环境 | 拆分职责 |

## 与 TDD 的关系

TDD（测试驱动开发）的循环是：写失败测试 → 写最小实现 → 重构。

它最大的收益其实不是"先写测试"，而是**强迫你先想清楚输入输出与边界**，从而自然产出可测接口。

但 TDD 有成本：探索性原型、UI 微调、一次性脚本里收益不高。**在核心业务规则与易错模块上用，比全盘 TDD 更务实。**

## 实战：把不可测改成可测

```python
# 改造前：无法脱离真实 HTTP 与时钟
def fetch_active_coupons():
    resp = httpx.get("https://api.example.com/coupons")
    now = datetime.now()
    return [c for c in resp.json() if c["expires_at"] > now.isoformat()]

# 改造后：纯筛选 + 注入依赖
def filter_active_coupons(coupons, now):
    return [c for c in coupons if c["expires_at"] > now]

def fetch_active_coupons(client, clock):
    resp = client.get("/coupons")
    return filter_active_coupons(resp.json(), clock())
```

`filter_active_coupons` 是纯函数、边界清晰、测试极快；`fetch_active_coupons` 的 orchestration 可用假 client 与固定 clock 测。两种测试都不碰网络与真实时间。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [测试策略与测试金字塔]({{ '/posts/se-testing-strategy/' | relative_url }}) |
| 卷三 · 本篇 | 可测性设计 |
| 卷三 · 后续 | [集成与 E2E]({{ '/posts/se-integration-e2e/' | relative_url }}) · [代码审查]({{ '/posts/se-code-review/' | relative_url }}) |
| 总览 | [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }}) |
| 导航页 | [软件工程系列]({{ '/se/' | relative_url }}) |

## 踩坑与最佳实践

**到处套接口"为了方便测试"**。只在慢、不稳定、不可控的依赖边界留口子。

**把时钟藏在函数内部**。时间作参数，边界测试立刻变简单。

**依赖全局可变状态**。测试顺序一变就挂，显式传状态。

**为测试把所有私有方法公开**。更好的是把核心逻辑提成纯函数，而不是暴露内部。

**全盘 TDD**。核心规则用，探索性代码不必。

## 小结

可测性设计的核心：**让决策成为纯函数，让外部依赖从外部注入**。

- 纯函数承载业务规则，测试快、稳、可穷举边界
- 依赖注入（存储、HTTP、时钟、通知）隔离慢与不稳定
- 只在真实边界留抽象，别过度接口化
- 难测往往是设计信号：职责混杂、依赖写死、全局状态
- TDD 的最大价值是逼出清晰接口，按场景使用而非教条

下一篇往上走：集成测试与端到端测试怎么写得稳定又有价值。

想深入的话，从这几个地方入手：

- [Dependency Injection 原则](https://martinfowler.com/articles/injection.html)
- [Pure Functions 与可测性](https://en.wikipedia.org/wiki/Pure_function)
- [测试策略与测试金字塔]({{ '/posts/se-testing-strategy/' | relative_url }})
