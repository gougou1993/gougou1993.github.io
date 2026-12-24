---
title: 构建工具：Vite 与打包
date: 2026-12-24 13:04:00 +0800
categories: [技术教程]
tags: [JavaScript, Vite, 构建工具]
---

这是「JavaScript 教程系列」卷四第 2 篇。写现代前端项目时，源码里会有 ESM 模块、TypeScript、CSS、图片、第三方包，浏览器不能直接用。构建工具把这些转换、打包成可部署的静态文件。

Vite 是目前最主流的选择，以启动快著称。

## 为什么需要构建

```text
源码（.ts / .tsx / .css / 图片 / node_modules）
        ↓ 构建
产物（HTML + JS + CSS + 静态资源）
```

构建工具主要做几件事：

- **转译**：TypeScript、JSX、新语法 → 目标浏览器能跑的 JS
- **模块打包**：把众多模块与依赖合并成少量文件，减少 HTTP 请求
- **资源处理**：图片、字体加哈希、压缩、按需内联
- **Tree Shaking**：静态分析后删掉没用到的导出（ESM 的前提，见[模块系统]({{ '/posts/javascript-modules/' | relative_url }})）
- **代码分割**：按路由或动态 `import()` 拆包，首屏只加载必要代码

## Vite 为什么快

传统打包器（Webpack）启动时要把整个应用打包一遍才能开 dev server，项目越大越慢。

Vite 分两套机制：

| 场景 | 做法 |
| --- | --- |
| 开发 | 浏览器原生 ESM，按需请求模块；依赖用 esbuild 预构建 |
| 生产 | Rollup 打包，输出优化后的静态文件 |

开发时改一个文件只重新转换那一个模块，配合 HMR（热模块替换）几乎即时看到变化。

```bash
npm create vite@latest my-app
cd my-app
npm install
npm run dev       # 开发服务器
npm run build     # 生产构建到 dist/
npm run preview   # 本地预览构建产物
```

## 项目结构

```text
my-app/
├── index.html          # 入口 HTML，Vite 的起点
├── vite.config.ts      # 构建配置
├── src/
│   ├── main.ts         # JS 入口
│   ├── style.css
│   └── ...
└── dist/               # 构建输出（部署这个目录）
```

`index.html` 里通过 `<script type="module" src="/src/main.ts"></script>` 引入入口，Vite 从 HTML 出发解析依赖图。

## 常用配置

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  server: {
    port: 3000,
    proxy: {
      '/api': 'http://localhost:8080', // 开发时代理，绕开 CORS
    },
  },
  build: {
    outDir: 'dist',
    sourcemap: true,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
        },
      },
    },
  },
})
```

`server.proxy` 是[ Fetch、CORS 教程]({{ '/posts/javascript-fetch-cors/' | relative_url }})里提到的开发期解法：前端请求同源的 `/api`，Vite 转发给后端，浏览器眼里就不存在跨源。

## 资源与动态导入

```ts
import logo from './logo.svg'
import './style.css'

// 动态导入 → 自动代码分割
const { renderChart } = await import('./chart')
renderChart()
```

Vite 会给静态资源加内容哈希（如 `logo-a1b2c3.svg`），内容变了文件名才变，便于长期缓存。

环境变量用 `VITE_` 前缀暴露给前端：

```bash
# .env
VITE_API_BASE=https://api.example.com
```

```ts
const base = import.meta.env.VITE_API_BASE
```

**不加 `VITE_` 前缀的变量不会暴露到浏览器**，密钥绝不能加这个前缀。

## 部署到 GitHub Pages

`npm run build` 生成 `dist/`，把它推到 Pages 即可。项目仓库部署时 `base` 要设成仓库名，否则资源路径 404：

```ts
export default defineConfig({
  base: '/my-repo/',
})
```

这正是[GitHub Pages 教程]({{ '/posts/github-pages-tutorial/' | relative_url }})里强调的 `baseurl` 问题在前端构建工具里的对应形式。配合 [GitHub Actions]({{ '/posts/github-actions-tutorial/' | relative_url }})，可以 push 后自动 `npm ci && npm run build` 再部署 `dist/`。

## 构建检查

```bash
npm run build
npx vite build --reportCompressedSize
```

关注：

- 产物体积与分包是否过大（单包建议控制在对首屏友好的范围）
- 有没有把不该进前端的包（如服务端密钥、重型库）打进去
- `source map` 生产环境是否按需开启（暴露源码，视项目决定）

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前一篇 | [TypeScript 入门与实战]({{ '/posts/typescript-basics/' | relative_url }}) |
| 卷四 · 本篇 | 构建工具：Vite 与打包 |
| 卷四 · 后续 | JavaScript 测试入门、代码规范与质量工具（待发布） |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**`VITE_` 前缀放密钥**。任何前缀都会把变量打进前端代码，密钥只能留服务端。

**项目页部署忘设 `base`**。静态资源路径全错。

**把 `dist/` 提交进仓库**。构建产物应由 CI 生成并部署，源码仓库忽略它。

**不用 `npm ci` 在 CI 安装**。库教程里的老建议；CI 用 `npm ci` 按 lock 文件精确安装。

**首屏一次性加载全部代码**。用动态 `import()` 与代码分割按需加载。

**混淆 `npm run dev` 与 `npm run build` 的行为**。部分问题只在生产构建出现，上线前务必跑一次 build 并 preview。

## 小结

构建工具把源码变成可部署产物：转译、打包、资源哈希、Tree Shaking、代码分割。

Vite 的特点是开发用浏览器原生 ESM 按需加载（快），生产用 Rollup 打包（稳）。掌握 `vite.config.ts` 的 `server.proxy`、`base`、`build`，加上 `VITE_` 环境变量规则，就能应对大多数前端项目。

下一篇讲测试：怎么给这些代码写上能自动跑的验证。

想深入的话，从这几个地方入手：

- [Vite 官方文档](https://vite.dev/guide/)
- [Rollup 文档](https://rollupjs.org/)——Vite 生产构建底层
- [esbuild](https://esbuild.github.io/)——Vite 依赖预构建用的转译器
