---
title: 错误设计与可恢复性
date: 2026-12-24 15:57:00 +0800
categories: [技术教程]
tags: [Agent Tools, 错误处理]
---

这是「Agent Tools 开发教程系列」卷二第 3 篇。工具出错不可避免，关键是**错误信息能不能让 Agent 自己纠正下一次调用**。裸堆栈或静默吞错，都会让循环空转。

## 错误是给模型看的反馈

```text
❌ Error: 500
❌ Error: something went wrong
❌ ""（静默吞掉，返回空）

✅ 连接 "prod" 不存在。可用连接：local、staging。请改用已有连接名，或先用 redis_test 测试连通性。
```

可恢复错误三要素：

| 要素 | 作用 |
| --- | --- |
| 稳定 `code` | 程序化分支，不依赖文案 |
| 可读 `reason` | 模型理解并修正 |
| 下一步建议 | 告诉可用选项或修复路径 |

## 稳定错误码

```json
{
  "error": {
    "code": "UNKNOWN_CONNECTION",
    "message": "连接 prod 不存在",
    "available": ["local", "staging"]
  }
}
```

`code` 用大写下划线常量，跨版本稳定；文案可以本地化或调整，但 `code` 不变。调用方按 `code` 分支，模型按 `message` 与 `available` 修正。这与[ API 设计]({{ '/posts/se-api-design/' | relative_url }})和[软件工程代码审查]({{ '/posts/se-code-review/' | relative_url }})里"稳定错误码"的原则一致。

## 常见错误分类

| 类别 | code 示例 | 是否可重试 |
| --- | --- | --- |
| 参数错误 | `INVALID_ARGS`、`UNKNOWN_CONNECTION` | 模型修正参数后可重试 |
| 资源不存在 | `NOT_FOUND` | 通常不重试，换目标 |
| 权限拒绝 | `PERMISSION_DENIED` | 不重试，需授权 |
| 瞬时故障 | `TIMEOUT`、`RATE_LIMITED` | 退避后重试 |
| 内部错误 | `INTERNAL_ERROR` | 有限重试，否则中止 |

**不是所有错误都该自动重试**：参数错误重试一百次还是错；权限拒绝重试是绕过边界。

## 保留异常链

```python
try:
    data = json.loads(path.read_text(encoding="utf-8"))
except json.JSONDecodeError as exc:
    raise ToolError("INVALID_CONFIG", f"配置文件不是合法 JSON：{path}") from exc
```

`raise from exc` 保留原始异常供日志排查，同时给模型一个干净的、不含内部堆栈的错误消息。**不要直接把完整堆栈回灌进上下文**：既泄露路径与细节，又占 token、干扰推理。

## 取消与超时

- 长执行要接受 `signal` / `AbortSignal`，取消时让 `AbortError` / `CancelledError` 原样传播
- 工具内设超时，别让一次调用挂死整个 Agent 循环
- 超时错误带明确 code（`TIMEOUT`），让上层决定是否缩短任务或换方案

见[异步编程：asyncio]({{ '/posts/python-asyncio/' | relative_url }})与[并发实战]({{ '/posts/javascript-concurrency-tool/' | relative_url }})里的取消实现。

## 禁止静默吞错

```python
# ❌
try:
    do_work()
except Exception:
    pass

# ✅ 三选一
# 1. 恢复：给默认值或降级路径，并标注 degraded
# 2. 包装重抛：raise ToolError("...", "...") from exc
# 3. 顶层兜底：记录日志并向用户报告
```

静默吞错最危险：模型以为成功，继续基于错误状态推理，几步之后才以更诡异的方式崩掉，排查成本倍增。

## 错误信息的安全边界

- 不泄露密钥、token、完整凭据
- 不暴露内部文件系统的敏感路径
- 不把数据库原始报错原文回显给模型（可能含结构或数据）
- 错误文案与日志记录分开：给模型简洁可操作信息，给运维完整日志

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [返回值与输出契约]({{ '/posts/tool-output/' | relative_url }}) |
| 卷二 · 本篇 | 错误设计与可恢复性 |
| 卷二 · 下一篇 | [幂等、副作用与安全边界]({{ '/posts/tool-safety/' | relative_url }}) |
| 总览 | [Agent Tools 开发学习路线总览]({{ '/posts/agent-tools-roadmap/' | relative_url }}) |
| 导航页 | [Agent Tools 系列]({{ '/agent-tools/' | relative_url }}) |

## 踩坑与最佳实践

**裸 `Error("failed")` 或返回空**。给稳定 code、原因与下一步建议。

**所有错误都重试**。参数与权限错误重试无意义。

**把完整堆栈塞进工具结果**。占上下文、泄细节，给模型简洁信息。

**静默吞异常**。恢复、包装重抛或顶层兜底，三选一。

**`catch` 里改测试或放宽检查**。禁止用拆护栏换绿灯。

## 小结

- 错误信息是给模型的**可操作反馈**，不是日志转储
- 稳定 `code` + 可读 `message` + 下一步建议，构成可恢复错误
- 区分参数/权限/瞬时错误，只对瞬时故障退避重试
- `raise from` 保留异常链给日志，回灌上下文的保持简洁脱敏
- 绝不静默吞错

下一篇讲更重的一层：幂等、副作用与权限边界。

想深入的话，从这几个地方入手：

- [Python 异常处理与调试]({{ '/posts/python-errors/' | relative_url }})
- [API 设计：契约、错误与版本]({{ '/posts/se-api-design/' | relative_url }})
