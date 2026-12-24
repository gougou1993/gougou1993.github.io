---
title: 组织 Skill 资源
date: 2026-12-24 15:44:00 +0800
categories: [技术教程]
tags: [Agent Skills, 资源]
---

这是「Agent Skill 开发教程系列」卷二第 1 篇。Skill 正文该薄，详细资料放哪、怎么被按需加载，就是这篇的主题。

## 目录包结构

```text
blog-post-style/
├── SKILL.md                 # 核心规则与路由（必填）
├── references/
│   ├── frontmatter.md       # 字段参考
│   ├── series-nav.md        # 系列导航模板
│   └── examples/            # 正面样例
├── scripts/
│   └── new_post.py          # 生成文章骨架
└── assets/
    └── template.md          # 空模板文件
```

[Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})提过：目录包内 `SKILL.md` 是入口，相对资源通过 `resourceBase` 解析，**仅在正文显式引用时才解析**，不会预先枚举整个目录。

## 三类资源怎么分

| 目录 | 放什么 | 怎么被用 |
| --- | --- | --- |
| `references/` | 文档、规范、示例、检查清单 | 需要细节时读取 |
| `scripts/` | 可执行脚本（生成、校验、转换） | 执行而非阅读 |
| `assets/` | 模板、图片、图标、数据文件 | 复制到目标或作为输入 |

判断标准：

- **需要读才能做对** → `references/`
- **需要跑才能做对** → `scripts/`
- **需要作为素材使用** → `assets/`

## 正文怎么写引用

```markdown
## 参考
- front matter 字段与日期约束见 `references/frontmatter.md`
- 需要新建文章骨架时执行 `python scripts/new_post.py <slug>`
- 系列导航格式见 `assets/nav-template.md`
```

要点：

- **写相对路径，写清怎么用**
- **别把引用文件的内容抄进正文**，否则渐进式披露就没意义
- 引用路径保持简短，别塞绝对路径或本机特定目录

## 什么时候该外置

| 信号 | 处理 |
| --- | --- |
| 正文超过几百行 | 细节移 `references/` |
| 只有少数场景才需要某个样例 | 放 `references/examples/` |
| 重复的手工操作能用脚本做 | 写进 `scripts/` |
| 多个 Skill 共用同一份规范 | 抽到共享位置或各自按相对路径引用 |

反面：别为了"结构好看"把三条规则拆成五个文件——每次都要读五个文件反而更慢。

## 脚本资源的设计

```python
#!/usr/bin/env python3
"""生成文章骨架：python scripts/new_post.py <title> <category>"""
import sys
from datetime import datetime, timezone, timedelta

title, category = sys.argv[1], sys.argv[2]
now = datetime.now(timezone(timedelta(hours=8)))
slug = title.lower().replace(" ", "-")
print(f"""---
title: {title}
date: {now:%Y-%m-%d %H:%M:%S} +0800
categories: [{category}]
tags: []
---

## 引言

## 核心概念

## 小结
""")
```

脚本应：

- 用标准库、无隐藏副作用（默认输出，不擅自覆写文件）
- 参数与用法写在 docstring 与 Skill 正文
- 可单独运行测试，便于验证（卷二第 5 篇）

## 资源安全

随 Skill 分发的资源会进入项目仓库与 Agent 上下文：

- **不放密钥、token、凭据**
- **不引用本机绝对路径**（用相对路径）
- 脚本不执行未审查的外部下载或任意命令
- 大文件不进 `assets/`，避免仓库与分发体积膨胀

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [SKILL.md 结构详解]({{ '/posts/skill-structure/' | relative_url }}) |
| 卷二 · 本篇 | 组织 Skill 资源 |
| 卷二 · 下一篇 | [触发与路由设计]({{ '/posts/skill-triggering/' | relative_url }}) |
| 总览 | [Agent Skill 开发学习路线总览]({{ '/posts/agent-skills-roadmap/' | relative_url }}) |
| 导航页 | [Agent Skill 系列]({{ '/agent-skills/' | relative_url }}) |

## 踩坑与最佳实践

**把所有细节塞进 SKILL.md**。命中一次就占大量上下文，按需资源失去意义。

**正文里写引用却不说明用途**。写清"什么时候读/跑这个文件"。

**资源用本机绝对路径**。换机器或换成员就失效。

**脚本悄悄写文件**。默认只输出，让调用方决定落盘。

**为三条规则拆一堆文件**。外置的收益要大于多次读取的成本。

## 小结

- 目录包用 `references/`（读）、`scripts/`（跑）、`assets/`（用）分三类资源
- 正文保持精简，只写相对路径与触发条件，按需解析
- 外置的时机是"正文过长或只有少数场景需要"，别过度拆分
- 脚本保持标准库、无隐藏副作用、可单独测试
- 不放密钥、不放本机路径、不塞大文件

下一篇讲最影响成败的一环：怎么让 Skill 被准确触发。

想深入的话，从这几个地方入手：

- [Agent Skills 入门与实战]({{ '/posts/agent-skills-tutorial/' | relative_url }})
- [SKILL.md 结构详解]({{ '/posts/skill-structure/' | relative_url }})
