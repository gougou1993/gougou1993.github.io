---
title: 环境分发与团队协作
date: 2026-12-24 21:17:00 +0800
categories: [技术教程]
tags: [ADE, 分发, 协作]
---

这是「ADE 智能体开发环境教程系列」卷三第 3 篇。环境在个人机器上跑通不算完，团队里"每个人的 Agent 行为一致、配置可复现、升级不炸"才算工程化。

## 分发的三个层次

| 层 | 内容 | 载体 |
| --- | --- | --- |
| 应用与运行时 | ADE 本体与版本 | 安装包 / 版本管理器 |
| 项目级约定 | 规则、Skill、权限策略、评估用例 | **随项目仓库** |
| 个人偏好 | 模型选择、界面、快捷键 | 用户级配置（不共享） |

原则：**团队共享能力定义，个人保留偏好，密钥各自注入**。与[配置、密钥与持久化]({{ '/posts/ade-config/' | relative_url }})分层一致。

## Profile 与 Bundle

[ DSH 插件打包与安装]({{ '/posts/dsh-bundle-package/' | relative_url }})与[插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})给出了现成形态：

```text
Profile：一套安装与配置快照（哪些插件、什么版本、什么设置）
Bundle：打包好的插件/资源，便于离线或一键分发
```

适合：

- 新成员入职，一键得到与团队一致的 ADE
- 客户内网离线部署，提前打包含依赖的 bundle
- 多项目切换，每项目一个 Profile

## 版本兼容

[版本兼容与 engines.dsh]({{ '/posts/engine-dsh-compatibility/' | relative_url }})强调：扩展声明兼容的宿主版本范围，避免升级后静默失效。

```text
ADE 升级 → 检查插件/Skill 兼容性 → 不兼容则阻止或提示
配置 schema 变更 → 提供迁移脚本或默认值
基准集随版本走 → 升级后跑回归确认行为未变
```

**别把"升级后能启动"当兼容通过**，还要跑[ Evals 回归]({{ '/posts/ade-evals/' | relative_url }})。

## 团队约定怎么落地

```markdown
.dsh/
├── skills/             # 项目 Skill，随 PR 审查
├── config/             # 权限与工具策略
└── evals/              # 环境与任务回归集
SOUL.md                 # 常驻行为底线
AGENTS.md               # 项目约定与常用命令
docs/adr/               # 架构与工具决策
```

配套机制：

- 新增或修改 Skill 走 PR，附触发与输出用例
- 权限策略放宽需显式说明原因与范围
- 规则变更同步更新回归集
- 定期复核过期约定与长期未用的 Skill

这与[发布与团队共享]({{ '/posts/skill-distribution/' | relative_url }})和[软件工程版本控制策略]({{ '/posts/se-version-control/' | relative_url }})一脉相承。

## 环境漂移与一致性

```text
症状：同样的任务，A 同事能通过、B 同事失败
排查顺序：
1. ADE 版本是否一致
2. 项目级配置/Skill 是否同步到最新
3. 模型与 Provider 是否相同（个人偏好可能不同）
4. 权限策略与沙箱范围是否一致
5. 本地缓存或过期记忆是否干扰
```

**用环境快照与回归集定位差异，别靠互相描述现象猜**。

## 分享给客户的注意事项

- 离线环境用 Bundle，依赖提前打包并预演
- 凭据与密钥由客户 IT 管理，绝不含在 bundle 里
- 项目级约定可公开，客户数据不进共享包
- 交接附 runbook 与回归结果（见[交付文档与知识转移]({{ '/posts/fde-handover/' | relative_url }})）

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [Evals 与回归]({{ '/posts/ade-evals/' | relative_url }}) |
| 卷三 · 下一篇 | [实战：以 DSH 为例拆解一套 ADE]({{ '/posts/ade-dsh-case/' | relative_url }}) |
| 相关 | [DSH 插件打包与安装]({{ '/posts/dsh-bundle-package/' | relative_url }}) · [版本兼容]({{ '/posts/engine-dsh-compatibility/' | relative_url }}) |
| 总览 | [ADE 智能体开发环境学习路线总览]({{ '/posts/ade-roadmap/' | relative_url }}) |
| 导航页 | [ADE 系列]({{ '/ade/' | relative_url }}) |

## 踩坑与最佳实践

**团队靠口头同步约定**。项目级配置随仓库共享、走 PR。

**Bundle 里带密钥**。凭据各自注入。

**升级能启动就算兼容**。跑回归确认行为未变。

**个人偏好当团队规范**。偏好留用户级，共享只放能力定义。

**环境不一致靠猜**。对照版本、配置、模型、权限逐项排查。

## 小结

- 分发分三层：运行时、项目级约定（随仓库）、个人偏好（不共享）
- Profile 固定安装与配置快照，Bundle 支持离线与一键分发
- 版本兼容需声明范围 + 迁移 + 回归，启动成功不等于兼容
- 团队约定以代码形式管理，变更走 PR 与评估用例
- 一致性问题按版本、配置、模型、权限顺序对照排查

最后一篇以 DSH 为真实样本，把整套 ADE 拆开对照。

想深入的话，从这几个地方入手：

- [DSH 插件打包与安装]({{ '/posts/dsh-bundle-package/' | relative_url }})
- [发布与团队共享]({{ '/posts/skill-distribution/' | relative_url }})
