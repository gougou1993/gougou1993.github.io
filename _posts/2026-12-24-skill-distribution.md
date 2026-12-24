---
title: 发布与团队共享
date: 2026-12-24 15:44:00 +0800
categories: [技术教程]
tags: [Agent Skills, 团队协作]
---

这是「Agent Skill 开发教程系列」卷三第 2 篇。Skill 从个人工具变成团队资产时，要考虑分发、审查、安全与治理。

## 三种分发方式

| 方式 | 怎么做 | 适合 |
| --- | --- | --- |
| 随项目仓库 | 放 `.dsh/skills/`，随 git 同步 | 项目专属规范，最常见 |
| 独立仓库 + 安装 | 发布为包或索引条目，成员按需安装 | 跨多个项目复用 |
| 随插件/工具分发 | 作为 bundled 提供方随包提供 | 插件配套的操作手册 |

**优先随项目仓库**：零额外安装、天然版本管理、与代码同生命周期。只有当多个项目确实需要同一套 Skill 时，才考虑独立分发。

## 随仓库共享的约定

```text
.dsh/skills/
├── blog-post-style/
│   ├── SKILL.md
│   ├── references/
│   └── evals.yaml          # 触发与输出用例（可选但推荐）
└── README.md               # 本目录有哪些 Skill、各自何时用
```

配套实践：

- 在 `AGENTS.md` 或 `README.md` 里列一句："项目 Skill 见 `.dsh/skills/`"
- 新增或修改 Skill 走 PR，与代码同样审查
- 评估用例随 Skill 一起提交，改 description 时跑一遍（见[测试与评估 Skill]({{ '/posts/skill-evaluation/' | relative_url }})）

## 安全审查清单

Skill 是会被 Agent 加载并执行的**指令**，等同代码，不能当成普通文档随便合入：

```markdown
- [ ] 无 API key、密码、token、内部凭据
- [ ] 无本机绝对路径与个人用户名
- [ ] 引用的脚本已审查，无未授权下载或任意命令执行
- [ ] 未要求 Agent 放宽权限、关闭审批或忽略质量门禁
- [ ] 高风险流程设为仅用户可调用（disable-model-invocation）
- [ ] 引用的外部资源来自可信来源
```

这与[插件安全]({{ '/posts/dsh-plugin-security/' | relative_url }})、[ Vibe Coding 约束与边界]({{ '/posts/vibe-coding-boundaries/' | relative_url }})一脉相承：**Skill 能影响 Agent 行为，本身就是权限面的一部分**。

## 敏感信息怎么隔离

| 信息 | 处理 |
| --- | --- |
| 密钥、token | 环境变量或密钥服务，绝不写进 Skill |
| 公司内网地址、私有路径 | 用占位符或配置引用 |
| 个人姓名、邮箱、用户名 | 通用占位符代替 |
| 私有业务规则 | 评估是否适合进共享仓库 |

一个实用检查：提交前 `grep` 扫描密钥特征与本机用户名，或接入[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})里的密钥扫描。

## 版本与变更管理

- 每个 Skill 有明确负责人，定期复核描述与内容是否仍准确
- 改 `description` 视为**行为变更**，要跑触发用例集
- 改硬约束视为**流程变更**，要通知团队并更新对应文档
- 废弃的 Skill 及时删除，别留着让模型误触发

## 跨项目复用

多个项目需要同一套 Skill 时：

1. **先复制**：各项目按需调整，避免过早抽象
2. **再抽取**：确认稳定后，抽成独立仓库或共享包
3. **保留项目覆盖能力**：项目级同名 Skill 可覆盖公共版本（见[作用域与安装]({{ '/posts/skill-scopes/' | relative_url }})）

别一上来就搭"全局 Skill 中心"，维护成本往往高于复制几份。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [作用域与安装]({{ '/posts/skill-scopes/' | relative_url }}) |
| 卷三 · 本篇 | 发布与团队共享 |
| 卷三 · 下一篇 | [实战：把本站工作流沉淀成 Skill 体系]({{ '/posts/skill-journey/' | relative_url }}) |
| 相关 | [插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }}) · [静态分析与质量门禁]({{ '/posts/se-quality-gates/' | relative_url }}) |
| 总览 | [Agent Skill 开发学习路线总览]({{ '/posts/agent-skills-roadmap/' | relative_url }}) |
| 导航页 | [Agent Skill 系列]({{ '/agent-skills/' | relative_url }}) |

## 踩坑与最佳实践

**把 Skill 当普通文档不审**。它会影响 Agent 行为，按代码审查。

**Skill 里写死密钥或内网地址**。用环境变量与占位符。

**没人负责、不改也不删**。设负责人与定期复核。

**一上来搭全局 Skill 中心**。先复制、稳定后再抽取。

**改 description 不跑用例**。触发行为变了却没发现。

## 小结

- 分发首选随项目仓库，零安装、同版本管理；跨项目复用再考虑独立分发
- Skill 按代码审查：安全清单、无敏感信息、脚本可信、高风险仅用户可调用
- 改 description 属行为变更，要跑评估用例；废弃 Skill 及时移除
- 跨项目复用走"先复制 → 再抽取 → 保留项目覆盖"的渐进路径

最后一篇用本站的真实体系做完整复盘。

想深入的话，从这几个地方入手：

- [作用域与安装]({{ '/posts/skill-scopes/' | relative_url }})
- [插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})
