---
icon: fas fa-microchip
order: 18
---

## DeepSeek Harness 核心教程系列

从 Cordis 插件树、Agent 轮次生命周期、工具执行流水线到能力 Seams 与网关的内核机制路径。

- [DeepSeek Harness 核心教程总览]({{ '/posts/dsh-core-roadmap/' | relative_url }}) — 系列入口与阅读顺序

### 卷一 · 运行模型与架构

1. [DeepSeek Harness 入门与实战]({{ '/posts/deepseek-harness-tutorial/' | relative_url }})（概念基础篇）
2. [DSH 核心架构：Cordis、Profile 与组合树]({{ '/posts/dsh-core-architecture/' | relative_url }})
3. [Agent 轮次与步骤生命周期]({{ '/posts/dsh-core-lifecycle/' | relative_url }})
4. [会话、上下文与压缩]({{ '/posts/dsh-core-session/' | relative_url }})

### 卷二 · 工具、权限与执行控制

5. [工具执行流水线]({{ '/posts/dsh-core-tool-pipeline/' | relative_url }})
6. [审批、权限预设与沙箱]({{ '/posts/dsh-core-approval/' | relative_url }})
7. [PTC 与工具集治理]({{ '/posts/dsh-core-ptc/' | relative_url }})
8. [子 Agent、计划与目标]({{ '/posts/dsh-core-subagents/' | relative_url }})

### 卷三 · 扩展接缝与运维

9. [能力 Seams 与核心服务]({{ '/posts/dsh-core-seams/' | relative_url }})
10. [API Gateway 与 Typert]({{ '/posts/dsh-core-gateway/' | relative_url }})
11. [版本升级与一次完整轨迹复盘]({{ '/posts/dsh-core-upgrade/' | relative_url }})

> 机制类事实以安装版 `docs/architecture.zh.md`、`agent-lifecycle.zh.md`、`tool-execution-pipeline.zh.md` 与 `subsystems/*.zh.md` 为依据，具体 API 与分层优先级以你本机版本为准。
