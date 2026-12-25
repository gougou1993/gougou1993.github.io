---
title: 版本升级与一次完整轨迹复盘
date: 2026-12-25 20:39:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, 升级, 实战复盘]
---

这是「DeepSeek Harness 核心教程系列」卷三收官篇，也是整个系列的收官。把升级兼容性与一次完整运行轨迹串起来，作为理解内核的验收练习。

## 升级：先查兼容性，再动 Profile

安装版提供 `upgrade-guide/` 与 `docs/subsystems/boot.zh.md`（profile 插件管理与 launcher 重载协调）。升级时按这个顺序：

```markdown
1. 查运行版本与 engines.dsh 声明（见[版本兼容]({{ '/posts/engine-dsh-compatibility/' | relative_url }})）
2. 读 upgrade-guide 中跨越的每个版本条目
3. 检查 profile 中自定义 patch 与树外插件是否受变更影响
4. 升级后检查已安装插件是否仍加载（必要时用 dsh-upgrade 流程）
5. 跑一条已知任务验证核心路径，确认行为未变
```

常见变更类型（来自安装版 upgrade-guide）：

| 类型 | 例子 | 影响 |
| --- | --- | --- |
| 可选 bundle 调整 | Schedule 改为可选 bundle / 退役 | 提醒能力依赖组合 |
| 凭据与认证变化 | 账号登录错误提示、模型发现 | 设置页行为变化 |
| 持久化格式变化 | JSONL 持久化插件 | 历史会话读取 |
| 组合与 patch 语义 | 实验性 package composition | 自定义 patch 需复核 |
| 工具/子 Agent 能力 | 原生 subagent bundle 工具 | 委派路径变化 |

**原则**：升级不是"能启动就算过"，要对照[ Evals 回归]({{ '/posts/ade-evals/' | relative_url }})确认关键行为未变（见[环境分发与团队协作]({{ '/posts/ade-distribution/' | relative_url }})）。

## 一次完整轨迹复盘

以一次"请根据本站文章整理 Agent Tools 与 Agent Skills 的区别"为例，把前两卷的机制串起来：

```text
1. 用户发消息 → Driver 创建 turn，写 user/message（[轮次生命周期]({{ '/posts/dsh-core-lifecycle/' | relative_url }})）
2. Prompt 组装：ctx.systemPrompt + 常驻规则 + Skill 目录（[技能与记忆加载]({{ '/posts/ade-skills-memory/' | relative_url }})）
3. LLM 流式输出，含工具调用块 → 先写 tool/call 事件
4. tools/pre-execute 瀑布：权限、沙箱检查；单调守卫 deny/abstain（[工具流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }})）
5. ctx.approval 一次性提示；若人类允许则 allowed-once，否则拒绝（[审批]({{ '/posts/dsh-core-approval/' | relative_url }})）
6. 工具体执行读取文件，结果经 projectContent / finalizeContent / tools/post-execute 处理
7. 写 tool/result 事件，结果回到模型进入下一 step
8. 上下文变长 → 必要时触发 ctx.compaction seam，写 compaction/start|summary|end 与锁（[会话与压缩]({{ '/posts/dsh-core-session/' | relative_url }})）
9. 模型生成最终回答，附引用 → assistant/message
10. token-meter 记录本轮用量（[可观测性]({{ '/posts/ade-observability/' | relative_url }})）
```

每一步背后都有可替换的[能力 Seam]({{ '/posts/dsh-core-seams/' | relative_url }})；若经 Client UI 触发，则走 [API Gateway]({{ '/posts/dsh-core-gateway/' | relative_url }}) 的 `@Remote` 方法；若委派给[子 Agent]({{ '/posts/dsh-core-subagents/' | relative_url }})，则开启 `startActivation` 并在树中归属。

## 排障清单

| 症状 | 按机制查 |
| --- | --- |
| 工具没跑 | `tool/call` → 守卫 → `approval/asked|decided` |
| 结果不对 | `tool/result` 是否被后置改写或截断 |
| 上下文丢历史 | surface 与 `compaction/*` 事件 |
| 插件升级后失效 | `engines.dsh`、profile 组合与 HMR |
| 面板调不到 Host 方法 | `@Remote` 声明与 lookup 解析 |

## 全系列回顾

```text
卷一 运行模型：Cordis 插件树 → 轮次生命周期 → 会话与压缩
卷二 执行控制：工具流水线 → 审批权限沙箱 → PTC → 子 Agent/计划/目标
卷三 扩展运维：能力 Seams → API Gateway/Typert → 升级与轨迹复盘
```

结合[工作台]({{ '/dsh-workbench/' | relative_url }})、[插件开发]({{ '/plugins/' | relative_url }})与[ADE]({{ '/ade/' | relative_url }})，DSH 从"怎么用"到"怎么扩"再到"为什么这么设计"完整闭环。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [API Gateway 与 Typert]({{ '/posts/dsh-core-gateway/' | relative_url }}) |
| 卷三 · 本篇 | 版本升级与一次完整轨迹复盘 |
| 总览 | [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }}) |
| 导航页 | [DSH 核心系列]({{ '/dsh-core/' | relative_url }}) |

> 本篇是「DeepSeek Harness 核心教程系列」最后一期。三卷 10 篇新文 + 1 篇概念基础，完整闭环。

## 踩坑与最佳实践

**升级只看能否启动**。读 upgrade-guide 并跑回归验证关键行为。

**不查最终配置树就改 patch**。分层优先级与 HMR 状态决定实际生效内容。

**排障只看最终回答**。按 `session/event` 逐段定位。

**把内核变化当黑盒**。看它属于哪个 seam，替换还是适配。

**机制描述当永久不变**。以本机安装版本为准，升级后复核。

## 小结

- 升级顺序：查版本与 `engines.dsh` → 读 upgrade-guide → 复核 profile patch → 跑回归
- 一次完整轨迹把插件树、轮次、工具流水线、审批、压缩、用量与网关串成可验证的整体
- 排障按事件链与机制分层定位，而不是凭最终回答猜
- 理解 seam 与组合，就能在升级与扩展中保持可控

想深入的话，从这几个地方入手：

- [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }})
- [版本兼容与 engines.dsh]({{ '/posts/engine-dsh-compatibility/' | relative_url }})
- [插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})
