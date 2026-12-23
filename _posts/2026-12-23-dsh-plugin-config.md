---
title: DSH 插件配置与持久化
date: 2026-12-23 19:36:00 +0800
categories: [DSH插件开发]
tags: [DSH, DSH Plugin, Config, Schemastery]
---

前面写的 `greet` 工具把问候语写死成了 `Hello`。真要发布给别人，不同人可能想换成别的问候语、改超时、调最大重试次数——这些都该是**配置**，而不是代码里的常量。

这篇讲 DSH 插件怎么定义 Config、怎么校验、怎么随 profile 持久化，以及为什么"无硬编码可调参数"是 Harness 的约定。基于安装版 `docs/user/develop/basic/config.zh.md`，具体 API 以你本机版本为准。

## 定义 Config 类型与 schema

在插件里同时导出 `Config` 类型和**同名的 Schemastery schema**，默认值直接写在 schema 里：

```ts
import type { Context } from '@deepseek-ai/cordis'
import Schema from '@deepseek-ai/schemastery'

export const name = 'my-plugin'

export interface Config {
  greeting: string
  maxRetries: number
  verbose?: boolean
}

export const Config: Schema<Config> = Schema.object({
  greeting: Schema.string().default('Hello'),
  maxRetries: Schema.number().default(3),
  verbose: Schema.boolean().default(false),
})

export function apply(ctx: Context, config: Config) {
  console.log(config.greeting) // 用户值或 schema 默认值
}
```

`apply` 的第二个参数就是校验并填好默认值后的配置对象。

> 必须导出符合 Standard Schema 接口的 schema（这里是 Schemastery），**不要导出普通对象作为 `Config`**，否则 Cordis 不接受。

## 在 cordis.yml 里传配置

给本地插件行加 `config`：

```yaml
- insert:
    - id: hello
      name: './src/my-plugin.ts'
      config:
        greeting: 'Hi there'
        maxRetries: 5
```

插件加载时，Cordis 按导出的 schema 校验配置，并给未提供的字段填默认值。所以上面只写两个字段，`verbose` 自动是 `false`。

打包成 bundle 后同理，写在 `cordis.patch.yml` 的对应行里：

```yaml
- insert:
    - id: hello
      name: dsh-hello-plugin
      config:
        greeting: 'Hi there'
```

## 严格校验

对于需要强约束的场景，用 Schemastery 表达完整规则：

```ts
export const Config = Schema.object({
  apiKey: Schema.string().required(),
  timeout: Schema.number().default(30000),
  mode: Schema.union(['fast', 'accurate']).default('fast'),
})
```

- `required()`：必填，缺了就加载失败
- `union([...])`：限定枚举值
- `default(...)`：缺失时的默认值

Schema 在插件加载时执行校验。配置不合法，插件会加载失败并给出明确错误信息，而不是带着错误配置跑起来再出诡异问题。

## 设计原则

### 无硬编码可调参数

Harness 的约定：**凡是不同部署可能需要不同值的参数，都必须定义为配置字段**。

```ts
// ❌ 写死超时
const TIMEOUT = 30000

// ✅ 可配置
export interface Config {
  timeoutMs: number // 默认 30000
}
```

检验标准很简单：**能否在 `cordis.yml` 里改这个值，而不用改代码？** 能，就对了。

这条原则也解释了本站那批插件的做法：连接名、模式、颜色、显示隐藏文件等，都做成用户可调项，而不是塞死在代码里。

### 配置错误要响亮

在 schema 里把约束表达完整，让无效配置在加载时就失败。对服务或已注册资源的引用，则靠依赖注入解决（见卷三的服务与依赖篇），别用字符串名硬凑。

## 配置与持久化

插件配置**属于当前 profile**，影响该 profile 的会话，并在进程重启后保留。也就是说，用户在设置里改了一次，下次打开 DSH 依然生效，不需要每次重新配。

这和卷二第 4 篇的层顺序连在一起：用户自己的 `cordis.patch.yml` 在所有 bundle 层之后应用，所以用户改配置永远能覆盖 bundle 给的默认值，不需要改插件包。

### 配合 HMR

修改 `cordis.yml` 里某个插件的 `config` 会触发插件热替换：框架卸载旧实例、加载新实例、执行新的 `apply`。

因为所有注册都是 effect 并会自动清理，替换后不会残留旧实例的注册——这正是第一篇讲"注册即副作用"的回报。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 | [DSH 插件生态总览]({{ '/posts/dsh-plugin-overview/' | relative_url }}) |
| 卷二 · 前一篇 | [插件工具开发]({{ '/posts/dsh-plugin-tool/' | relative_url }}) |
| 卷二 · 本篇 | 插件配置与持久化 |
| 卷二 · 后续 | [打包与安装]({{ '/posts/dsh-bundle-package/' | relative_url }}) · [发布插件与插件索引]({{ '/posts/publish-dsh-plugin-index/' | relative_url }}) |
| 卷三 · 下一篇 | Cordis 框架入门：服务与事件 |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**导出普通对象当 Config**。必须用 Schemastery 等符合 Standard Schema 的 schema，否则 Cordis 无法校验。

**把可调参数写死成常量**。用"能不能在 `cordis.yml` 里改"自检。

**默认值散落在代码里**。统一写进 schema，加载时自动填充，逻辑更干净。

**静默吞掉非法配置**。让 schema 在加载时响亮失败，比运行期出怪问题好排查。

**配置里放密钥明文**。敏感凭据应交给 DSH 的凭证机制或环境变量，别写进随 profile 保存的 patch。

**改配置后以为要重启**。启用 HMR 时配置变更会自动热替换；没生效先用 `--dump-config` 看合成结果。

## 小结

DSH 插件的配置机制很直接：导出 `Config` 类型 + 同名 Schemastery schema，在 `apply(ctx, config)` 里接收校验后的值；`cordis.yml` 传用户值，schema 提供默认值与约束。

两条核心约定值得记住：**无硬编码可调参数**、**配置错误要响亮**。配置属于 profile 并重启保留，改动触发 HMR 热替换，用户的 patch 层始终能覆盖 bundle 的默认值。

至此卷二五篇齐了：最小插件 → 工具 → 配置 → 打包安装 → 发布索引。卷三开始深入 Cordis 框架本身。

想深入的话，从这几个地方入手：

- 安装版 `docs/user/develop/basic/config.zh.md`——本篇对应的官方原文
- 安装版 `docs/user/develop/framework/service.zh.md`——对服务或资源的引用该怎么声明
- 安装版 `docs/config-catalog.zh.md`——已生成的内置插件配置目录
