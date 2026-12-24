---
title: JavaScript 学习路线总览
date: 2026-12-24 12:45:00 +0800
categories: [技术教程]
tags: [JavaScript, 学习路线]
---

这是「JavaScript 教程系列」的总入口。这个博客之前已经写了 [nvm]({{ '/posts/nvm-tutorial/' | relative_url }})、[npm]({{ '/posts/npm-tutorial/' | relative_url }})、[pnpm]({{ '/posts/pnpm-tutorial/' | relative_url }}) 三篇工具链文章，但语言本身还没系统讲过。这篇把整套学习路径铺开，方便按顺序读或按需查。

## 为什么系统学 JavaScript

JavaScript 是 Web 的原生语言，也是 Node.js 的服务端语言。它有几个容易让人困惑的地方：

- 动态类型，没有编译期类型检查
- 原型继承，和 Java/C++ 的类继承思路不同
- 单线程 + 事件循环，异步模型和其他语言差异大
- 生态庞大：模块规范、包管理器、构建工具、框架轮番演进

零散查资料容易"会用但说不清为什么"，系统过一遍能把这些碎片拼成完整模型。

## 学习路线

```text
工具链（已有）：nvm → npm / pnpm
        ↓
卷一 · 语言核心：语法 → 内置 API → 原型与 this → 模块 → 错误 → 事件循环
        ↓
卷二 · 异步编程：Promise → async/await → Stream → 并发实战
        ↓
卷三 · 浏览器与 DOM：事件 → Fetch/CORS → 存储
        ↓
卷四 · 工程化：TypeScript → Vite → 测试 → 规范与 CI
```

卷一和卷二是地基，卷三面向浏览器开发，卷四面向真实项目。按这个顺序读最顺；已经有基础的话可以直接跳到需要的卷。

## 篇目导航

侧栏 [JavaScript 系列]({{ '/js/' | relative_url }}) 页面有完整目录，下面按卷列出。

### 卷一 · 语言核心

| # | 篇目 | 状态 |
| --- | --- | --- |
| 1 | [JavaScript 入门与实战：变量、类型与函数]({{ '/posts/javascript-basics/' | relative_url }}) | 已发布 |
| 2 | [数组、对象与常用内置 API]({{ '/posts/javascript-collections/' | relative_url }}) | 已发布 |
| 3 | [原型、类与 this]({{ '/posts/javascript-prototype-this/' | relative_url }}) | 已发布 |
| 4 | [模块系统：从 CommonJS 到 ESM]({{ '/posts/javascript-modules/' | relative_url }}) | 已发布 |
| 5 | [错误处理与调试]({{ '/posts/javascript-errors/' | relative_url }}) | 已发布 |
| 6 | [事件循环与并发模型]({{ '/posts/javascript-event-loop/' | relative_url }}) | 已发布 |

### 卷二 · 异步编程

7. [Promise 入门与实战]({{ '/posts/javascript-promise/' | relative_url }})
8. [async/await 与异步流程控制]({{ '/posts/javascript-async-await/' | relative_url }})
9. [异步迭代与 Stream]({{ '/posts/javascript-streams/' | relative_url }})
10. [实战：写一个并发请求与重试工具]({{ '/posts/javascript-concurrency-tool/' | relative_url }})

### 卷三 · 浏览器与 DOM

11. [浏览器运行环境与事件机制]({{ '/posts/javascript-dom-events/' | relative_url }})
12. [Fetch、CORS 与网络请求]({{ '/posts/javascript-fetch-cors/' | relative_url }})
13. [浏览器存储与本地状态]({{ '/posts/javascript-storage/' | relative_url }})

### 卷四 · 工程化与 TypeScript

已有工具链：[nvm]({{ '/posts/nvm-tutorial/' | relative_url }}) · [npm]({{ '/posts/npm-tutorial/' | relative_url }}) · [pnpm]({{ '/posts/pnpm-tutorial/' | relative_url }})

14. [TypeScript 入门与实战]({{ '/posts/typescript-basics/' | relative_url }})
15. [构建工具：Vite 与打包]({{ '/posts/vite-bundler/' | relative_url }})
16. [JavaScript 测试入门]({{ '/posts/javascript-testing/' | relative_url }})
17. [代码规范与质量工具]({{ '/posts/javascript-quality-ci/' | relative_url }})

## 怎么学这套教程

- **每篇都能单独跑**：代码例子优先用 Node.js 直接执行，不需要装复杂框架
- **按顺序读卷一和卷二**：变量、函数、模块、事件循环、Promise 是后面所有内容的前置
- **边读边敲**：JavaScript 是解释型语言，打开终端就能试，改一行看输出变化最快
- **配合 Evals 思维**：写小工具时给它加几个断言，验证行为符合预期（见[ Agent 评估入门与实战]({{ '/posts/agent-evals-tutorial/' | relative_url }})）

## 和其他系列的关系

| 已有系列 | 关联 |
| --- | --- |
| [Git]({{ '/posts/git-tutorial/' | relative_url }}) / [SSH]({{ '/posts/ssh-tutorial/' | relative_url }}) | 工具链与代码管理基础 |
| [GitHub Actions]({{ '/posts/github-actions-tutorial/' | relative_url }}) | 卷四的质量工具与 CI 集成 |
| [LLM]({{ '/posts/llm-tutorial/' | relative_url }}) / [Agent Tools]({{ '/posts/agent-tools-tutorial/' | relative_url }}) | Node/JS 是 AI 应用常见开发语言 |
| [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) | DSH 插件本身用 TypeScript 编写 |

## 小结

这套系列想把 JavaScript 从"零散会用"讲成"有完整心智模型"：先装好环境，再吃透语言核心与异步模型，然后进入浏览器或工程化方向。

想马上动手，从[第一篇]({{ '/posts/javascript-basics/' | relative_url }})开始；想先看模块或事件循环，直接点上面对应的链接。

> 最好的学习方式是每读完一篇，用自己的话把核心机制复述一遍，再写个小例子验证。JavaScript 的概念不多，但每个都值得亲手试。
