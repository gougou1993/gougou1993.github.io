---
title: TypeScript 入门与实战
date: 2026-12-24 13:04:00 +0800
categories: [技术教程]
tags: [JavaScript, TypeScript, 类型系统]
---

这是「JavaScript 教程系列」卷四第 1 篇。JavaScript 动态类型灵活，但大型项目里容易出现"拼错字段名""参数传错类型"这类只有运行时才暴露的问题。TypeScript 给 JS 加上静态类型，在写代码时就能拦住这些错误。

## TypeScript 是什么

TypeScript 是 JavaScript 的超集：合法 JS 基本都是合法 TS，额外增加类型标注、接口、泛型等语法。它**编译成 JavaScript** 运行，不直接被浏览器或 Node 执行。

```bash
npm install -D typescript
npx tsc --init
npx tsc            # 编译 .ts → .js
npx tsc --noEmit   # 只做类型检查，不输出文件
```

对应关系：

| JavaScript | TypeScript |
| --- | --- |
| `.js` | `.ts`（Node 常用 `.mts` / `.cts` 区分模块格式） |
| 运行时报错 | 编译期类型检查 |
| 无类型信息 | 类型可推导、可标注 |

## 基础类型

```ts
let name: string = 'Ada'
let age: number = 36
let active: boolean = true
let tags: string[] = ['js', 'ts']
let pair: [string, number] = ['a', 1]
let nothing: null = null
let undef: undefined = undefined
```

多数时候**不需要显式标注**——TS 会从初始值推导：

```ts
const name = 'Ada'      // 推导为 string（const 推导为字面量 'Ada'）
const nums = [1, 2, 3]  // number[]
```

显式标注主要用于函数参数、返回值、对象结构，以及初始值为 `null` 的情况。

### 联合类型与字面量类型

```ts
type Status = 'pending' | 'active' | 'done'
let status: Status = 'active'
// status = 'unknown'  // ❌ 编译报错

function printId(id: string | number) {
  console.log(id)
}
```

字面量联合能精确约束取值，比 `string` 安全得多。

## 接口与类型别名

```ts
interface User {
  id: number
  name: string
  email?: string       // 可选属性
  readonly createdAt: Date  // 只读
}

type UserId = number | string
type Handler = (user: User) => void
```

`interface` 与 `type` 大部分场景可互换：

| | `interface` | `type` |
| --- | --- | --- |
| 描述对象结构 | 推荐 | 可以 |
| 联合 / 交叉 / 映射类型 | 不支持 | 推荐 |
| 声明合并 | 支持 | 不支持 |

经验：对象形状用 `interface`，组合变换用 `type`。

### 索引签名与 Record

```ts
const scores: Record<string, number> = { alice: 90, bob: 85 }
```

`Record<K, V>` 是定义字典的标准写法，比 `any` 对象安全。

## 函数类型

```ts
function add(a: number, b: number): number {
  return a + b
}

const multiply = (a: number, b: number): number => a * b

function greet(user: User, prefix = 'Hi'): string {
  return `${prefix}, ${user.name}`
}

// 可选参数与剩余参数
function log(tag: string, ...args: unknown[]): void {
  console.log(tag, ...args)
}
```

`void` 表示没有有意义返回值。`unknown` 是安全的顶层类型：使用前必须收窄，不能直接操作。

> 少用 `any`。`any` 等于关掉类型检查，会传染整个调用链；不确定类型时用 `unknown` 再收窄。

## 类型收窄

```ts
function describe(value: string | number): string {
  if (typeof value === 'string') {
    return value.toUpperCase()   // 此处 TS 知道是 string
  }
  return value.toFixed(2)        // 此处是 number
}
```

常见收窄方式：

- `typeof` / `instanceof` / `in`
- 判别联合（discriminated union）

```ts
type Result =
  | { ok: true; data: string }
  | { ok: false; error: Error }

function handle(r: Result) {
  if (r.ok) console.log(r.data)
  else console.error(r.error.message)
}
```

判别联合是 TS 里表达"要么成功要么失败"最地道的写法，比可选字段更严谨（不会出现 `data` 和 `error` 同时存在或都不存在）。

## 泛型

泛型让类型成为参数，复用逻辑而不丢类型信息：

```ts
function identity<T>(value: T): T {
  return value
}

const n = identity(42)        // number
const s = identity('hi')      // string

interface ApiResponse<T> {
  code: number
  data: T
}

type UserResponse = ApiResponse<User>
```

常见约束：

```ts
function getFirst<T extends { length: number }>(arr: T): number {
  return arr.length
}
```

`extends` 限定泛型必须满足的结构。

## 与 JavaScript 互操作

- 现有 `.js` 项目可以渐进迁移：开 `allowJs`，先给关键模块加 `.d.ts` 声明
- `tsconfig.json` 里 `strict: true` 开启全部严格检查，新项目建议直接开
- 第三方库缺类型时安装 `@types/包名`（如 `@types/node`）

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "strict": true,
    "noEmit": true
  }
}
```

`strict` 包含 `strictNullChecks`、`noImplicitAny` 等一整套检查，是 TS 价值的核心。

## 类型不是运行时校验

TypeScript 编译后类型信息会被擦除：

```ts
const res = await fetch('/api/user')
const user = (await res.json()) as User   // 只是"告诉 TS 它是 User"，不会校验
```

`as` 是类型断言，**不做任何运行时检查**。来自网络、文件、用户输入的数据，仍需运行时校验（如 Zod、Valibot 或手写断言函数）。这是 TS 最常见的误解之一。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 前篇 | [浏览器存储与本地状态]({{ '/posts/javascript-storage/' | relative_url }}) |
| 卷四 · 本篇 | TypeScript 入门与实战 |
| 卷四 · 后续 | Vite 与打包、JavaScript 测试、规范与质量工具（待发布） |
| 已有工具链 | [nvm]({{ '/posts/nvm-tutorial/' | relative_url }}) · [npm]({{ '/posts/npm-tutorial/' | relative_url }}) · [pnpm]({{ '/posts/pnpm-tutorial/' | relative_url }}) |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**用 `any` 逃避报错**。用 `unknown` + 收窄，或补正确类型。

**把 `as` 当运行时校验**。外部数据必须用校验库或手写检查。

**不开 `strict`**。不开严格模式的 TS 收益大打折扣。

**过度设计类型体操**。类型服务于可读性，复杂到看不懂就该简化。

**混淆 `interface` 与 `type` 的适用场景**。对象形状优先 `interface`，联合变换用 `type`。

## 小结

TypeScript 给 JS 加的是**编译期的结构约束**：

- 基础类型与推导；联合 / 字面量类型精确约束取值
- `interface` 描述对象，`type` 做组合与别名
- 类型收窄（`typeof` / 判别联合）替代类型断言
- 泛型复用逻辑而不丢类型
- `strict: true` 是核心配置；`as` 不是运行时校验

下一篇转向构建工具，看 TS/JS 代码怎么被打包成浏览器可运行的产物。

想深入的话，从这几个地方入手：

- [TypeScript 官方手册](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TypeScript 中文文档](https://www.tslang.cn/docs/home.html)
- [Zod](https://zod.dev/)——运行时 schema 校验
