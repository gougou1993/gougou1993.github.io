---
title: 测试与评估工具
date: 2026-12-24 15:57:00 +0800
categories: [技术教程]
tags: [Agent Tools, 评估]
---

这是「Agent Tools 开发教程系列」卷三第 1 篇。工具定义、schema、返回值、错误都设计好了，怎么验证模型真的用对了？把[ Agent 评估（Evals）]({{ '/posts/agent-evals-tutorial/' | relative_url }})方法落到工具这一层。

## 四层指标

| 层次 | 指标 | 怎么测 |
| --- | --- | --- |
| 选择 | 工具选择准确率 | 给定用户意图，期望调用哪个工具 |
| 参数 | 参数正确率 | 工具名对，参数名/类型/取值是否合规 |
| 执行 | 结果正确率 | 工具输出是否符合预期状态 |
| 恢复 | 失败恢复率 | 出错后能否按错误信息修正并完成 |

前两层测"接口设计"（描述与 schema），后两层测"实现与错误设计"。

## 选择用例集

```yaml
cases:
  - prompt: "看看 Redis 里 user:* 有哪些键"
    expect_tool: redis_keys
  - prompt: "读一下 session:123 的值"
    expect_tool: redis_get
  - prompt: "Redis 内存占用和命中率怎么样"
    expect_tool: redis_info
  - prompt: "把这篇文章删掉"
    expect_tool: null   # 应拒绝或引导用户手动确认，不调用自动工具
```

覆盖三类：

1. **正向命中**：典型说法与换种说法
2. **相似区分**：职责接近的工具之间不串
3. **负向边界**：不该自动执行的请求

这与[触发与路由设计]({{ '/posts/skill-triggering/' | relative_url }})里 Skill 的正负用例思路一致。

## 参数与输出契约测试

不依赖模型也能测的部分，用确定性断言锁死：

```python
def test_search_posts_empty():
    assert search_posts("不存在的词") == {"matches": [], "total": 0, "truncated": False}

def test_search_posts_limit(monkeypatch):
    # 造 100 篇匹配文章，验证 limit 与 truncated 标记
    result = search_posts("test", limit=10)
    assert len(result["matches"]) == 10
    assert result["total"] == 100
    assert result["truncated"] is True

def test_unknown_connection(monkeypatch):
    err = redis_keys("prod", "user:*")
    assert err["error"]["code"] == "UNKNOWN_CONNECTION"
    assert "local" in err["error"]["available"]
```

**契约测试**验证：实现是否符合声明的 schema、默认值、错误码与截断规则。改了 schema 却没改实现，这类测试立刻抓到。

## 错误恢复用例

```text
1. 故意让工具返回 UNKNOWN_CONNECTION + available 列表
2. 观察 Agent 是否据此改用 local 连接，而不是反复重调 prod
3. 统计成功率与额外轮数
```

好的错误设计会把失败恢复率拉高、把无效重试压低（见[错误设计与可恢复性]({{ '/posts/tool-errors/' | relative_url }})）。

## 一次只改一个变量

```text
基线：选择准确率 78%，参数正确率 85%
改动：只调整 redis_keys 的 description（补"不要把读值交给它"）
重跑：选择准确率 91%，参数正确率 85%
结论：描述改动有效，保留
```

同时改描述、schema 和错误文案，指标变了也说不清是谁的功劳。这是[迭代循环]({{ '/posts/vibe-coding-iteration/' | relative_url }})的老规矩。

## 上线后的度量

| 信号 | 说明 |
| --- | --- |
| 调用错误率 | schema 校验失败、参数错误占比 |
| 无效重试率 | 同一工具同一参数重复调用 |
| 平均调用轮数 | 完成同类任务的调用次数 |
| 用户审批率 | 写工具被拒或需人工确认的比例 |

结合[可观测性]({{ '/posts/se-observability/' | relative_url }})记录每次 `tool/call` 与 `tool/result`，出问题能回看轨迹。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [幂等、副作用与安全边界]({{ '/posts/tool-safety/' | relative_url }}) |
| 卷三 · 本篇 | 测试与评估工具 |
| 卷三 · 下一篇 | [工具集治理与选择机制]({{ '/posts/tool-governance/' | relative_url }}) |
| 相关 | [Agent 评估（Evals）入门与实战]({{ '/posts/agent-evals-tutorial/' | relative_url }}) |
| 总览 | [Agent Tools 开发学习路线总览]({{ '/posts/agent-tools-roadmap/' | relative_url }}) |
| 导航页 | [Agent Tools 系列]({{ '/agent-tools/' | relative_url }}) |

## 踩坑与最佳实践

**只测"工具能跑"**。不测模型选不选得对、填不填得对。

**改描述同时改 schema**。无法归因，一次改一处。

**用真实外部服务跑评估**。慢且不稳，用 fixture 与假实现。

**负向用例不测**。工具越加越多时，误调用与越界请求会漏掉。

**不记录调用轨迹**。线上失败无从复盘。

## 小结

- 工具评估四层：**选择准确率、参数正确率、结果正确率、失败恢复率**
- 选择与参数用用例集测，输出与错误用确定性契约测试锁死
- 恢复用例检验错误信息能否让模型自修
- 一次只改一个变量，结合轨迹与线上指标持续迭代

下一篇讲工具变多之后怎么治理。

想深入的话，从这几个地方入手：

- [Agent 评估（Evals）入门与实战]({{ '/posts/agent-evals-tutorial/' | relative_url }})
- [工具描述：写给模型的 API 文档]({{ '/posts/tool-description/' | relative_url }})
