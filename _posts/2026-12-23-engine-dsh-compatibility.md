---
title: 版本兼容与 engines.dsh
date: 2026-12-23 19:47:00 +0800
categories: [DSH插件开发]
tags: [DSH, Engines, SemVer, 版本兼容]
---

卷四进入工程实践。第一个绕不开的问题是：**插件装不上，提示版本不兼容**。DSH 按运行中的精确版本做兼容性检查，而预发布版本参与 SemVer 匹配，很容易写错范围。

这篇基于安装版 `dsh-doc` 技能的 `references/dsh-version.md` 与 `docs/user/develop/basic/publish.zh.md`，讲清怎么声明、怎么查、怎么排错。

## 权威版本从哪里来

不要从 profile 的 `node_modules`、lockfile 或无关 checkout 里猜版本号——那些可能是旧副本。

运行中的精确版本通过 `cordis_inspect` 查询：

```json
{ "platform": "host", "provider": "Runtime", "method": "getVersion" }
```

返回值就是安装与激活检查所依据的版本。例如本文写作时为 `0.3.0-rc.2`，具体以你本机为准。

另外，`DSH_INSTALL_DIR/package.json` 中的 `version` 标识当前运行的 CLI 包；Desktop 和 npm CLI 共享产品数据，但包、启用选择与锁文件保持独立。

## engines.dsh 怎么写

在 bundle 的 `package.json` 里声明 SemVer 范围：

```json
{
  "engines": {
    "dsh": "^0.2.2-alpha.2"
  }
}
```

规则：

- **以运行版本为下界，原样复制预发布后缀**。`^0.2.2` 会拒绝 `0.2.2-alpha.2`，而 `^0.2.2-alpha.2` 接受它
- 预发布参与匹配：`^0.2.2-alpha.2` 接受 `0.2.2-rc.1`、`0.2.2`、`0.2.9`，但拒绝 `0.3.0`
- 声明了 `engines.dsh` 后，**它单独决定兼容性**，`peerDependencies` 里的 `@deepseek-ai/dsh*` 范围被忽略
- 没有 `engines.dsh` 时，所有 `@deepseek-ai/dsh` 或 `@deepseek-ai/dsh-*` 的 peer 依赖范围都必须匹配
- 空字符串、非法范围或 `workspace:` 会拒绝所有版本；非字符串值会让 manifest 格式错误
- 完全不声明两者，则任何版本都能加载

> 索引里的 `versions[].engines.dsh` 应与包自身一致，DSH 安装时会再次检查（见[发布插件与插件索引]({{ '/posts/publish-dsh-plugin-index/' | relative_url }})）。

## 升级 DSH 后的排查

版本不匹配时，拒绝会返回 `incompatible-version` 错误码，附带 `runtimeVersion` 与未满足的 `requirements`。正确做法是**修正插件的范围**，而不是申请版本豁免——豁免只适用于官方随附插件，且需要明确警告与用户授权。

排查顺序：

1. 用 `cordis_inspect` 查当前运行的精确版本
2. 看插件 `package.json` 的 `engines.dsh`（或 peerDependencies）
3. 用 SemVer 规则核对范围是否覆盖该版本，尤其注意预发布后缀
4. 修正范围、重新发版或更新索引

## 插件索引里的兼容性卡片

在 dsh-market 里，每张卡片显示**与当前运行 DSH 兼容**的推荐版本：优先最高非预发布版；没有非预发布版时取最高兼容预发布版。

插件详情页的**版本**列表会逐条标出兼容性，对 DSH 接受的版本提供安装（包括旧版和预发布版）。所以即使最新版要求更高的 DSH，用户仍可能装上一个兼容的旧版本。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 | [打包与安装]({{ '/posts/dsh-bundle-package/' | relative_url }}) · [发布插件与插件索引]({{ '/posts/publish-dsh-plugin-index/' | relative_url }}) |
| 卷四 · 本篇 | 版本兼容与 `engines.dsh` |
| 卷四 · 下一篇 | 调试与可观测性（待发布） |
| 导航页 | [DeepSeek Harness 插件系列]({{ '/plugins/' | relative_url }}) |

## 踩坑与最佳实践

**`^0.2.2` 却运行在 `0.2.2-alpha.2`**。预发布不匹配，把下界写成 `^0.2.2-alpha.2`。

**以为 `engines.dsh` 和 peerDependencies 会合并检查**。声明了 `engines.dsh` 后它单独决定，别两边写矛盾范围。

**从 profile 的 node_modules 读版本**。那是可能过期的副本，用 `cordis_inspect` 查运行版本。

**索引与包内 `engines.dsh` 不一致**。安装时会被再次检查而失败，发布流程里同步两者。

**随意申请版本豁免**。先修范围；豁免有崩溃和数据丢失风险。

## 小结

版本兼容的一条铁律：**以运行中的精确版本为准，用 `engines.dsh` 显式声明支持的 SemVer 范围，预发布后缀要原样带上**。

理解了这条，再遇到 `incompatible-version`，就不必猜是 npm 缓存还是 pnpm 的问题——先看 `Runtime.getVersion`，再核对范围，通常一眼就能定位。

想深入的话，从这几个地方入手：

- 安装版 `dsh-doc` 技能的 `references/dsh-version.md`——本篇对应的权威规则
- 安装版 `docs/user/develop/basic/publish.zh.md`——`engines.dsh` 在打包中的作用
- 安装版 `docs/user/guide/plugin-market.zh.md`——索引中的兼容性展示
