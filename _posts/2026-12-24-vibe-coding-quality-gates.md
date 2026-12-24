---
title: 测试与 CI 兜底
date: 2026-12-24 15:27:00 +0800
categories: [技术教程]
tags: [Vibe Coding, CI, 质量门禁]
---

这是「Vibe Coding 教程系列」卷三第 2 篇。人肉审查会累、会漏，可靠的做法是**把验证交给自动化**：AI 自己能看见红灯并修正，人只需在绿灯之上做判断。

## Vibe Coding 为什么更需要门禁

传统编码里，开发者心里有实现过程，大致知道哪里可能出问题。Vibe Coding 里，代码由模型批量生成，**人对实现细节的直观把握变弱**，自动化检查的价值因此更高。

```text
人写的代码：靠理解 + 测试
AI 写的代码：更依赖测试 + 类型 + 门禁 + 审查
```

[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})里的每一条，在 Vibe Coding 里都更值钱。

## 本地快反馈 + CI 强门禁

```text
本地（秒级）   formatter + lint + 相关测试
PR / CI（分钟） 全量测试 + 类型 + 构建 + 安全扫描 + 链接检查
合并后         部署 + 冒烟检查
```

| 层 | 目的 | 谁看 |
| --- | --- | --- |
| 本地检查 | AI 当场看到错误并自修 | AI + 人 |
| CI 门禁 | 坏代码进不了主干 | 自动化 |
| 人工审查 | 判断取舍、安全与需求一致 | 人 |

**让 AI 自己跑本地检查**是效率关键：把"运行测试并修复到通过"写进任务，循环就把反馈闭环了（见[迭代循环]({{ '/posts/vibe-coding-iteration/' | relative_url }})）。

## 给 AI 的验证指令模板

```text
完成后依次执行并报告结果：
1. npm run lint
2. npx tsc --noEmit
3. npm test
4. npm run build

任何一步失败就根据报错修复，不要跳过、不要修改或删除已有测试来让它通过。
```

最后一句是护栏，防止"改测试换绿灯"。

## 门禁里该放什么

按[软件工程质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})的清单，Vibe Coding 尤其看重：

| 检查 | 拦住 AI 的哪类问题 |
| --- | --- |
| 类型检查 | 幻觉字段、错误参数 |
| 单元测试 | 逻辑错误、边界遗漏 |
| Lint | 未使用变量、明显坏实践 |
| 构建 | 缺失依赖、语法与打包问题 |
| 死链/资源检查 | 错误路径、拼错的文件名（本站用 htmlproofer） |
| 密钥扫描 | 误把凭据写进代码 |
| 依赖审计 | 引入有漏洞的包 |

本站的 `.github/workflows/pages-deploy.yml` 就是最小可用门禁：`jekyll build` + `htmlproofer`，任何一步失败都不发布（见[ GitHub Actions 教程]({{ '/posts/github-actions-tutorial/' | relative_url }})）。

## 测试是 AI 最好的规格说明

给 AI 写测试，比写长篇文字约束更可靠：

```text
先补测试并确认失败，再实现：
- 输入空字符串 → 返回 []
- 输入含重复 → 去重且保序
- 输入 None → 抛 TypeError
实现后让测试全绿。
```

测试把"怎么算对了"变成**机器可判定的事实**，不依赖模型对文字的理解。这也是[可测性设计]({{ '/posts/se-testability/' | relative_url }})在 AI 协作里的放大价值。

## 概率性产出的门禁：Evals

当产出不是确定性代码，而是 AI 应用本身（提示词、Agent、RAG），传统断言不够用，需要[ Agent 评估（Evals）]({{ '/posts/agent-evals-tutorial/' | relative_url }})：

- 建基准用例集，改一处跑一遍
- 确定性断言优先，主观维度用模型裁判
- 对比成功率、成本、轨迹，而不是只看"感觉变好了"

**确定性部分用单元测试锁死，不确定性部分用 Evals 量化**——两者配合才兜得住。

## 门禁别变成瓶颈

- 快的检查放前面，失败了就别跑慢的
- 缓存依赖，避免每轮重装（见[ CI/CD 流水线设计]({{ '/posts/se-cicd-pipeline/' | relative_url }})）
- 老项目循序渐进：先对新代码严格，逐步治理存量
- 门禁太慢，AI 和人都会绕开它

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [审查 AI 写的代码]({{ '/posts/vibe-coding-review/' | relative_url }}) |
| 卷三 · 本篇 | 测试与 CI 兜底 |
| 卷三 · 后续 | [什么时候不该 Vibe Coding]({{ '/posts/vibe-coding-limits/' | relative_url }}) · [实战复盘]({{ '/posts/vibe-coding-journey/' | relative_url }}) |
| 相关 | [静态分析与质量门禁]({{ '/posts/se-quality-gates/' | relative_url }}) · [Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }}) |
| 总览 | [Vibe Coding 学习路线总览]({{ '/posts/vibe-coding-roadmap/' | relative_url }}) |
| 导航页 | [Vibe Coding 系列]({{ '/vibe-coding/' | relative_url }}) |

## 踩坑与最佳实践

**让 AI 自己跑检查却不禁止改测试**。必须明确"不许放宽断言"。

**只靠人肉审查不做自动化**。会漏、会累、不可持续。

**门禁堆太多太慢**。分层、缓存、快检查在前。

**AI 应用只写单元测试**。确定性代码用测试，概率性行为用 Evals。

**CI 红着还合并**。门禁失效等于没有门禁。

## 小结

- Vibe Coding 更依赖自动化兜底，因为人对批量生成代码的直观把握变弱
- 本地快反馈让 AI 自修，CI 强门禁拦住坏代码，人审做最终判断
- 测试是最可靠的规格说明，先写测试再实现
- 概率性产出用 Evals 量化，确定性代码用单元测试锁死
- 门禁要快且不可绕过，否则会被忽略

下一篇讲边界：什么时候不该用 Vibe Coding。

想深入的话，从这几个地方入手：

- [静态分析与质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})
- [CI/CD 流水线设计]({{ '/posts/se-cicd-pipeline/' | relative_url }})
- [Agent 评估（Evals）入门与实战]({{ '/posts/agent-evals-tutorial/' | relative_url }})
