---
title: DeepSeek Harness 入门与实战
date: 2026-12-23 12:22:00 +0800
categories: [技术教程]
tags: [DeepSeek Harness, DSH, Agent, AI]
---

上一篇讲了 Harness 工程的理论——Agent = Model + Harness，以及规则、工具、上下文、循环、权限、记忆、评估七大组件。这篇讲一个真实的 Harness：**DeepSeek Harness（DSH）**。

这个博客本身就是用 DSH 维护的：写文章、跑 Jekyll 构建、提交推送、排查问题，都在它里面完成。下面按"是什么 → 怎么上手 → 内部怎么跑 → 怎么扩展"的顺序讲，内容以当前安装版（写作时为 `0.3.0-rc.2`）的官方文档为准，具体以你本机版本为准。

> 本篇是 [DeepSeek Harness 核心教程系列]({{ '/dsh-core/' | relative_url }}) 的概念基础篇；内核架构、轮次生命周期、工具流水线与能力 Seams 见[系列总览]({{ '/posts/dsh-core-roadmap/' | relative_url }})。

## DSH 是什么

DeepSeek Harness 是一个可配置、可扩展的 Agent Harness。它把大模型包成能干活的开发助手：读写文件、执行命令、调用工具、委派子代理、维护计划，并在需要时向你请求审批。

如果对照上一篇的七个组件，DSH 的对应关系是：

| Harness 组件 | DSH 里的实现 |
| --- | --- |
| 系统规则 | `ctx.systemPrompt` 组装提示词片段与工具 schema |
| 工具 | `ctx.tools` 作用域注册表 + 带把关的执行流水线 |
| 上下文 | `dsh-compaction-basic`、`dsh-compaction-tool-result-pruner` |
| 循环 | `ctx.agentLoop` 默认驱动器 |
| 权限与审批 | `dsh-base` 提供的沙箱与审批策略 |
| 状态与记忆 | `ctx.sessions`、仅追加会话日志、SQLite 持久化 |
| 可观测性 | `cordis_inspect`、`session_trace`、`--dump-config` |

它不只是"一个聊天客户端"，而是一套**由插件拼装出来的运行框架**。

## 核心架构

### Cordis：一切皆插件

DSH 底层是 Cordis 框架。产品每一部分都是插件——模型适配器、工具注册表、会话日志、甚至 agent loop 本身——因此每个都可以从配置替换。

两个关键设计：

- **没有特权内核**：扩展 DSH 的方式是把插件挂载到其他插件旁边，不需要给核心打补丁
- **注册是可逆副作用**：插件挂载时注册服务、监听事件，卸载时这些副作用会撤销

插件通过共享上下文 `ctx` 贡献服务，彼此解耦。

### Profile 与组合包

运行中的 `dsh` 是一棵插件树，由启动时按序叠加的各层组合而成：

- **Profile**：存放在 Harness home 中的具名组装，列出自己叠放的组合包、树外插件，以及用户自己的 `cordis.patch.yml`
- **组合包（bundle）**：Cordis 配置项及其挂载代码的分发格式，插入的内容始终可被上层 patch 覆盖

两者在 `package.json` 里分别通过 `dsh.profile` 和 `dsh.bundle` 声明。

常用启动方式：

```bash
dsh --profile web           # Web UI
dsh --profile desktop       # 桌面端保留 profile
dsh --profile headless      # 无界面
dsh --profile sdk           # TypeScript/Python SDK 默认
dsh --profile plugin ...    # 插件管理命令（plugin 必须用 --profile 指定）
```

想看当前 profile 合成后的完整配置树：

```bash
dsh --profile web --dump-config
```

打印出来的每一条都可以被你自己的 patch 替换——这是理解 DSH 可配置性最直接的入口。

### 核心服务 seam

| 服务 | 职责 |
| --- | --- |
| `ctx.sessions` | 会话事件定义、仅追加日志与内存存储 |
| `ctx.systemPrompt` | 提示词片段与工具 schema 的组装 |
| `ctx.tools` | 作用域化工具注册表与执行流水线 |
| `ctx.agents` | Agent 接口与活跃注册表 |
| `ctx.agentLoop` | 默认循环驱动器 |
| `ctx.llm` | 消息与流式词汇表、适配器 seam |

### 三类事件域

| 域 | 例子 | 特点 |
| --- | --- | --- |
| 会话事件 | `session/event`、`tool/result` | 持久事实，重载后仍在 |
| Agent 事件 | `agent/pre-step`、`agent/request`、`agent/status` | 实时协调，观察或拦截进行中的工作 |
| 能力事件 | `fs/*`、`tools/*`、`telemetry/*` | 附加策略与适配器 |

区分"持久事实"和"实时控制"很重要：需要回放、跨重启保留的用会话事件；要拦截或观察运行中的用 Agent 事件。

## 快速上手

### 1. 配置模型

打开**设置 → 模型**，填入 DeepSeek API 密钥并保存。模型路由立即可用，不用重启。需要其他提供方或自定义 OpenAI 兼容端点，看配置指南。

### 2. 选择工作区

点击**选择工作区**，添加项目目录并选中。选中工作区前，会话输入框不可用——DSH 的文件与命令操作都限定在工作区范围内。

### 3. 运行任务

启动会话，直接说需求，例如：

```text
Summarize this repository and identify its main packages.
```

Agent 会读取和编辑工作区文件、运行命令、委派工作并维护计划。如果某项操作按当前权限策略需要审批，界面会先询问你。

### 4. 桌面端与 CLI

Electron 桌面端携带精确匹配的 DSH 生产运行时，保留 `$DSH_HOME/profiles/desktop`，与 npm CLI 共享产品数据，但包、启用选择和锁文件保持独立。桌面端内置 CLI 管理其已初始化的插件。

> 注意 Node 版本要求：当前安装版要求 `^24.22.3 || >=26.13.1`，用命令行启动时先确认环境。

## 一轮任务是怎么跑的

理解 DSH 的运行机制，先分清两个词：

- **步骤（step）**：一次模型请求加上它调用的工具
- **轮次（turn）**：包含零个或多个步骤，领取首条输入时打开，不再欠下工作时关闭

一个轮次的简化链路（完整版见官方文档的时序图）：

```text
turn/start
  ├─ 领取输入与排队消息
  ├─ 组装系统提示词 + 当前可用工具 schema（ToolStep）
  ├─ agent/pre-step → 接纳、改写或拒绝这一步
  ├─ step/start
  │   ├─ agent/request → 绑定模型适配器
  │   ├─ 流式调用模型 → llm/stream
  │   ├─ 提交 assistant/message
  │   ├─ tool/call → tools/pre-execute → execute → post-execute → tool/result
  │   └─ step/end
  ├─ 还有待做工作 → 进入下一个步骤
  └─ turn/end
```

几个值得注意的设计：

- **瀑布式事件**（`agent/pre-step`、`agent/request`、`llm/stream`、`tools/*`）的监听器必须调用 `next()` 才能把控制权交下去，因此能层层包装或拦截
- **取消安全**：在关键异步阶段取消，不会提交任何系统或用户消息
- **上下文压缩**：`dsh-compaction-basic` 在 `agent/pre-step` 阶段处理上下文压力，先做工具结果剪枝（`dsh-compaction-tool-result-pruner`），必要时再摘要；规范性的上下文溢出则由 `agent/request-error` 处理
- **可回放**：`session/event` 保存全部持久事实，转储和回放都基于它；`agent/*` 是实时协调接口

这套设计的意义是：每一环都有明确的扩展点，你能在不改动核心的情况下插入自己的策略。

## 工具与技能体系

### 工具按 seam 注册

模型可见的工具来自 `ctx.tools`，由各工具插件按作用域注册。工具目录（`docs/tool-catalog.zh.md`）列出了完整清单，常见几类：

| 类别 | 代表工具 |
| --- | --- |
| 文件读写 | `read`、`edit`、`write`、`apply_patch` |
| 搜索发现 | `glob`、`grep`（内置 ripgrep，无需本机安装） |
| 命令执行 | `bash`、`terminal_*`、`job_*` |
| 任务协作 | `todo_write`、`subagent`、`send_message`、`wait_agent` |
| 目标与定时 | `create_goal`、`schedule_*` |
| 扩展与检查 | `plugin_manager`、`cordis_inspect`、`skill` |
| 网络与交付 | `web_search`、`web_fetch`、`present` |

工具调用经过 `tools/pre-execute → execute → post-execute` 的把关流水线；部分工具根据权限策略需要审批，工作区外的路径会被拒绝。

### Skill：按需加载的指令包

Skill 是打包好的任务指令，由 `skill` 工具按需加载进上下文。和上一篇讲的上下文工程一致——不是把所有规则常驻，而是需要时再取，节省注意力预算。

### 结合本站的真实工作流

维护这个博客时，一次典型更新在 DSH 里是这样跑的：

```text
用户："写一篇 X 教程，提交推送"
  1. 读 _config.yml、现有 _posts/、相关配置 → 了解约定（read / glob）
  2. 写新文章到 _posts/ → 写文件（write / apply_patch）
  3. 跑 jekyll build + htmlproofer → 执行验证（bash，带审批策略）
  4. git add / commit → 执行（bash）
  5. git push → 执行（bash，可能需要审批）
  6. curl 验证线上页面 → 执行（bash）
  7. todo_write 记录进度，发现的问题写入 .learnings/
```

每一步用到的都是上面那批工具；危险的写操作与推送由审批策略把关；项目约定（`SOUL.md`）常驻，具体经验（`.learnings/`）按需检索。这正好是上一篇 Harness 工程理论在现实中的落地。

## 扩展 DSH

### 安装插件与插件索引

DSH 内置插件管理器（`plugin_manager`），也支持第三方插件索引：

1. 打开**插件** → **实验性插件** → 开启**自定义插件索引**
2. **发现**标签 → **添加索引源**，填一个 `https:` 的索引 JSON URL
3. 搜索卡片，点**安装**，在确认框核对来源（npm 包与注册表，或 Git 仓库与提交）

索引是第三方内容，DSH 只校验格式、不验证声明，所以只添加可信来源，安装前核对来源信息。本站的 DSH 插件文章里那个索引地址，就是这种自定义插件索引。

> 索引源属于当前 profile；`http:` 索引在网络路径上可能被篡改，优先用 `https:`。

### 版本兼容

插件通过 `engines.dsh` 声明支持的 DSH 版本范围，安装与激活时按**运行中的精确版本**检查。预发布版本参与匹配，例如运行 `0.2.2-alpha.2` 时 `^0.2.2` 会拒绝，需要写成 `^0.2.2-alpha.2`。

### 用 patch 定制配置

用户的 `cordis.patch.yml` 是分层叠加的最高层，可以覆盖任何组合包里的条目。以启用默认关闭的跨 Session 消息工具为例，在 profile 的 patch 里追加：

```yaml
- id: tool-session-control
  disabled: false
```

重启 profile 后，`session_send_message` 就可用了。用 `dsh --profile <name> --dump-config` 可以先检查合成结果里该条目是否真的变成了 `disabled: false`。

> 这类工具默认关闭是有原因的：启用后 Agent 可以向其他 Session 发消息，包括工作区之外的 Session，且运行时不限制消息速率或转发跳数。只在确实需要时开启。

## 排查与可观测性

| 手段 | 用途 |
| --- | --- |
| `cordis_inspect` | 只读检查运行时的服务、事件、Config、工具 schema、Client Slots |
| `dsh --dump-config` | 查看合成后的完整插件配置树 |
| `session_trace` / `session_event_search` | 回放会话事件、排查工具调用链 |
| `job_list` / `job_output` | 查看后台任务状态与输出 |
| 审批提示 | 确认某次操作具体要做什么、影响什么 |

遇到"Agent 行为不对"，优先看轨迹而不是猜模型：当时上下文里有什么、选了哪个工具、传了什么参数、工具返回了什么、哪一步触发了审批。多数问题出在配置、工具描述或权限策略，而不是模型本身。

## 踩坑与最佳实践

**先确认版本**。插件兼容性按运行版本精确检查，升级 DSH 后装不上的插件先看 `engines.dsh`。

**工作区要选对**。文件和命令都限定在工作区，没选中或选错了，Agent 看不到目标文件。

**别把审批全关掉**。审批是安全边界，尤其涉及删除、推送、外部请求时。

**profile 分开用**。开发、实验、稳定工作流可以用不同 profile，避免插件和配置互相干扰。

**插件来源要可信**。第三方插件和插件索引能执行本地代码，安装前核对来源。

**用 dump-config 验证配置**。改了 patch 不确定是否生效，先 `--dump-config` 看合成结果。

**上下文压力交给压缩机制**。长任务不要硬撑，让剪枝和摘要策略发挥作用；必要时主动开新会话并写交接摘要。

## 小结

DeepSeek Harness 是上一篇 Harness 工程理论的一个真实落点：Cordis 让一切皆插件，Profile 与组合包提供分层配置，会话事件与 Agent 事件撑起可回放、可拦截的运行循环，`ctx.tools` 与审批策略把能力边界管住，Skill 与插件索引让能力可持续扩展。

理解它的关键不是记住所有包名，而是抓住三条线：**分层组装**（profile → bundle → patch）、**可逆插件**（注册即副作用，卸载即撤销）、**明确事件域**（持久事实 vs 实时控制）。把这三条看懂，读它的官方文档和配置树就顺了。

想深入的话，从这几个地方入手：

- 安装目录下的 `docs/architecture.zh.md`——架构与轮次流程
- `docs/agent-lifecycle.zh.md`——完整时序图
- `docs/tool-catalog.zh.md`——所有工具的确切 schema
- `docs/user/guide/index.zh.md`——用户上手指南
- `dsh-doc` skill——关于当前安装版本的查询入口
- 本站的 Harness 工程教程——先看理论，再看这个实现

> 最好的学习方式是拿 `dsh --profile web --dump-config` 看一遍自己机器上的真实配置树，再对照架构文档找出每一层来自哪个组合包。走一遍，整个系统就立体了。
