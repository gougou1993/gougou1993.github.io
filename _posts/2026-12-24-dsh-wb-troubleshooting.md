---
title: 工作台排障与可观测性
date: 2026-12-24 21:56:00 +0800
categories: [技术教程]
tags: [DSH 工作台, 排障]
---

这是「DSH 工作台教程系列」卷三第 2 篇。把工作台常见故障按症状归类，给出可照做的定位顺序，并衔接已有的调试与可观测性文章。

## 排障总顺序

```text
1. 看界面提示与最近一次变更（配置、插件、模型、权限）
2. 看会话轨迹：哪一步开始偏离或失败
3. 看日志与宿主状态（必要时用 Inspector / CPU trace）
4. 缩小范围：模型 / 工作区 / 插件 / 网络 / 权限
5. 最小复现 → 修复 → 回归验证
```

与[现场调试与故障处置]({{ '/posts/fde-incidents/' | relative_url }})一致：**先定影响面，再按证据缩小范围，别猜着改**。

## 症状速查表

| 症状 | 先查 |
| --- | --- |
| 输入框不可用 | 是否已选中工作区（见[工作区与会话]({{ '/posts/dsh-wb-workspace/' | relative_url }})） |
| 模型调用失败 | 设置 → 模型的密钥、端点、代理环境变量（见[模型配置]({{ '/posts/dsh-wb-models/' | relative_url }})、[代理]({{ '/posts/dsh-wb-network/' | relative_url }})） |
| 找不到「发现」标签 | 实验性插件中是否开启自定义插件索引（见[插件市场]({{ '/posts/dsh-wb-plugins/' | relative_url }})） |
| 插件装了不生效 | 是否启用、是否声明兼容版本、同名覆盖（见[版本兼容]({{ '/posts/engine-dsh-compatibility/' | relative_url }})） |
| 权限被拒 | 审批弹窗、沙箱策略、系统权限（见[插件安全]({{ '/posts/dsh-plugin-security/' | relative_url }})） |
| 电脑操作无反应 | 辅助功能/屏幕录制权限、内置插件开关（见[电脑操作]({{ '/posts/dsh-wb-computer-use/' | relative_url }})） |
| 外部访问 403 | `--trusted-host` 是否包含浏览器 authority |
| 提醒不执行 | 模型 provider 是否配置、preset 是否声明提醒工具、重复规则 |
| 宿主卡顿 | CPU trace / Inspector 抓热点（见[调试与可观测性]({{ '/posts/dsh-debugging/' | relative_url }})） |

## 日志与轨迹

[ DSH 插件调试与可观测性]({{ '/posts/dsh-debugging/' | relative_url }})与[ ADE 调试、追踪与可观测性]({{ '/posts/ade-observability/' | relative_url }})详细讲了日志、轨迹与定位方法，工作台场景重点看：

- **会话轨迹**：每轮工具调用、参数、结果、审批决策
- **宿主日志**：启动、插件加载、连接与权限错误
- **网络诊断**：代理拒绝时只点名变量名，不回显含凭据的 URL

**日志可能含敏感信息**：分享报错给他人前先脱敏，别把密钥、token 或客户数据贴出去。

## 常见问题背后的机制

### 「保存了密钥还是不能用」

[模型配置指南]({{ '/posts/dsh-wb-models/' | relative_url }})说明凭据检测不验证有效性也不测试连接；保存后模型变更在下一次请求生效。要发一条实际消息验证。

### 「浏览器能上网，Agent 连不上」

系统代理与环境变量是两套机制（见[代理篇]({{ '/posts/dsh-wb-network/' | relative_url }})），CLI 出站只看环境变量。

### 「刚才还好，升级后插件空了」

先查 `engines.dsh` 版本兼容与 profile 插件状态（见[版本兼容]({{ '/posts/engine-dsh-compatibility/' | relative_url }})与[ dsh-upgrade 类问题]({{ '/posts/dsh-plugin-overview/' | relative_url }})），别急着卸载。

## 上报问题前准备

```markdown
- 本机 DSH 版本与安装形态（Desktop / Web UI）
- 复现步骤与期望行为
- 脱敏后的报错原文与轨迹片段
- 最近一次变更（升级、装插件、改模型、改代理）
- 已尝试的排查动作
```

信息齐全，问题定位往往一轮就能收敛。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [代理、网络与公网部署]({{ '/posts/dsh-wb-network/' | relative_url }}) |
| 卷三 · 本篇 | 工作台排障与可观测性 |
| 卷三 · 下一篇 | [卸载清理与配置迁移]({{ '/posts/dsh-wb-cleanup/' | relative_url }}) |
| 相关 | [DSH 调试与可观测性]({{ '/posts/dsh-debugging/' | relative_url }}) · [ADE 调试与可观测性]({{ '/posts/ade-observability/' | relative_url }}) |
| 总览 | [DSH 工作台使用教程总览]({{ '/posts/dsh-wb-roadmap/' | relative_url }}) |
| 导航页 | [DSH 工作台系列]({{ '/dsh-workbench/' | relative_url }}) |

## 踩坑与最佳实践

**凭感觉改配置**。按症状速查表逐项验证最近变更。

**把完整日志原样贴出去**。先脱敏。

**把检测提示当连通性验证**。发实际请求验证。

**升级后异常就重装**。先查版本兼容与 profile 状态。

**卡顿就用大动作**。先抓 trace 定位热点。

## 小结

- 排障顺序：界面提示与最近变更 → 会话轨迹 → 日志/trace → 缩小范围 → 最小复现
- 按症状速查表定位工作区、模型、插件、权限、网络、提醒与卡顿
- 分享报错前脱敏，凭据不进对话与工单
- 上报问题附版本、形态、复现步骤、脱敏报错与已尝试动作

下一篇讲卸载清理与配置迁移。

想深入的话，从这几个地方入手：

- [DSH 插件调试与可观测性]({{ '/posts/dsh-debugging/' | relative_url }})
- [ADE：调试、追踪与可观测性]({{ '/posts/ade-observability/' | relative_url }})
