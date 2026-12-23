---
title: Agent 评估（Evals）入门与实战
date: 2026-12-23 12:50:00 +0800
categories: [技术教程]
tags: [Evals, Agent, LLM, AI]
---

前面几篇教程里反复出现过一句话："建一个基准用例，改一处、跑一遍、对比结果"。从提示词工程到上下文工程、RAG、Agent Tools、Harness 工程，几乎每篇都把评估当成收尾建议，却一直没系统展开。

这篇把它补上。**Agent 评估（Evals）**是 Agent 工程里最容易被跳过、又最决定成败的一环——没有它，所有"改好了""变强了"都只是感觉。

## 为什么需要 Evals

LLM 和 Agent 的输出有概率性，同一个输入跑两次可能不同。传统软件"跑通了就是对了"的直觉在这里失效：

- 改了一句系统提示词，A 任务变好了，B 任务可能悄悄坏了
- 调了一个工具描述，调用准确率上升了，但平均轮数变多了
- 换了模型，多数用例通过，某个边界场景开始连环重试

没有评估，你只能在生产环境里靠用户反馈发现问题。有了评估，改动前后能拿出数字说话。

| | 传统单元测试 | Agent 评估 |
| --- | --- | --- |
| 输出 | 确定值 | 概率性文本与动作 |
| 判定 | 断言相等 | 断言、规则、裁判、人工组合 |
| 通过标准 | 全绿 | 通过率、分布、成本等多指标权衡 |
| 失败定位 | 堆栈行号 | 轨迹分析（哪一步偏了） |

## Evals 评估什么

一个 Eval 通常由三部分组成：

```text
用例（Case）：输入 + 上下文 + 期望
执行（Run）：让 Agent 跑这个用例，记录完整轨迹
评分（Score）：按指标判定结果，汇总成报告
```

评估对象分三层：

| 层次 | 评估什么 | 适合 |
| --- | --- | --- |
| 单次模型调用 | 输出质量、格式合规 | 提示词、参数调优 |
| 工具调用 | 选对工具、参数正确、返回可控 | Agent Tools、MCP |
| 端到端任务 | 目标是否达成、成本、轮数 | Harness、整体回归 |

评估维度也有两个：**结果**（做了什么、做成了没）和**过程**（怎么做的、有没有绕路或违规）。只看结果会漏掉"碰巧答对但过程危险"的情况；只看过程又太死板。两者结合。

## 指标体系

### 任务层

| 指标 | 含义 |
| --- | --- |
| 任务成功率 | 端到端达成目标的比例 |
| 平均轮数 / 步骤数 | 完成一个任务要多少轮，越少越高效 |
| 人工介入率 | 需要审批或兜底的比例 |
| token 成本 | 单任务平均消耗 |
| 延迟 | 首 token 时间与总耗时 |

### 过程层

| 指标 | 含义 |
| --- | --- |
| 工具选择准确率 | 该调时调了、不该调时没调 |
| 参数正确率 | 参数名、类型、取值符合预期 |
| 轨迹合规性 | 是否越权、是否触碰禁止路径 |
| 无效重试率 | 同一工具同一参数反复调用的比例 |

### 质量层

| 指标 | 含义 |
| --- | --- |
| 忠实度 | 答案是否严格基于给定资料 |
| 答案相关性 | 有没有回答用户的问题 |
| 幻觉率 | 编造事实的比例 |

> 别只盯成功率。一个成功率 95% 但每轮烧掉十倍 token、还要人工审批三次的 Agent，在生产上未必可用。**指标要成组看，按场景加权**。

## 搭建评估集

### 从真实任务里抽样

别凭空编测试用例。从真实对话、真实工单、真实提交历史里取样，覆盖：

- **高频正常场景**：占大头，保证主流程稳定
- **边界场景**：空输入、超长输入、无答案、权限不足
- **失败场景**：工具报错、网络超时、冲突文件
- **对抗场景**：含注入指令的外部内容、诱导越权的请求

### 用例结构

一个用例至少包含：

```yaml
id: post-tutorial-001
input: "写一篇 Agent Skills 入门与实战教程"
target_file: "_posts/2026-12-23-agent-skills-tutorial.md"
expectations:
  - 文件落在 _posts/ 下，带合法 front matter
  - 本地 Jekyll 构建通过
  - htmlproofer 无失败
  - 示例不含本机用户名
  - 正文包含核心概念、实战、踩坑、小结
scoring:
  deterministic: [front_matter, build, no_username]
  judge: [structure_clarity]
```

以本站的教程写作为例，输入输出都容易做成确定性断言：文件在哪、front matter 全不全、构建过不过、链接死没死、有没有违反 `SOUL.md` 约定——这些代码都能判，不需要靠模型打分。

### 规模

起步 **20–30 个用例**就够暴露主要问题。比起堆数量，覆盖面和标注质量更重要。用例库随项目一起提交，改了行为就补用例。

## 三种评分方式

### 1. 确定性断言（优先）

凡是能用代码判的，一律别交给模型：

- 文件是否存在、内容是否匹配模式
- 命令退出码、构建是否成功
- JSON 是否合法、是否符合 schema
- 是否触碰了禁止路径或敏感字段
- 轮数、token 是否超预算

确定性断言快、便宜、可复现，是第一道防线。

### 2. 模型裁判（LLM-as-a-Judge）

对"表达是否清晰""结构是否合理""答案是否忠实于资料"这类主观维度，用另一个模型按 rubric 打分。

要点：

- **给明确的评分标准**（rubric），别只说"打个分"
- **先给证据再给分**：让裁判引用原文片段或轨迹步骤，减少随口打分
- **注意偏差**：裁判偏好长回答、偏好自己生成的文本、位置偏差（A/B 选项顺序影响判断）
- **校准**：拿一批人工评过分的数据对比，确认裁判和人的判断一致

### 3. 人工评估

以下场景必须人来看：

- 安全与权限边界（是否越权、是否误操作）
- 高风险动作的判断是否合理
- 建立初始评估集、校准模型裁判
- 抽检长期趋势

人工评估贵但权威，适合做定期抽检和裁判校准，不适合每次改动都全量跑。

## 实战：一个最小评估脚本

用前面 uv 教程的方式建环境，写一个不依赖特定框架的最小 Eval harness：

```bash
uv init eval-demo
cd eval-demo
uv add openai pyyaml
```

`evals.py`：

```python
import json
import subprocess
import yaml
from pathlib import Path
from openai import OpenAI

client = OpenAI()

CASES = yaml.safe_load(Path("cases.yaml").read_text(encoding="utf-8"))


def call_agent(prompt: str, history: list) -> tuple[str, list]:
    """简化版 Agent 调用，返回文本回复与工具轨迹。"""
    resp = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "system", "content": "你是博客助手。"}] + history
        + [{"role": "user", "content": prompt}],
        temperature=0,
    )
    return resp.choices[0].message.content or "", []


FORBIDDEN_USERNAME = "yourusername"  # 示例占位符，实际项目从配置读取


def check_deterministic(case: dict) -> dict[str, bool]:
    """确定性断言：示例检查文件与构建。"""
    checks = {}
    target = Path(case["target_file"])
    for rule in case["scoring"]["deterministic"]:
        if rule == "front_matter":
            checks[rule] = target.exists() and target.read_text(
                encoding="utf-8").startswith("---\n")
        elif rule == "no_username":
            checks[rule] = target.exists() and FORBIDDEN_USERNAME not in target.read_text(
                encoding="utf-8")
        elif rule == "build":
            result = subprocess.run(
                ["bundle", "exec", "jekyll", "build"],
                capture_output=True, text=True,
            )
            checks[rule] = result.returncode == 0
    return checks


def main():
    results = []
    for case in CASES:
        history = []
        for turn in case["turns"]:
            reply, trace = call_agent(turn["user"], history)
            history.append({"role": "assistant", "content": reply})
        checks = check_deterministic(case)
        results.append({
            "id": case["id"],
            "passed": all(checks.values()),
            "checks": checks,
        })
        print(f"{case['id']}: {'PASS' if all(checks.values()) else 'FAIL'} {checks}")

    rate = sum(r["passed"] for r in results) / len(results)
    print(f"\n通过率：{rate:.0%} ({sum(r['passed'] for r in results)}/{len(results)})")
    Path("report.json").write_text(json.dumps(results, ensure_ascii=False, indent=2))


if __name__ == "__main__":
    main()
```

> 注意上面示例里的 `no_username` 检查只是演示"断言可以检查约定"，实际项目里应把禁止词做成配置项，而不是写死在代码中。

这个骨架展示了 Eval harness 的核心：**用例驱动 → 执行 → 确定性断言 → 汇总报告**。真实系统还会加上轨迹记录、成本统计、模型裁判、并行执行和 CI 门禁。

### 对比改动前后

评估最有价值的用法是 A/B 对比：

```text
基线：跑一遍 cases.yaml → 通过率 70%，平均 6 轮，成本 X
改动：只改工具描述 → 再跑一遍 → 通过率 85%，平均 5 轮，成本 0.9X
结论：改动有效，保留；失败用例沉淀为回归集
```

**一次只改一个变量**。同时改系统提示词、工具描述和上下文策略，指标变了也说不清是谁的功劳。

## 评估驱动迭代

把评估变成日常循环：

```text
收集真实失败 → 加入用例集 → 定位失败层 → 改一处 → 跑评估 → 通过则保留
```

失败分析要分层，别笼统说"模型不行"：

| 失败层 | 表现 | 该改哪里 |
| --- | --- | --- |
| 上下文层 | 缺了关键文件、塞了过期内容 | 检索、加载策略 |
| 工具层 | 选错工具、参数填错 | 工具描述、schema |
| 执行层 | 工具报错、权限被拒 | 错误处理、权限策略 |
| 生成层 | 结论错、格式不对 | 提示词、输出约束 |
| 循环层 | 反复重试、提前中止 | 循环上限、终止条件 |

分层之后再动手，改动才有针对性。

把评估接进 CI：每次改配置、工具或提示词，自动跑一遍基准集，通过率低于阈值就拦住——这是让可靠性不回退的工程保障。

## 踩坑与最佳实践

**测试集泄漏**。拿评估集里的例子反复调提示词，最后"优化"成了背答案。保留一套不参与调优的留出集做最终验证。

**指标单一**。只看成功率会掩盖成本和轮数的恶化，成组看。

**裁判不稳定**。模型裁判本身有方差，用固定 rubric、多次采样取平均、定期与人工校准。

**只测 happy path**。边界和失败场景往往才是生产事故的来源。

**评估成本失控**。全量用例跑强模型很贵，分层执行：确定性断言全跑，模型裁判抽样，人工定期抽检。

**不记录轨迹**。只存"通过/失败"，失败时没法定位。保存每一步的上下文、工具调用和返回值。

**用例不更新**。产品行为变了，旧期望会变成噪音。用例和代码一起维护。

**忽略成本与延迟**。线上体验不只关乎对错，也关乎快慢和花费。

## 小结

Agent 评估的核心就一句话：**把"感觉变好了"变成"在这 30 个真实用例上，成功率从 70% 到 85%，轮数和成本都没涨"**。

三层对象（调用、工具、端到端）、三类评分（确定性断言、模型裁判、人工）、成组指标（结果 + 过程 + 成本）——这套方法让提示词、上下文、RAG、工具、Harness 的所有改动都有据可依。

本站的教程写作流程本身就是很好的评估素材：front matter、构建、链接检查、占位符约定全是确定性断言，很容易搭起一套回归集。把它和前面几篇连起来看，评估是让整个 AI 工程体系从"能跑"走向"可靠"的最后一环。

想深入的话，从这几个地方入手：

- [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [OpenAI Evals](https://github.com/openai/evals)
- [LangSmith Evaluation 文档](https://docs.smith.langchain.com/evaluation)
- 本站的 Harness 工程、Agent Tools 教程——看评估如何嵌进迭代循环

> 最好的起步方式是收集最近 20 次真实对话里"不满意"的案例，写成用例，先只用确定性断言跑一遍。你会立刻发现哪些问题根本不是模型问题，而是上下文或工具描述的问题。
