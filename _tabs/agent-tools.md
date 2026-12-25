---
icon: fas fa-screwdriver-wrench
order: 11
---

## Agent Tools 开发教程系列

从设计第一个工具、参数与输出契约、错误恢复与安全边界，到测试评估与工具集治理的完整路径。

- [Agent Tools 开发学习路线总览]({{ '/posts/agent-tools-roadmap/' | relative_url }}) — 系列入口与阅读顺序

### 卷一 · 设计基础

1. [从零设计第一个 Agent Tool]({{ '/posts/tool-first/' | relative_url }})
2. [工具描述：写给模型的 API 文档]({{ '/posts/tool-description/' | relative_url }})
3. [Agent Tools 入门与实战]({{ '/posts/agent-tools-tutorial/' | relative_url }})（概念与六原则）

### 卷二 · 契约与健壮性

4. [参数 Schema 设计]({{ '/posts/tool-schema/' | relative_url }})
5. [返回值与输出契约]({{ '/posts/tool-output/' | relative_url }})
6. [错误设计与可恢复性]({{ '/posts/tool-errors/' | relative_url }})
7. [幂等、副作用与安全边界]({{ '/posts/tool-safety/' | relative_url }})

### 卷三 · 测试、治理与分发

8. [测试与评估工具]({{ '/posts/tool-evaluation/' | relative_url }})
9. [工具集治理与选择机制]({{ '/posts/tool-governance/' | relative_url }})
10. [实战：本站工具集的设计复盘]({{ '/posts/tool-journey/' | relative_url }})

> 本系列聚焦通用工具设计方法论；DSH `defineTool` 与 MCP 协议细节以链接引用站内已有文章。
