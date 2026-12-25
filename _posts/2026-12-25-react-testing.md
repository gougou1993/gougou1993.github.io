---
title: TypeScript、测试与工程化
date: 2026-12-25 20:04:00 +0800
categories: [技术教程]
tags: [React, TypeScript, 测试]
---

这是「React 教程系列」卷三第 3 篇。把类型、组件测试与质量门禁接进 CI，React 项目才算可长期维护。TS 与 Vitest 基础见[ TypeScript 入门]({{ '/posts/typescript-basics/' | relative_url }})与[ JavaScript 测试入门]({{ '/posts/javascript-testing/' | relative_url }})。

## 类型化 props 与 Hooks

```tsx
type UserCardProps = {
  name: string
  age?: number
  onSelect: (id: string) => void
}

export function UserCard({ name, age, onSelect }: UserCardProps) {
  return <button onClick={() => onSelect(name)}>{name}{age ?? ''}</button>
}
```

```tsx
function useToggle(initial = false) {
  const [on, setOn] = useState(initial)
  return { on, toggle: () => setOn(v => !v) }
}
```

| 场景 | 做法 |
| --- | --- |
| props | `type` / `interface` 显式声明 |
| 事件参数 | `React.ChangeEvent<HTMLInputElement>` 等 |
| children | `React.ReactNode` |
| 泛型 hook | `useFetch<T>()` 让调用方拿到具体返回类型 |

[TypeScript 与 Vue]({{ '/posts/vue-typescript/' | relative_url }})里"类型是静态约束，不替代运行时校验"同样成立：API 响应仍需验证（见[工具 Schema]({{ '/posts/agent-rag-tools/' | relative_url }})里的同类边界）。

## 组件测试：Testing Library

```bash
npm install -D @testing-library/react @testing-library/user-event jsdom
```

```jsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import { UserCard } from './UserCard'

describe('UserCard', () => {
  it('点击触发 onSelect', async () => {
    const onSelect = vi.fn()
    render(<UserCard name="Ada" onSelect={onSelect} />)
    await userEvent.click(screen.getByRole('button', { name: /Ada/ }))
    expect(onSelect).toHaveBeenCalledWith('Ada')
  })
})
```

原则（与[测试策略]({{ '/posts/se-testing-strategy/' | relative_url }})一致）：

| 原则 | 说明 |
| --- | --- |
| 按用户视角查询 | `getByRole` / `getByLabelText`，不依赖 DOM 结构或 class |
| 测行为不测实现 | 断言可见输出与回调，不碰内部 state |
| 隔离外部依赖 | mock fetch、路由与 Store |

和[ Vue 组件测试]({{ '/posts/vue-testing/' | relative_url }})对照，理念相同、工具不同。

## 质量门禁

```json
// package.json scripts
{
  "lint": "eslint .",
  "typecheck": "tsc --noEmit",
  "test": "vitest run",
  "build": "vite build"
}
```

接进 [GitHub Actions]({{ '/posts/github-actions-tutorial/' | relative_url }})：

```yaml
- run: npm ci
- run: npm run lint
- run: npm run typecheck
- run: npm test
- run: npm run build
```

[质量门禁]({{ '/posts/se-quality-gates/' | relative_url }})里"快的在前、CI 不可绕过"的原则同样适用；包体积与依赖审计按需加入。

## 构建与部署

- `vite build` 产出 `dist/`，带内容哈希可长缓存
- History 路由配 SPA fallback（见[ React Router]({{ '/posts/react-router/' | relative_url }})）
- 代码分割用 `lazy` + `Suspense`，产物分析排查大依赖
- 静态资源与 HTML 的缓存策略见[ HTML 性能]({{ '/posts/html-performance/' | relative_url }})

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷三 · 前一篇 | [数据获取与缓存]({{ '/posts/react-data-fetching/' | relative_url }}) |
| 卷三 · 本篇 | TypeScript、测试与工程化 |
| 卷三 · 下一篇 | [实战：用 React + Vite 做一个内容管理界面]({{ '/posts/react-journey/' | relative_url }}) |
| 前置 | [TypeScript 入门]({{ '/posts/typescript-basics/' | relative_url }}) · [Vitest 测试]({{ '/posts/javascript-testing/' | relative_url }}) |
| 总览 | [React 学习路线总览]({{ '/posts/react-roadmap/' | relative_url }}) |
| 导航页 | [React 系列]({{ '/react/' | relative_url }}) |

## 踩坑与最佳实践

**测试查 class 或 DOM 层级**。重构即红，用 role/label。

**API 响应没运行时校验**。TS 类型在运行时消失，外部数据需验证。

**类型检查只在本地跑**。接进 CI 才防得住。

**组件库与业务逻辑混在一个测试里**。纯函数单测 + 组件交互测试分层。

**不设构建产物体积基线**。用分析工具定期看大依赖。

## 小结

- 用 `type`/`interface` 类型化 props 与事件，泛型 hook 传递类型
- Testing Library 按用户视角测行为，Vitest 快速反馈
- lint + typecheck + test + build 接进 CI 构成不可绕过的门禁
- 类型不替代运行时校验，构建与部署按静态站点最佳实践执行

最后一篇与 Vue 同题实战，把全系列串起来。

想深入的话，从这几个地方入手：

- [TypeScript 与 Vue]({{ '/posts/vue-typescript/' | relative_url }})
- [Vue 测试与工程化]({{ '/posts/vue-testing/' | relative_url }})
