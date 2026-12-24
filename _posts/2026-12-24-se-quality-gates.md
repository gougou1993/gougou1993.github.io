---
title: 静态分析与质量门禁
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, 质量门禁, 静态分析]
---

这是「软件工程教程系列」卷三收官篇。质量门禁（Quality Gate）是自动化的一组检查：**不满足条件就不允许合并或发布**。它把"应该跑测试"从自觉变成制度，是[缩短反馈回路]({{ '/posts/se-introduction/' | relative_url }})的关键设施。

## 门禁可以检查什么

| 类别 | 工具举例 | 拦住什么 |
| --- | --- | --- |
| 格式化 | Prettier、ruff format | 风格不一致 |
| Lint | ESLint、ruff | 潜在 bug、未使用变量、坏实践 |
| 类型 | mypy、pyright、tsc | 类型错误 |
| 测试 | pytest、Vitest | 行为回归 |
| 覆盖率 | coverage、vitest --coverage | 关键模块完全没测 |
| 构建 | jekyll build、vite build | 产物生成失败 |
| 链接与资源 | htmlproofer | 死链、缺失资源 |
| 安全 | npm audit、pip-audit、Secret 扫描 | 已知漏洞、误提交密钥 |
| 契约 | OpenAPI 校验 | API 偏离文档 |

本站的 [pages-deploy.yml]({{ '/posts/github-actions-tutorial/' | relative_url }}) 就是一个轻量门禁：`bundle exec jekyll build` + `bundle exec htmlproofer`，任何一步失败都不上传制品、不发布。

## 分层执行：快的在前

```text
本地（秒级）  →  formatter + lint + 相关测试
PR / CI（分钟）→  全量测试 + 类型 + 构建 + 安全扫描
合并后（自动） →  部署 + 冒烟检查
```

**把最快、最常失败的检查放最前面**，让开发者在几秒内知道问题，而不是等十分钟的全量流水线。

## 门禁强度的度

门禁太松形同虚设，太严会拖慢交付、逼出绕过技巧。

| 信号 | 含义 | 调整 |
| --- | --- | --- |
| 经常红灯但都是老问题 | 存量债太多 | 先治理存量，或只对改动文件设严格规则 |
| 有人频繁 `--no-verify` 绕过 | 门禁太慢或误报多 | 提速、修误报、放宽非关键规则 |
| 同类 bug 反复上线 | 门禁漏了关键检查 | 补对应测试或静态规则 |
| 全绿但线上仍出问题 | 检查覆盖不到真实风险 | 补集成测试与可观测性 |

**循序渐进**：新项目可以从严格开始；老项目先"对新代码严格、旧代码冻结"，逐步收紧，别一上来全量开严格导致 PR 全红。

## 覆盖率门禁怎么用

```toml
[tool.coverage.report]
fail_under = 70
```

可以设阈值，但别盲目追高：

- 设一个**防退化的下限**（如不低于当前值），比"必须 90%"更务实
- 对核心模块单独设更高要求，工具脚本可放宽
- 记住覆盖率是探针，不是质量本身（见[测试策略]({{ '/posts/se-testing-strategy/' | relative_url }})）

## 秘密与合规检查

```text
- 密钥硬编码扫描（gitleaks / trufflehog）
- 依赖许可证检查
- 已知 CVE 扫描
```

这类检查价值极高：一次误提交 API key 的代价，远大于多花几秒扫描。扫描工具报出疑似密钥时，即便只是示例字符串，也建议更换或加显式豁免注释，避免真正泄露被淹没在噪音里。

## 让门禁跑得快

| 手段 | 收益 |
| --- | --- |
| 依赖缓存 | 省去每次下载安装 |
| 增量 / 只查改动文件 | 本地 hook 秒级反馈 |
| 并行 job | 测试、lint、构建同时跑 |
| 合理分层 | 快检查先失败，慢检查后跑 |
| 避免重复构建 | 制品复用 |

[GitHub Actions 教程]({{ '/posts/github-actions-tutorial/' | relative_url }})里的 `bundler-cache: true` 与 `concurrency` 就是缓存与防并发覆盖的实例。

## 门禁不是万能的

自动化能拦住"已知规则能描述的问题"，拦不住：

- 业务逻辑理解错
- 需求本身有问题
- 设计选错方向
- 性能在生产规模下才暴露

所以门禁要和[代码审查]({{ '/posts/se-code-review/' | relative_url }})、[测试策略]({{ '/posts/se-testing-strategy/' | relative_url }})、[可观测性]({{ '/posts/se-observability/' | relative_url }})配合，不能单靠它保质量。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [代码审查]({{ '/posts/se-code-review/' | relative_url }}) |
| 卷三 · 本篇 | 静态分析与质量门禁 |
| 卷四 · 下一篇 | [CI/CD 流水线设计]({{ '/posts/se-cicd-pipeline/' | relative_url }}) |
| 工具教程 | [JS 代码规范与 CI]({{ '/posts/javascript-quality-ci/' | relative_url }}) · [GitHub Actions]({{ '/posts/github-actions-tutorial/' | relative_url }}) |
| 总览 | [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }}) |
| 导航页 | [软件工程系列]({{ '/se/' | relative_url }}) |

> 卷三「质量与验证」五篇到此完成。卷四进入交付与运维。

## 踩坑与最佳实践

**一口气把老项目全量开严格**。PR 全红、团队抵触，改为新代码严格、旧代码逐步治理。

**门禁慢到没人愿意跑**。缓存、并行、分层，快的在前。

**覆盖率指标盲目追高**。设防退化下限，别逼出无意义测试。

**忽略密钥扫描**。一次泄露的代价极高。

**把门禁当质量全部**。业务正确性与线上反馈仍需人工与可观测性。

## 小结

质量门禁把质量实践变成**自动化、不可绕过的制度**：

- 覆盖格式、lint、类型、测试、构建、链接、安全扫描
- 快的检查放前面，本地秒级反馈，CI 跑全量
- 强度循序渐进：宁可防退化，不要一刀切把团队堵死
- 配合代码审查与可观测性，才能覆盖规则之外的风险

卷三收官，卷四讲怎么把通过门禁的代码安全、可回滚地交到用户手里。

想深入的话，从这几个地方入手：

- [GitHub Actions 教程]({{ '/posts/github-actions-tutorial/' | relative_url }})
- [JS 代码规范与质量工具]({{ '/posts/javascript-quality-ci/' | relative_url }})
- [Trunk-Based Development：CI 门禁](https://trunkbaseddevelopment.com/continuous-integration/)
