---
title: 代理、网络与公网部署
date: 2026-12-24 21:56:00 +0800
categories: [技术教程]
tags: [DSH 工作台, 网络]
---

这是「DSH 工作台教程系列」卷三第 1 篇。按安装版 `network-proxy.zh.md` 与 `public-deployments.zh.md` 整理代理与反向代理发布 Web UI 的关键配置。

## 在网络代理后面运行

DSH 会把出站请求——模型调用、web 搜索、页面抓取、走 HTTP 的 MCP 服务器——经由标准代理环境变量发出，**启动时读取，不需要其他配置**：

```sh
export HTTPS_PROXY=http://127.0.0.1:7890
export HTTP_PROXY=http://127.0.0.1:7890
```

可写进 shell 配置，也可写进 `$DSH_HOME/.env`（默认 `~/.dsh/.env`）；**导出的环境变量始终优先于该文件**。

两条重要规则：

1. **项目自己的 `.env` 不能设置它们**：它随 `git clone` 到来，DSH 宁可拒绝启动，也不让仓库决定流量去向
2. **需要凭据的代理**把凭据写在 URL 里，DSH 绝不回显该 URL，诊断只点名被拒绝的变量

### 为什么浏览器走代理、终端却不走

安装版指南解释得很清楚——不存在"所有软件都遵循的系统代理"：

| 机制 | 谁遵循 |
| --- | --- |
| 操作系统代理设置 | Safari、多数 macOS 原生应用、Chrome / Edge |
| `HTTP_PROXY` / `HTTPS_PROXY` 环境变量 | `curl`、`git`、`npm`、`pip`、DSH |
| TUN 模式（虚拟网卡） | 所有程序，且对应用透明 |

Clash 类工具的"系统代理"开关只写第一套，命令行工具看不到；开 TUN 模式后两者都工作。哪些路径保持直连，以安装版指南的"哪些保持直连"一节为准。

## 在反向代理之后发布 Web UI

`dsh --profile web` 在 loopback 端口提供 GUI，其他机器无法直接访问。前面的反向代理拥有外部链路（公开主机名、TLS、路径前缀），`--public-url` 告诉 DSH 浏览器实际使用的地址：

```sh
dsh --profile web --public-url https://app.example/ui/ --trusted-host app.example
```

### 代理必须做的五件事

| 要求 | 说明 |
| --- | --- |
| 保留浏览器可见的 `Host` | 栅栏比对收到的 Host 与被接受的 authority，不要改写成监听器地址 |
| 剥离挂载前缀 | `/ui/api/...` 必须以 `/api/...` 抵达监听器 |
| 转发升级请求 | 所有请求与 WebSocket 升级需带 `Upgrade` / `Connection` 头 |
| 改写 cookie 作用域 | 明文 HTTP 后端签发 host-only `Path=/` cookie，代理改为挂载路径并仅在 HTTPS 链路加 `Secure` |
| 重定向裸挂载 | `/ui` 必须以 `/ui/` 抵达；`/ui/` 是唯一入口，用于把启动 token 换成会话 cookie |

### 信任浏览器使用的 authority

栅栏接受 loopback、监听器绑定地址，以及每个由 `--trusted-host` 点名的 authority。浏览器以其他任何 authority 访问时，每个 API 调用都会得到 403。

> `--public-url` 只是公告（影响打印 URL、`DSH_WEB_URL` 与 agent 上下文中的 Web GUI URL），**不等于接纳**；要放行必须用 `--trusted-host`。

无论 TLS 在哪终止，都请把监听端口限制在可信代理或网络内。

## 部署检查清单

```markdown
- [ ] 出站代理环境变量已设置并验证模型可用
- [ ] 反向代理保留 Host、剥离前缀、转发 WebSocket
- [ ] cookie Path 与 Secure 已按 HTTPS 链路改写
- [ ] --public-url 与 --trusted-host 指向浏览器实际 authority
- [ ] loopback 监听端口未直接暴露到公网
- [ ] 用真实浏览器从外部地址登录并跑一条任务
```

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [会话互通、对话导入与定时任务]({{ '/posts/dsh-wb-sessions/' | relative_url }}) |
| 卷三 · 本篇 | 代理、网络与公网部署 |
| 卷三 · 下一篇 | [工作台排障与可观测性]({{ '/posts/dsh-wb-troubleshooting/' | relative_url }}) |
| 相关 | [插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }}) |
| 总览 | [DSH 工作台使用教程总览]({{ '/posts/dsh-wb-roadmap/' | relative_url }}) |
| 导航页 | [DSH 工作台系列]({{ '/dsh-workbench/' | relative_url }}) |

## 踩坑与最佳实践

**浏览器能联网但模型调不通**。检查环境变量代理，系统代理开关对 CLI 无效。

**把代理变量写进项目 `.env`**。DSH 会拒绝启动；写到 shell 或 `$DSH_HOME/.env`。

**外部访问全 403**。用 `--trusted-host` 点名浏览器 authority，别只设 `--public-url`。

**挂载路径下刷新或 WebSocket 失败**。检查前缀剥离、cookie Path 与升级请求转发。

**直接暴露监听端口**。限制在可信代理或网络内。

## 小结

- 出站请求走 `HTTP_PROXY` / `HTTPS_PROXY` 环境变量，启动时读取；项目 `.env` 不得设置
- 系统代理、环境变量、TUN 是三套独立机制，浏览器与终端表现不同是常见误会
- 公网发布 Web UI 需反向代理 + `--public-url` + `--trusted-host`，并处理 Host、前缀、WebSocket、cookie
- `--public-url` 用于公告，`--trusted-host` 决定放行

下一篇讲排障与可观测性。

想深入的话，从这几个地方入手：

- [软件工程：可观测性]({{ '/posts/se-observability/' | relative_url }})
- [ADE：调试、追踪与可观测性]({{ '/posts/ade-observability/' | relative_url }})
