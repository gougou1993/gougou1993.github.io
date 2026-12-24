---
title: CI/CD 流水线设计
date: 2026-12-24 14:49:00 +0800
categories: [技术教程]
tags: [软件工程, CI/CD, 自动化]
---

这是「软件工程教程系列」卷四第 1 篇。[GitHub Actions 教程]({{ '/posts/github-actions-tutorial/' | relative_url }})讲了单个 workflow 怎么写，这篇讲**整条流水线怎么设计**：阶段怎么分、制品怎么传、环境与密钥怎么管。

## CI 与 CD 不是一回事

| | CI（持续集成） | CD（持续交付 / 持续部署） |
| --- | --- | --- |
| 目标 | 频繁合并且主干始终可构建 | 随时可发布 / 自动发布 |
| 触发 | 每次提交或 PR | 合并到主干、打标签、手动 |
| 输出 | 验证结果与制品 | 上线的服务 |

**先做好 CI，再谈 CD**。主干都经常红，自动部署只会把坏版本更快地送给用户。

## 流水线阶段

```text
提交/PR
  ↓
① 检查：lint + 类型 + 单元测试
  ↓
② 构建：编译、打包、生成制品
  ↓
③ 验证：集成测试 + 冒烟检查
  ↓
④ 部署：上传制品 → 灰度/全量
  ↓
⑤ 验证：线上健康检查
```

分阶段的好处：

- 快速失败：① 挂了就不跑后面的慢步骤
- 制品一次构建、多处部署（测试环境 → 预发 → 生产），**保证部署的是同一份东西**
- 权限隔离：构建与部署可用不同凭据

本站的 `pages-deploy.yml` 正是两阶段：`build` job 构建并 htmlproofer 检查，`deploy` job 通过 `needs: build` 接收制品并部署，各有独立权限。

## 制品：一次构建，到处部署

```text
源码 + 依赖 → 构建 → 制品（wheel / jar / dist / 静态文件）
                        ↓         ↓
                    测试环境    生产环境
```

**绝不在每个环境重新构建**：不同环境依赖版本或构建时间不同，"测过的"和"上线的"就不是同一个东西了。

制品应带可追溯信息：版本号、commit SHA、构建时间。出问题时能精确知道线上跑的是哪次提交。

## 触发策略

| 事件 | 做什么 |
| --- | --- |
| PR | 跑检查与测试，不部署 |
| 合并到 `main` | 跑全量 + 部署到测试/预发 |
| 打标签 `v*` | 构建发布制品、部署生产 |
| 定时 | 依赖审计、备份、定期验证 |
| 手动 `workflow_dispatch` | 紧急发布、重跑 |

配合 `paths-ignore` 跳过纯文档改动（如本站忽略 `README.md`、`LICENSE`），配合 `concurrency` 取消被新提交覆盖的旧部署。

## 环境与密钥

```text
development → staging → production
```

- **环境隔离**：配置、数据库、第三方凭据各自独立
- **密钥由平台管理**：GitHub Secrets / 密钥管理服务，绝不进仓库
- **最小权限**：部署生产用专用 token，构建 job 不需要写权限
- **审批门禁**：生产环境可配人工审批或保护分支（见[插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})里"授权留给人"的原则）

## 缓存与性能

```yaml
- uses: actions/setup-ruby@v1
  with:
    ruby-version: 3.4
    bundler-cache: true
```

缓存依赖能显著提速，但要注意：

- 缓存 key 必须包含 lock 文件的哈希，依赖变了要失效
- 别缓存构建结果本身造成"看似成功实为旧产物"
- 流水线超过十几分钟，开发者就不愿频繁触发了

## 失败处理

- **快速失败**：关键检查挂了立刻停，别浪费后续时间
- **清晰日志**：错误步骤明确，日志不刷屏、不泄露密钥
- **可重跑**：支持只重跑失败 job，不必从头再来
- **失败通知**：让负责人第一时间知道，而不是等用户报告

## 一条成熟流水线的样子

```text
PR:
  formatter → lint → 类型 → 单元测试 → 构建 → 集成测试

合并 main:
  全量检查 → 构建制品(带 SHA) → 部署预发 → 冒烟测试

打 tag vX.Y.Z:
  复用制品 → 人工审批 → 部署生产 → 健康检查 → 发 Release
```

从小项目起步不必这么全：本站就是"push main → 构建 → 检查链接 → 部署"四步，已经可靠且够用。**按风险增量加阶段，别一开始搭一套重型流水线。**

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 本篇 | CI/CD 流水线设计 |
| 卷四 · 后续 | [部署策略与回滚]({{ '/posts/se-deployment/' | relative_url }}) · [可观测性]({{ '/posts/se-observability/' | relative_url }}) · [重构与技术债]({{ '/posts/se-refactoring/' | relative_url }}) |
| 卷三 · 前篇 | [静态分析与质量门禁]({{ '/posts/se-quality-gates/' | relative_url }}) |
| 工具教程 | [GitHub Actions 入门与实战]({{ '/posts/github-actions-tutorial/' | relative_url }}) |
| 总览 | [软件工程学习路线总览]({{ '/posts/se-roadmap/' | relative_url }}) |
| 导航页 | [软件工程系列]({{ '/se/' | relative_url }}) |

## 踩坑与最佳实践

**每个环境重新构建**。测过的和上线的不一定是同一份。

**密钥写进 workflow 或配置**。用 Secrets，最小权限。

**CI 跑得比本地慢十倍**。缓存、并行、分层，缩短反馈。

**PR 阶段就自动部署生产**。先 CI 再 CD，生产加审批。

**流水线失败不通知**。没人看就等于没检查。

**一上来搭重型流水线**。按项目风险逐步加阶段。

## 小结

- CI 管"合并不出错"，CD 管"随时能安全发布"，先 CI 后 CD
- 流水线分阶段：检查 → 构建 → 验证 → 部署 → 线上验证，快检查在前
- **一次构建、多处部署**，制品带版本号与 commit SHA
- 环境隔离、密钥托管、最小权限、生产审批
- 按风险增量演化，别为小项目搭重型流程

下一篇讲部署本身：怎么发版才能不出事、出事能快速回滚。

想深入的话，从这几个地方入手：

- [GitHub Actions 入门与实战]({{ '/posts/github-actions-tutorial/' | relative_url }})
- [Continuous Delivery](https://continuousdelivery.com/)
- [The Phoenix Project（凤凰项目）](https://itrevolution.com/book/the-phoenix-project/)
