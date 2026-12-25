---
icon: fas fa-puzzle-piece
order: 16
---

## DeepSeek Harness 插件系列

围绕 DeepSeek Harness 插件生态的中文系列：从安装使用，到开发、打包、发布与运维。

### 卷一 · 使用者入门

- [DSH 插件生态总览：安装、索引与工作流]({{ '/posts/dsh-plugin-overview/' | relative_url }}) — 公共安装步骤、索引源与插件对照表
- [便签（dsh-sticky-notes）]({{ '/posts/dsh-sticky-notes/' | relative_url }})
- [文件管理（dsh-file-manager）]({{ '/posts/dsh-file-manager/' | relative_url }})
- [JSON 编辑器（dsh-json-editor）]({{ '/posts/dsh-json-editor/' | relative_url }})
- [个税计算器（dsh-income-tax）]({{ '/posts/dsh-income-tax/' | relative_url }})
- [Redis 客户端（dsh-redis-client）]({{ '/posts/dsh-redis-client/' | relative_url }})
- [MySQL 客户端（dsh-mysql-client）]({{ '/posts/dsh-mysql-client/' | relative_url }})

### 卷二 · 插件开发基础

1. [第一个 DSH 插件]({{ '/posts/first-dsh-plugin/' | relative_url }})
2. [插件工具开发：从 defineTool 到策略与渲染]({{ '/posts/dsh-plugin-tool/' | relative_url }})
3. [插件配置与持久化]({{ '/posts/dsh-plugin-config/' | relative_url }})
4. [打包与安装：从 patch 到 bundle]({{ '/posts/dsh-bundle-package/' | relative_url }})
5. [发布插件与插件索引]({{ '/posts/publish-dsh-plugin-index/' | relative_url }})

### 卷三 · 进阶架构

6. [Cordis 框架入门：服务、事件与生命周期]({{ '/posts/cordis-fundamentals/' | relative_url }})
7. [通过提示词配置持久化插件：动态安装与 MCP 接入]({{ '/posts/dynamic-cordis/' | relative_url }})
8. [自定义 LLM 适配器]({{ '/posts/llm-adapter/' | relative_url }})
9. [Host 服务 + Client UI 组合：一个操作，两个调用方]({{ '/posts/host-ui-tools/' | relative_url }})

### 卷四 · 工程实践与运维

10. [版本兼容与 `engines.dsh`]({{ '/posts/engine-dsh-compatibility/' | relative_url }})
11. [调试与可观测性]({{ '/posts/dsh-debugging/' | relative_url }})
12. [插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})
13. [从想法到上线：以 `dsh-sticky-notes` 为例]({{ '/posts/dsh-plugin-journey/' | relative_url }})

> 卷二及之后的篇目将逐步发布；写作以 DSH 安装版官方文档为准，具体 API 与版本以本机安装版本为准。
