---
title: 代码规范与质量工具
date: 2026-12-24 13:04:00 +0800
categories: [技术教程]
tags: [JavaScript, ESLint, CI]
---

这是「JavaScript 教程系列」卷四收官篇，也是整个系列最后一篇。把前面写的 TypeScript、构建、测试，加上格式化与 lint，一起接进 GitHub Actions，形成"提交即检查"的流水线。

## 三类工具各管什么

| 工具 | 管什么 | 典型 |
| --- | --- | --- |
| 格式化（Formatter） | 空格、引号、换行等风格 | Prettier |
| Lint（静态检查） | 潜在 bug、代码质量、最佳实践 | ESLint |
| 类型检查 | 类型错误 | `tsc --noEmit` |

它们职责不同：Prettier 不管逻辑对错，ESLint 不负责统一缩进，TypeScript 不检查代码风格。**三者互补，别指望一个工具全包**。

## Prettier

```bash
npm install -D prettier
npx prettier --write "src/**/*.{js,ts,css,json}"
```

配置文件 `.prettierrc`：

```json
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100
}
```

团队统一配置后，风格争议交给工具，Code Review 专注逻辑。

## ESLint

```bash
npm install -D eslint @eslint/js typescript-eslint
```

`eslint.config.js`（ESLint 9 的扁平配置）：

```js
import js from '@eslint/js'
import tseslint from 'typescript-eslint'

export default tseslint.config(
  js.configs.recommended,
  ...tseslint.configs.recommended,
  {
    rules: {
      'no-unused-vars': 'warn',
      'no-console': 'off',
    },
  },
)
```

运行：

```bash
npx eslint src
npx eslint src --fix   # 自动修复可修的问题
```

### ESLint 与 Prettier 配合

不要让两个工具抢同一件事。用 `eslint-config-prettier` 关掉 ESLint 里与格式化冲突的规则：

```bash
npm install -D eslint-config-prettier
```

配置里把它放最后：

```js
export default tseslint.config(
  js.configs.recommended,
  ...tseslint.configs.recommended,
  prettier, // 放到最后，关闭冲突规则
)
```

顺序很重要，后配置的规则覆盖前面的。

## package.json 里收口脚本

把检查命令集中成几个 scripts，本地和 CI 用同一套：

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc --noEmit && vite build",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "lint": "eslint src",
    "test": "vitest run",
    "check": "npm run format:check && npm run lint && npm run test && npm run build"
  }
}
```

`npm run check` 一条命令跑完所有检查，提交前本地跑一遍，CI 也跑它。

> `build` 里加 `tsc --noEmit` 很关键：Vite 只做转译不做类型检查，不显式跑 `tsc` 的话类型错误会被放过。

## Git Hook：提交前拦住

用 `lint-staged` + `husky` 在 commit 前只检查改动的文件，速度快：

```bash
npm install -D husky lint-staged
npx husky init
```

`package.json`：

```json
{
  "lint-staged": {
    "*.{js,ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,css,md}": ["prettier --write"]
  }
}
```

`.husky/pre-commit`：

```sh
npx lint-staged
```

这样不会每次提交都全量扫描整个项目。

## 接进 GitHub Actions

`.github/workflows/ci.yml`：

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run check
```

几个要点：

- `npm ci` 按 `package-lock.json` 精确安装，比 `npm install` 更适合 CI（见[npm 教程]({{ '/posts/npm-tutorial/' | relative_url }})）
- `cache: npm` 缓存依赖，加快构建
- `pull_request` 触发意味着 PR 合并前就能拦住坏代码
- 构建产物 `dist/` 可在另一个 job 里上传到 Pages，参考[GitHub Pages 教程]({{ '/posts/github-pages-tutorial/' | relative_url }})和[GitHub Actions 教程]({{ '/posts/github-actions-tutorial/' | relative_url }})

如果检查失败，Actions 页面会标红具体步骤，点进去看日志即可。

## 检查清单

一个现代 JS 项目质量基线：

- [ ] `strict: true` 的 TypeScript 配置
- [ ] Prettier 统一格式，提交前自动跑
- [ ] ESLint 覆盖 `src/`，规则随项目演进
- [ ] `build` 包含类型检查
- [ ] 关键逻辑有单元测试，`npm test` 可跑
- [ ] `npm run check` 收口所有检查
- [ ] CI 在 push 与 PR 上自动跑 `check`
- [ ] `.gitignore` 忽略 `node_modules/` 和 `dist/`，提交 lock 文件

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [JavaScript 测试入门]({{ '/posts/javascript-testing/' | relative_url }}) |
| 卷四 · 本篇 | 代码规范与质量工具 |
| 已有工具链 | [nvm]({{ '/posts/nvm-tutorial/' | relative_url }}) · [npm]({{ '/posts/npm-tutorial/' | relative_url }}) · [pnpm]({{ '/posts/pnpm-tutorial/' | relative_url }}) |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

> 本篇是系列最后一期。四卷 17 篇从环境、语言核心、异步、浏览器到工程化完整闭环。

## 踩坑与最佳实践

**ESLint 与 Prettier 规则打架**。用 `eslint-config-prettier` 并放配置末尾。

**CI 用 `npm install` 不用 `npm ci`**。前者可能改 lock 文件，破坏可复现性。

**Vite 构建不跑类型检查**。在 build 脚本里显式加 `tsc --noEmit`。

**Hook 里跑全量检查**。用 `lint-staged` 只查改动文件，否则提交很慢。

**提交 `node_modules` 或 `dist/`**。都加进 `.gitignore`。

**只本地跑检查不接 CI**。迟早有人绕过本地检查推送坏代码。

## 小结

质量工具链的分工与闭环：

- **Prettier** 统一风格，**ESLint** 查潜在问题，**tsc** 查类型
- 用 `npm run check` 收口所有检查，本地与 CI 共用
- `lint-staged` + Husky 在提交前只查改动文件
- GitHub Actions 在 push 与 PR 上自动跑 `npm ci && npm run check`

至此「JavaScript 教程系列」四卷 17 篇全部完成：工具链 → 语言核心 → 异步 → 浏览器 → 工程化。配合本站的 Git、Linux、GitHub Pages、Actions 与 AI 工程教程，构成了一条从命令行到现代前端与自动化部署的完整路径。

想深入的话，从这几个地方入手：

- [ESLint 文档](https://eslint.org/docs/latest/)
- [Prettier 文档](https://prettier.io/docs/)
- [GitHub Actions 教程]({{ '/posts/github-actions-tutorial/' | relative_url }})——本篇 CI 配置的背景
