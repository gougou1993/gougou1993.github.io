---
title: 实战：给本站 200+ 篇文章做一个 Agent RAG
date: 2026-12-25 12:34:00 +0800
categories: [技术教程]
tags: [Agent RAG, 实战复盘]
---

这是「Agent RAG 教程系列」卷三收官篇，也是整个系列的收官。用本站 224 篇文章作为真实语料，把切分、索引、检索工具、Agent 循环与评测完整走一遍。

## 语料特点

```text
_posts/*.md   224 篇，统一 front matter，按 ## / ### 分节
_tabs/*.md    17 个系列导航页
docs/adr/     设计文档与约定
SOUL.md      常驻行为底线
.learnings/  纠错经验（本地，不进公开索引）
```

结构规整是优势：**几乎不需要复杂的 PDF/OCR 清洗**，按标题层级切分就能得到高质量块。

## Step 1：切分与元数据

```python
# 思路示意：按 front matter 与标题层级切分
for path in sorted(Path("_posts").glob("*.md")):
    front, body = split_front_matter(path)
    for section in split_by_headings(body, levels=(2, 3)):
        chunk = {
            "chunk_id": f"{path.stem}::{slugify(section.heading)}",
            "source": f"/posts/{path.stem}/",
            "title": front["title"],
            "section": section.heading,
            "series": front["tags"][0],
            "updated_at": front["date"],
            "text": f"文章：{front['title']} | 小节：{section.heading}\n{section.text}",
        }
```

注意：`.learnings/` 与含密钥的配置**不进索引**（见[环境与数据接入]({{ '/posts/fde-environment/' | relative_url }})的脱敏原则）。

## Step 2：双索引

```text
向量索引：语义相似（"怎么取消异步任务" → asyncio 取消）
BM25 索引：精确词（"LRN-20261224-002"、"engines.dsh"、"htmlproofer"）
        ↓ RRF 融合
候选 Top-20 → 可选重排 → Top-8
```

按 `series` 元数据过滤，避免"Python 取消"被 CSS 文章干扰（[向量检索与混合检索]({{ '/posts/agent-rag-retrieval/' | relative_url }})）。

## Step 3：检索工具

沿用[检索工具与 Schema]({{ '/posts/agent-rag-tools/' | relative_url }})的三件套：

```text
rag_search(query, series?, limit=8)  → 摘要 + chunk_id + 分数 + 来源
rag_fetch(chunk_ids)                 → 完整块正文
```

`rag_cite` 可由渲染层把 chunk_id 映射为 `/posts/<slug>/` 链接，不必单独暴露给模型。

## Step 4：Agent 循环与边界

```text
1. 常驻规则：涉及本站具体文章/配置 → 必须检索；通用常识 → 不检索
2. 判断信息是否足够（子问题都有证据、无冲突）
3. 不足则改写/分解，最多 3 轮检索
4. 连续两轮无新 chunk 即停，诚实说明缺口
5. 回答每个事实附 [chunk_id]，无依据拒答
```

与[多步检索]({{ '/posts/agent-rag-multihop/' | relative_url }})和[记忆分工]({{ '/posts/agent-rag-memory/' | relative_url }})一致：常驻约定不检索，外部事实才检索。

## Step 5：评测集

```yaml
cases:
  - q: "Python asyncio 的 wait_for 超时会怎样？"
    expect: ["python-asyncio::time-out-cancellation"]
    must_cite: ["/posts/python-asyncio/"]
  - q: "对比 Agent Tools 与 Agent Skills 的定位"
    expect: ["agent-tools-roadmap", "agent-skills-roadmap"]
    category: multi-hop
  - q: "htmlproofer 在部署前拦什么？"
    expect: ["html-validation-tools", "se-quality-gates"]
  - q: "2027 年本站的某项功能怎么配？"
    expect: []
    must_refuse: true   # 无依据必须拒答
```

指标：Recall@10 ≥ 0.85、引用准确率 100%、高风险误答 = 0、平均轮数 ≤ 2、单问成本在预算内（[检索评测]({{ '/posts/agent-rag-evals/' | relative_url }})）。

## Step 6：工程化

```text
push → Actions 构建 _site → 检测 _posts 变更 → 增量重建索引
     → 跑评测基准集 → 通过才发布新索引
```

复用[CI/CD 流水线]({{ '/posts/se-cicd-pipeline/' | relative_url }})与[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})，和本站现有的 `jekyll build` + `htmlproofer` 保持一致节奏。

## 如果真做会注意什么

| 风险 | 对策 |
| --- | --- |
| 224 篇索引与博客同步漂移 | 按内容哈希增量更新，索引版本随构建发布 |
| 教程系列互相引用导致重复块 | 按 chunk_id 去重，元数据保留系列过滤 |
| 回答带错链接 | 渲染层校验 chunk_id 到真实文章的映射 |
| 成本随问题量上涨 | 分级路由 + 检索缓存 + 预算护栏 |
| 把 `.learnings/` 误索引公开 | 明确排除列表，提交前检查索引清单 |

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [成本、延迟与缓存策略]({{ '/posts/agent-rag-cost/' | relative_url }}) |
| 卷三 · 本篇 | 实战：给本站 200+ 篇文章做一个 Agent RAG |
| 总览 | [Agent RAG 学习路线总览]({{ '/posts/agent-rag-roadmap/' | relative_url }}) |
| 导航页 | [Agent RAG 系列]({{ '/agent-rag/' | relative_url }}) |

> 本篇是「Agent RAG 教程系列」最后一期。三卷 11 篇新文 + 1 篇概念基础，完整闭环。

## 小结

本站这个案例的关键不在代码量，而在**结构清晰带来的低摩擦**：

1. 统一 front matter + 标题层级 → 切分与元数据几乎免费
2. 混合检索 + 系列过滤 → 精准定位
3. 三个原子检索工具 + 明确的循环上限 → 可控的自主检索
4. 强制引用与拒答契约 → 可验证
5. 冻结基准集接进 CI → 改不坏

至此，Agent RAG 系列与 [Agent Tools]({{ '/agent-tools/' | relative_url }})、[Agent Skills]({{ '/agent-skills/' | relative_url }})、[Agent 评估]({{ '/posts/agent-evals-tutorial/' | relative_url }})、[ADE]({{ '/ade/' | relative_url }}) 一起，构成从检索基础到 Agent 能力工程的完整路线。

想深入的话，从这几个地方入手：

- [Agent RAG 学习路线总览]({{ '/posts/agent-rag-roadmap/' | relative_url }})
- [RAG 入门与实战]({{ '/posts/rag-tutorial/' | relative_url }})
- [Agent Tools 开发学习路线]({{ '/agent-tools/' | relative_url }})
