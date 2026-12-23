---
title: DSH 插件安全与权限边界
date: 2026-12-23 19:49:00 +0800
categories: [DSH插件开发]
tags: [DSH, Security, Sandbox, Approval]
---

插件让 Agent 获得了操作真实环境的能力：读写文件、执行命令、访问数据库、安装其他插件。能力越强，边界越要清楚。

卷四第 3 篇把 DSH 的安全机制串起来看：进程沙箱、用户审批、工具策略、来源可信，以及插件作者该遵守的设计约束。基于安装版 `docs/subsystems/sandbox.zh.md`、`approval.zh.md` 与 `permission-presets.zh.md`，具体以你本机版本为准。

## 三层防线

```text
工具策略（能不能调、参数合不合规）
    ↓
用户审批（ask / never，allowed-once 或拒绝）
    ↓
进程沙箱（read-only / workspace-write / danger-full-access）
```

### 1. 进程沙箱

`SandboxMode` 管控**文件系统效果**：

| 模式 | 行为 |
| --- | --- |
| `read-only` | 拒绝写入，仅允许必需接收器（如 `/dev/null`） |
| `workspace-write` | 允许工作区根目录、受支持的额外目录及临时区域 |
| `danger-full-access` | 绕过隔离，直接 spawn 原始 argv |

后端按平台实现：Linux bwrap/Landlock、macOS Seatbelt、Windows ACL 受限令牌。强制完整性分 `full` 与 `partial`——`partial` 表示活跃后端或较旧内核 ABI 只管控了承诺的一部分文件效果，要求绝对边界的消费方必须拒绝或向上暴露这一区别。

注意沙箱只管文件效果，**网络与进程可见性不在此词汇表内**。

### 2. 用户审批

`ctx.approval` 是"这个具体操作是否可以继续"的 seam。结果集合是闭合的：

```text
allowed-once | rejected | cancelled | unavailable
```

`allowed-once` 只授权当前那一个操作；对 `rejected`、`cancelled`、`unavailable` 一律**拒绝（fail-closed）**。应答者缺失、不负责该请求、抛异常或不合规，都会产生 `unavailable` 而非放行。

按会话策略两种：

- `ask`（默认）：委托给应答者链，链末尾无应答默认 `unavailable`
- `never`：确定性地全部 `rejected`，不分发任何应答者——适合 CI、无人值守运行

审批请求通过 `callId` 关联到已流式输出的工具调用，不重复渲染参数，避免显示与执行漂移；`approval/asked` 与 `approval/decided` 用同一个 `ApprovalRequestId` 配对成审计记录。

### 3. 工具策略

如[插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }})所述，权限策略应放在 `tools/pre-execute`、`ctx.tools.guard()` 等扩展点上，而不是写死在 `execute` 里。这样同一工具在不同部署里可以有不同放行规则。

## 授权类操作只能是人

"一个操作，两个调用方"（[Host 服务 + Client UI 组合]({{ '/posts/host-ui-tools/' | relative_url }})）有一条例外：**授予或确认权限的操作永远 user-only**。

- 批准一次工具调用
- 回答 Agent 提出的问题
- 放宽策略、授予 `allowBuilds`
- 切换审批策略 `ask` / `never`

Agent 工具不能执行或代为授权，验证时要专门确认这一点。

## 来源可信：安装与构建

插件是能执行本地代码的东西，来源审查是安全链的第一环：

| 来源 | 风险点 | 应对 |
| --- | --- | --- |
| 插件索引 | 第三方内容，DSH 只校验格式不验证声明 | 只添加可信索引源，优先 `https:` |
| 安装确认框 | 显示 npm 包/注册表或 Git 仓库/commit | 安装前逐项核对 |
| Git 安装 + `prepare` | 构建脚本在安装时于本机执行，且不在 agent 沙箱内 | 锁 commit、只对可信源码授权 `allowBuilds` |
| npm / tarball | 预构建产物，无需构建授权 | 优先分发形式 |

`plugin_manager` 能写持久化配置、安装插件——让 Agent 用它，等于给了"改配置 + 装代码"的权限。只在明确需要时启用，并保留审批边界。

## 插件作者的设计约束

写插件时，把这几条当成默认约定：

- **最小权限**：只注册任务必需的工具；能只读就不给写
- **可逆优先**：软删除优于硬删除，归档优于清空
- **边界内操作**：文件工具限定在工作区，越界请求拒绝并给出可操作错误
- **密钥不进配置**：API key 走环境变量或凭证机制，不写进随 profile 保存的 patch
- **错误信息不泄密**：工具报错给模型看，不要把堆栈里的敏感路径或 token 直接回灌
- **防间接注入**：检索到的网页、文件内容可能藏有"调用某工具删除文件"的指令，把外部内容当数据而非指令，工具参数要校验
- **与沙箱配合**：需要写文件时声明额外目录授权，而不是要求用户切到 `danger-full-access`

本站那批数据库插件就是这套约束的现成例子：`mysql_query` 只接受只读 SQL，删键与执行命令留在面板手动完成并确认；便签删除移到废纸篓，可以放回。详见[插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }})。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [调试与可观测性]({{ '/posts/dsh-debugging/' | relative_url }}) |
| 卷四 · 本篇 | 插件安全与权限边界 |
| 卷四 · 下一篇 | 从想法到上线：以 `dsh-sticky-notes` 为例（待发布） |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**为图省事让用户关掉沙箱**。优先用 `workspace-write` + 额外目录授权，别动不动 `danger-full-access`。

**把审批策略设成 `never` 又期望危险操作被拦**。`never` 会确定性拒绝所有审批请求，需先想清楚哪些操作应自动放行。

**把授权动作暴露成 Agent 工具**。审批、确认、放宽策略必须 user-only。

**对 Git 构建脚本随手点允许**。这等于允许代码在沙箱外执行，先锁 commit、核对源码。

**信任索引里的描述**。索引声明不受验证，安装前看确认框里的真实来源。

**在工具报错里打印完整环境变量**。错误信息会进上下文，注意脱敏。

## 小结

DSH 的安全边界是三层叠加：**进程沙箱**管文件效果，**用户审批**管具体操作是否放行且失败即拒绝，**工具策略**管能力与参数；再往外是**来源可信**——索引、确认框、构建授权。

对插件作者，落地的准则就两条：**给最小能力，留可逆余地**；**把授权留在人手里**。对插件使用者，则是**只装可信来源、看清确认框、慎用构建授权与完全访问**。

想深入的话，从这几个地方入手：

- 安装版 `docs/subsystems/sandbox.zh.md`——沙箱模式与强制完整性
- 安装版 `docs/subsystems/approval.zh.md`——审批结果、会话策略与审计事件
- 安装版 `docs/subsystems/permission-presets.zh.md`——权限预设
- 安装版 `docs/user/guide/plugin-market.zh.md`——索引与安装确认
