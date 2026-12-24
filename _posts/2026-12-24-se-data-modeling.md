---
title: 数据建模与数据库设计基础
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, 数据库, 数据建模]
---

这是「软件工程教程系列」卷二收官篇。代码可以重构，数据结构改起来代价却大得多——迁移数据、兼容旧版本、停服窗口，样样麻烦。所以**数据建模值得在动手前多想一步**。

## 从业务概念到实体

建模从业务语言出发，而不是先建表：

```text
用户(User) 写了 多篇文章(Post)
文章(Post) 属于 一个分类(Category)，可以有 多个标签(Tag)
```

对应实体与关系：

| 关系 | 基数 | 实现 |
| --- | --- | --- |
| User → Post | 1 : N | `posts` 表加 `user_id` 外键 |
| Post → Category | N : 1 | `posts` 表加 `category_id` |
| Post ↔ Tag | M : N | 中间表 `post_tags(post_id, tag_id)` |

一对多在外键放在"多"的一边；多对多拆关联表。这是关系建模的骨架。

## 范式与反范式

| 范式 | 要求 | 解决 |
| --- | --- | --- |
| 1NF | 字段原子，不存逗号分隔列表 | 避免解析字符串、无法索引 |
| 2NF | 非主键字段完全依赖主键 | 避免部分依赖冗余 |
| 3NF | 非主键字段不传递依赖主键 | 避免一处改多处 |

**默认设计到第三范式（3NF）**：每份事实只存一处，更新一致、冗余少。

反范式是有意识的取舍：为读性能复制少量字段（如文章列表冗余 `author_name` 避免每次 join），代价是写入时要同步维护、可能产生不一致。

> 先规范化，再在**有实测证据**时局部反范式。别一开始就为假想性能牺牲一致性。

## 字段设计要点

| 要点 | 说明 |
| --- | --- |
| 主键 | 稳定、不复用、不承载业务含义（用自增 ID 或 UUID） |
| 非空约束 | 业务上必填的字段设 `NOT NULL`，别把所有列都设可空 |
| 时间 | 统一 UTC 存储，带时区；记录 `created_at` / `updated_at` |
| 金额 | 用 `DECIMAL` 或最小货币单位整数，绝不用浮点 |
| 枚举 | 用受控字符串或查表，别靠魔法数字 |
| 状态 | 显式状态字段 + 允许的流转规则，别用多个布尔标志拼状态 |

```sql
CREATE TABLE posts (
  id          BIGINT PRIMARY KEY,
  user_id     BIGINT NOT NULL REFERENCES users(id),
  title       VARCHAR(200) NOT NULL,
  status      VARCHAR(20) NOT NULL DEFAULT 'draft',
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_posts_user_created ON posts(user_id, created_at DESC);
```

## 索引：查询速度与写入代价

索引让查询快，但每次写入都要维护，且占磁盘。

| 场景 | 索引 |
| --- | --- |
| 按 `user_id` 查 + 按时间排序 | 联合索引 `(user_id, created_at DESC)` |
| 唯一约束（邮箱、slug） | 唯一索引 |
| 全文搜索 | 全文索引或专用搜索引擎 |

联合索引遵循**最左前缀**原则：`(a, b)` 能加速 `WHERE a=?` 和 `WHERE a=? AND b=?`，但不能单独加速 `WHERE b=?`。

别给每列都建索引。**用 `EXPLAIN` 看真实执行计划**，为慢查询加索引，而不是凭感觉。

## 迁移：让结构变化可追踪

数据库结构变更通过**迁移脚本**管理，每行一个版本、可重放、可回滚：

```sql
-- 20261224_add_post_status.sql
ALTER TABLE posts ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'draft';
```

安全变更原则（不停服兼容）：

```text
1. 加 nullable 新列（老代码不感知）
2. 双写新旧字段 + 回填历史数据
3. 读切到新字段
4. 确认无误后删旧列
```

**一次部署只做一步**，避免"代码已上线、表结构还没改"或反向不兼容。直接 `DROP COLUMN` 或改列类型，往往会导致旧版本代码在滚动发布期间崩溃。

## 事务与一致性

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

事务保证原子性：要么全成，要么全撤销。

- 跨表强一致操作放同一事务
- 事务尽量短，别在事务里做 HTTP 请求等慢操作
- 跨服务的资金类操作需要专门的分布式方案（如 Saga / 幂等 + 对账），别指望普通事务

## 关系型 vs 文档型

| | 关系型（PostgreSQL/MySQL） | 文档型（MongoDB） |
| --- | --- | --- |
| 结构 | Schema 固定、强一致 | 灵活、嵌套文档 |
| 关联 | Join 强 | 需嵌入或应用层组装 |
| 事务 | 成熟 | 支持但模型不同 |
| 适合 | 业务系统、财务、结构化查询 | 内容管理、日志、快速变化的结构 |

默认选关系型；有明确文档模型优势再用文档型。本站的 Jekyll 文章就是文件即文档的简单例子，不需要数据库。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [API 设计]({{ '/posts/se-api-design/' | relative_url }}) |
| 卷二 · 本篇 | 数据建模与数据库设计基础 |
| 卷三 · 下一篇 | [测试策略与测试金字塔]({{ '/posts/se-testing-strategy/' | relative_url }}) |
| 总览 | [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }}) |
| 导航页 | [软件工程系列]({{ '/se/' | relative_url }}) |

> 卷二「设计与架构」五篇到此完成。卷三进入质量与验证。

## 踩坑与最佳实践

**把列表塞进单个字段**（逗号分隔标签）。违反 1NF，无法查询与索引，拆关联表。

**所有列都可空**。业务必填就加 `NOT NULL`，把约束交给数据库。

**金额用 float**。精度误差，用 `DECIMAL` 或整数分。

**凭感觉建一堆索引**。用 `EXPLAIN` 定位慢查询再建。

**直接改列或删列**。按"加列 → 双写 → 切换 → 清理"渐进迁移。

**主键用业务字段**（如身份证号、邮箱）。业务会变，用无意义代理键。

## 小结

- 从业务概念推实体与关系：1:N 外键放"多"侧，M:N 拆关联表
- 默认 3NF，反范式只在有实测性能证据时局部使用
- 字段设计注意非空、UTC 时间、`DECIMAL` 金额与显式状态
- 索引按真实查询建，联合索引遵循最左前缀
- 结构变更用可追踪的渐进迁移，避免滚动发布期间不兼容

卷二把"怎么设计"讲完，卷三开始讲"怎么验证设计对了"。

想深入的话，从这几个地方入手：

- [Use The Index, Luke!](https://use-the-index-luke.com/)
- [Database Migrations 实践](https://docs.djangoproject.com/en/stable/topics/migrations/)
- [PostgreSQL 文档：数据类型与索引](https://www.postgresql.org/docs/current/)
