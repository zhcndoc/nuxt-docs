---
title: 'abortNavigation'
description: 'abortNavigation 会停止导航，如果传入了错误，还会抛出该错误。'
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/router.ts
    size: xs
---

::warning
`abortNavigation` 只能在[路由中间件处理程序](/docs/directory-structure/app/middleware)中使用。在开发环境中，如果没有待处理的导航，调用它会抛出 [`NUXT_E2003`](/docs/errors/e2003)。
::

## 类型

```ts [Signature]
export function abortNavigation (err?: string | Partial<NuxtError>): false
```

## 参数

### `err`

- **类型**：`string` | `Partial<NuxtError>`

  可选的错误。空字符串视为未传入。其他值会传给 [`createError`](/docs/api/utils/create-error) 并抛出生成的错误。字符串会成为错误消息，对象则可以设置 `status`、`statusText` 和 `fatal` 等字段。

## 返回值

未传入 `err`（或传入空字符串 `''`）时，`abortNavigation` 返回 `false`。在中间件中返回该值可以取消导航。

传入其他任何 `err` 时，`abortNavigation` 会抛出由 `createError` 创建的错误，不会返回。

- **返回 `false`**：在服务端，以及启用页面的纯客户端渲染首次水合期间，中间件返回 `false` 会让 Nuxt 显示状态码为 `404` 的错误页面。禁用页面时，轻量级路由器会取消此次纯客户端首次水合，不会调用 `showError`。在后续客户端导航期间，返回 `false` 会取消导航。
- **抛出错误**：启用页面时，`abortNavigation` 在服务端或首次加载期间抛出的任何错误都会打开错误页面。后续客户端导航时，传入 `fatal: true` 会让 Nuxt 在抛出错误之前调用 `showError`，从而打开错误页面，而不只是中止导航。

## 示例

```ts [app/middleware/auth.ts]
export default defineNuxtRouteMiddleware((to, from) => {
  const user = useState('user', () => ({ isAuthorized: false }))

  if (!user.value.isAuthorized) {
    return abortNavigation()
  }

  if (to.path !== '/edit-post') {
    return navigateTo('/edit-post')
  }
})
```

### 将 `err` 作为字符串

```ts [app/middleware/auth.ts]
export default defineNuxtRouteMiddleware((to, from) => {
  const user = useState('user', () => ({ isAuthorized: false }))

  if (!user.value.isAuthorized) {
    return abortNavigation('Insufficient permissions.')
  }
})
```

### 将 `err` 作为对象传入

```ts [app/middleware/auth.ts]
export default defineNuxtRouteMiddleware(() => {
  const user = useState('user', () => ({ isAuthorized: false }))

  if (!user.value.isAuthorized) {
    return abortNavigation({
      status: 403,
      statusText: 'Forbidden',
      fatal: true,
    })
  }
})
```

也可以传入捕获的 [`Error`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) 实例（`Error` 可赋值给 `Partial<NuxtError>`，并会直接传给 `createError`）：

```ts [app/middleware/auth.ts]
export default defineNuxtRouteMiddleware(() => {
  try {
    // code that might throw an error
  } catch (err) {
    return abortNavigation(err instanceof Error ? err : 'Request failed.')
  }
})
```
