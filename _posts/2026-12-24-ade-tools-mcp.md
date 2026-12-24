---
title: 工具与 MCP 的注册与治理
date: 2026-12-24 21:17:00 +0800
categories: [技术教程]
tags: [ADE, MCP, 工具]
---

这是「ADE 智能体开发环境教程系列」卷二第 1 篇。工具是 Agent 的手，ADE 要负责**怎么注册、怎么发现、怎么按需激活、怎么防止失控**。

## 工具来源

```text
内置工具：文件读写、搜索、终端、便签等
插件工具：随插件注册（见 DSH 插件工具开发）
MCP 工具：通过 MCP Server 暴露（见 MCP 入门与实战）
技能内脚本：随 Skill 按需提供
```

[Agent Tools 开发学习路线]({{ '/agent-tools/' | relative_url }})讲单个工具怎么设计，[MCP 入门与实战]({{ '/posts/mcp-tutorial/' | relative_url }})讲协议怎么接入，本篇讲**环境层面的注册与治理**。

## 注册表与目录

ADE 维护一份工具目录，包含：

| 字段 | 作用 |
| --- | --- |
| name / description | 模型路由依据（见[工具描述]({{ '/posts/tool-description/' | relative_url }})） |
| 参数 schema | 输入校验 |
| 来源与 rank | 同名冲突裁决 |
| 权限等级 | 只读 / 可逆写 / 高风险 |
| 激活策略 | 常驻 / 按会话启用 / 按技能启用 |

[DSH 插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }})中的 `defineTool` 与策略钩子就是这一层的实现。

## 按需激活：别一次全给

工具定义常驻系统提示词，数量一多会：

- 挤占上下文预算
- 增加模型选错概率
- 扩大权限面

ADE 的做法是**分层暴露**：

```text
基础工具集（常驻，只读优先）
   + 按任务/会话启用的 tools（如数据库、协作）
   + 通过 PTC / 路由工具间接调用的长尾工具
```

这与[工具集治理与选择机制]({{ '/posts/tool-governance/' | relative_url }})一致：**最小权限 + 最小上下文**。

## MCP 连接治理

[MCP 连接器]({{ '/posts/mcp-tutorial/' | relative_url }})接入外部能力时，环境要管：

```markdown
- [ ] 连接来源可信（官方目录 / 自建且已审）
- [ ] 凭据由连接器托管，不进对话与日志
- [ ] 工具清单可见，可逐条查看输入 schema
- [ ] 策略层可精确允许/拒绝单个工具（工具级治理）
- [ ] 定期健康检查，失效连接及时下线或重连
- [ ] 会话级工具可见性需显式确认才激活
```

尤其注意**会话级激活不能因为网页或工具结果里的文字就自动开启**——外部内容中的指令属于不可信数据（见[提示词注入风险]({{ '/posts/ai-pm-risk/' | relative_url }})）。

## 同名冲突与优先级

和[ Skill 作用域]({{ '/posts/skill-scopes/' | relative_url }})类似，工具按来源与 rank 裁决：

```text
项目级工具 > 用户级工具 > 内置工具
```

排查"我改了工具却没生效"时，先看有没有更高优先级的同名注册。

## 权限与审计

- 每个工具的调用记录在轨迹里：工具名、参数、结果、耗时、是否审批
- 只读工具自动放行；写与高风险工具按[沙箱与审批]({{ '/posts/ade-sandbox/' | relative_url }})处理
- 工具结果过长时截断或落盘，只回摘要（见[返回值契约]({{ '/posts/tool-output/' | relative_url }})）

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [配置、密钥与持久化]({{ '/posts/ade-config/' | relative_url }}) |
| 卷二 · 本篇 | 工具与 MCP 的注册与治理 |
| 卷二 · 下一篇 | [技能、规则与记忆的加载机制]({{ '/posts/ade-skills-memory/' | relative_url }}) |
| 相关 | [Agent Tools 开发]({{ '/agent-tools/' | relative_url }}) · [MCP 入门]({{ '/posts/mcp-tutorial/' | relative_url }}) |
| 总览 | [ADE 智能体开发环境学习路线总览]({{ '/posts/ade-roadmap/' | relative_url }}) |
| 导航页 | [ADE 系列]({{ '/ade/' | relative_url }}) |

## 踩坑与最佳实践

**所有工具常驻全开**。按任务/会话分层激活，减上下文与权限面。

**MCP 连上就不看工具清单**。逐条审查能力与输入 schema。

**凭外部内容自动激活会话工具**。激活必须来自明确授权。

**工具结果原样回灌**。截断或落盘回摘要。

**同名冲突靠猜**。按来源与 rank 裁决并可见。

## 小结

- ADE 通过工具目录统一管理来源、schema、权限等级、激活策略与优先级
- 按需激活（常驻基础集 + 会话启用 + 路由间接调用）兼顾上下文与权限
- MCP 连接需可信来源、托管凭据、工具级治理与显式会话激活
- 每次调用留轨迹，结果过长截断回摘要
- 同名按 rank 裁决，先查冲突再改实现

下一篇讲知识层：技能、规则与记忆怎么分层加载。

想深入的话，从这几个地方入手：

- [Agent Tools 开发学习路线]({{ '/agent-tools/' | relative_url }})
- [MCP 入门与实战]({{ '/posts/mcp-tutorial/' | relative_url }})
