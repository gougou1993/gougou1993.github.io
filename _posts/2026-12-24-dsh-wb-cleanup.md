---
title: 卸载清理与配置迁移
date: 2026-12-24 21:56:00 +0800
categories: [技术教程]
tags: [DSH 工作台, 运维]
---

这是「DSH 工作台教程系列」卷三第 3 篇。按安装版 `desktop-uninstall-cleanup.zh.md` 与配置、Profile 相关文档，讲清卸载、数据清理与迁移的边界。

## 卸载 Desktop（依据安装版指南）

1. **先结束使用桌面端内置 CLI 的命令**
   - 若曾通过 Desktop 安装 `dsh` 命令，先在应用菜单选择**管理 dsh 命令… → 移除**
   - 此操作只移除桌面端的命令注册，不卸载独立安装的 CLI 程序
2. **退出 DeepSeek Harness**
3. **卸载应用**
   - macOS：在 Finder 的"应用程序"中删除应用
   - Windows：在"设置 → 应用 → 已安装的应用"或"控制面板 → 程序和功能"中卸载

## 清理本地数据：可选且不可逆

安装版指南提供平台脚本，会**永久删除当前用户默认的 Harness 主目录及 Desktop 数据路径**，包括：

```text
会话、凭据、设置、插件、缓存、与 CLI 共用的状态
```

执行前注意：

| 检查 | 原因 |
| --- | --- |
| 是否设置了 `DSH_HOME` | 脚本仍会删除默认 `~/.dsh`，自定义目录需单独确认 |
| 凭据与会话是否还要留 | 删除不可恢复 |
| 隔离的开发/测试数据 | 不在默认清理范围内 |
| Windows 残留 | 卸载程序通常删应用数据目录，但保留 Harness 主目录，脚本可补清 |

**具体脚本以你本机安装版指南为准**，不要随手复制旧版本命令执行。

## 迁移到新机器：备份什么

```text
随项目仓库（应已同步）：
  SOUL.md / AGENTS.md / .dsh/skills/ / docs/adr/ / .learnings/

用户级与运行时（按需备份）：
  $DSH_HOME/profiles/        Profile 与插件组合
  $DSH_HOME/.credentials.yaml  凭据（建议重新登录而非拷贝）
  项目工作区目录本身

不建议迁移：
  缓存、临时输出、过期会话
```

[配置、密钥与持久化]({{ '/posts/ade-config/' | relative_url }})与[环境分发与团队协作]({{ '/posts/ade-distribution/' | relative_url }})讲过：约定随仓库走、个人偏好留用户级、密钥各自注入。迁移时沿用这条分层最稳。

### 凭据迁移的推荐做法

- **不拷贝 `.credentials.yaml` 明文件到新机器或共享目录**
- 新机器在设置 → 模型重新填入密钥（见[模型配置]({{ '/posts/dsh-wb-models/' | relative_url }})），或配置环境变量后备
- 旧机器清理时删除旧凭据，避免遗留

## 迁移检查清单

```markdown
- [ ] 项目约定与 Skill 已随仓库同步
- [ ] 新机器安装 DSH 并配置模型密钥
- [ ] 选择工作区，确认会话输入框可用
- [ ] 恢复常用插件与索引源（见[插件市场]({{ '/posts/dsh-wb-plugins/' | relative_url }})）
- [ ] 跑一条已知任务验证结果一致
- [ ] 确认旧机器数据已按需备份后再清理
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [工作台排障与可观测性]({{ '/posts/dsh-wb-troubleshooting/' | relative_url }}) |
| 卷三 · 下一篇 | [实战：用工作台跑通一套完整工作流]({{ '/posts/dsh-wb-journey/' | relative_url }}) |
| 相关 | [ADE：配置、密钥与持久化]({{ '/posts/ade-config/' | relative_url }}) · [ADE：环境分发]({{ '/posts/ade-distribution/' | relative_url }}) |
| 总览 | [DSH 工作台使用教程总览]({{ '/posts/dsh-wb-roadmap/' | relative_url }}) |
| 导航页 | [DSH 工作台系列]({{ '/dsh-workbench/' | relative_url }}) |

## 踩坑与最佳实践

**卸载前没退内置 CLI 命令**。先按指南移除命令注册并结束相关命令。

**直接跑清理脚本**。它永久删除会话与凭据，先确认 `DSH_HOME` 与备份。

**拷贝凭据文件迁移**。新机器重新填密钥，更安全。

**迁移完不验证**。跑一条已知任务对照结果。

**把缓存一起搬走**。缓存与临时输出不必迁移。

## 小结

- 卸载先结束内置 CLI 命令、移除命令注册，再卸载应用
- 本地数据清理是可选且不可逆的，会删会话、凭据、设置、插件与缓存；执行前确认 `DSH_HOME` 与备份
- 迁移按"约定随仓库、Profile 按需备份、密钥重新注入、缓存不搬"分层
- 迁移完成用一条已知任务验证一致

最后一篇用本站真实工作流把整个系列串起来。

想深入的话，从这几个地方入手：

- [ADE：配置、密钥与持久化]({{ '/posts/ade-config/' | relative_url }})
- [ADE：环境分发与团队协作]({{ '/posts/ade-distribution/' | relative_url }})
