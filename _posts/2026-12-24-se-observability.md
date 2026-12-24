---
title: 可观测性：日志、指标与追踪
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, 可观测性, 运维]
---

这是「软件工程教程系列」卷四第 3 篇。上线之后，系统内部发生了什么全靠可观测性回答。没有它，故障定位只能靠猜，灰度发布也无从判断。

## 三个支柱

| 支柱 | 回答什么 | 例子 |
| --- | --- | --- |
| 日志（Logs） | 某个具体事件发生了什么 | "用户 42 下单失败：库存不足" |
| 指标（Metrics） | 整体趋势与数量 | 每分钟错误率、P95 延迟、QPS |
| 追踪（Traces） | 一次请求跨服务的完整路径 | 网关 → 订单 → 库存 → 支付，各耗时多少 |

类比：指标是仪表盘，日志是行车记录仪，追踪是沿途监控回放。三者互补，缺一不可。

## 日志：结构化、可检索

```python
# ❌ 拼字符串，机器难解析
logger.info(f"user {uid} order {oid} failed: {reason}")

# ✅ 结构化日志
logger.info("order_failed", extra={
    "user_id": uid, "order_id": oid, "reason": reason, "request_id": rid,
})
```

输出 JSON 行，便于采集与查询：

```json
{"time":"2026-12-24T14:49:00+08:00","level":"INFO","event":"order_failed","user_id":42,"order_id":1001,"request_id":"req_abc"}
```

要点：

- **带 `request_id` / `trace_id`**：把同一次请求的所有日志串起来
- **分级别**（DEBUG/INFO/WARN/ERROR），生产默认 INFO 以上
- **不记敏感信息**：密码、token、身份证、完整银行卡绝不进日志
- **异常记堆栈**：`logger.exception(...)` 比只记 `str(e)` 有用得多（见[Python 异常处理]({{ '/posts/python-errors/' | relative_url }})）

## 指标：四个黄金信号

Google SRE 提出的四个黄金信号，适用于绝大多数服务：

| 信号 | 含义 | 例子 |
| --- | --- | --- |
| 延迟（Latency） | 请求耗时分布 | P50 / P95 / P99，别只看平均值 |
| 流量（Traffic） | 请求量 | QPS、每秒消息数 |
| 错误（Errors） | 失败比例 | 5xx 率、业务失败率 |
| 饱和度（Saturation） | 资源使用程度 | CPU、内存、连接池、队列长度 |

**平均值会掩盖长尾**：平均 100ms 但 P99 是 5 秒，说明 1% 用户极慢。看分位数。

指标类型：计数器（只增，如请求总数）、仪表（瞬时值，如内存）、直方图（分布，如延迟）。

## 追踪：跨服务定位

一次请求经过多个组件时，用唯一的 `trace_id` 串起每个 span（一段耗时）：

```text
trace_id=abc
├─ gateway          2ms
├─ order-service    120ms
│   ├─ db.query      15ms
│   └─ inventory API 95ms   ← 瓶颈在这
└─ notifier         8ms
```

没有追踪时，只能逐个服务翻日志对时间；有追踪则一眼看出慢在哪一段。OpenTelemetry 是当前跨语言的事实标准。

## 告警：只对需要人行动的事报警

告警疲劳是可观测性最常见的失败：

| 别这样 | 这样 |
| --- | --- |
| CPU > 80% 就告警（可能正常批处理） | 错误率持续 5 分钟 > 1% |
| 每台机器单独告警 | 按服务整体 SLO 告警 |
| 每个小波动都发通知 | 分级：值班立刻处理 / 工作时间看 |
| 告警没写处理步骤 | 每条告警附 runbook 链接 |

**基于用户可感知的症状告警**（错误率、延迟、功能不可用），而不是内部资源指标；资源指标用于排查，不一定直接叫人。

### SLI / SLO / SLA

| 术语 | 含义 |
| --- | --- |
| SLI | 服务等级指标，如"请求成功率" |
| SLO | 内部目标，如"成功率 ≥ 99.9%" |
| SLA | 对用户的承诺，违约有后果 |

SLO 是告警与发布决策的基准：错误预算还没耗尽，可以继续发版；快耗完了就放缓节奏修稳定性。

## 与调试的区别

| | 调试 | 可观测性 |
| --- | --- | --- |
| 时机 | 已知问题，本地复现 | 未知问题，生产环境 |
| 对象 | 单进程、当前状态 | 分布式、历史数据 |
| 手段 | 断点、pdb、DevTools | 日志、指标、追踪 |

本地调试看[ DSH 调试]({{ '/posts/dsh-debugging/' | relative_url }})与[ CSS 性能调试]({{ '/posts/css-performance/' | relative_url }})；生产定位靠可观测性。

## 本站的轻量实践

本站没有 Prometheus 或 APM，但已有可观测性的雏形：

- **日志**：GitHub Actions 每一步的构建与 htmlproofer 输出
- **指标**：GoatCounter 统计页面浏览量（见[ GitHub Pages 教程]({{ '/posts/github-pages-tutorial/' | relative_url }})相关配置）
- **追踪**：Actions 运行记录标明哪次提交、哪个 job 成功或失败
- **告警**：部署失败时 GitHub 通知

**小规模项目不需要重型栈，但"出了问题能查到"这条底线要有。**

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [部署策略与回滚]({{ '/posts/se-deployment/' | relative_url }}) |
| 卷四 · 本篇 | 可观测性：日志、指标与追踪 |
| 卷四 · 下一篇 | [重构、技术债与依赖安全]({{ '/posts/se-refactoring/' | relative_url }}) |
| 总览 | [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }}) |
| 导航页 | [软件工程系列]({{ '/se/' | relative_url }}) |

## 踩坑与最佳实践

**日志里记密码/token**。严格脱敏，密钥不进日志。

**只看平均延迟**。看 P95/P99 分位数。

**告警太多没人看**。基于用户症状与 SLO 告警，附处理步骤。

**没有 request_id 串日志**。分布式排查寸步难行。

**先上灰度再建指标**。可观测性是灰度的前提。

**每条日志都打 ERROR**。级别混乱等于没有级别。

## 小结

可观测性让系统"开口说话"：

- **日志**记录具体事件，结构化 + `request_id` + 脱敏
- **指标**看趋势，四个黄金信号（延迟、流量、错误、饱和度）与分位数
- **追踪**串起跨服务请求路径，定位瓶颈
- **告警**基于用户可感知症状与 SLO，只对需要行动的事报
- 按规模选工具：本站靠 Actions 日志 + GoatCounter 就够，大系统再上 OpenTelemetry

最后一篇收尾：系统跑起来之后，怎么持续偿还技术债、保持依赖安全。

想深入的话，从这几个地方入手：

- [Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [OpenTelemetry 文档](https://opentelemetry.io/docs/)
- [Prometheus 文档](https://prometheus.io/docs/introduction/overview/)
