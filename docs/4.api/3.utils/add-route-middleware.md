---
title: 'addRouteMiddleware'
description: 'addRouteMiddleware() 在应用中动态添加路由中间件。'
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/router.ts
    size: xs
---

::note
路由中间件是存储在 Nuxt 应用的 [`app/middleware/`](/docs/directory-structure/app/middleware) 目录中的导航守卫（除非[另有设置](/docs/api/nuxt-config#middleware)）。
::

## 类型

```ts [Signature]
function addRouteMiddleware (name: string, middleware: RouteMiddleware, options?: AddRouteMiddlewareOptions): () => void
function addRouteMiddleware (middleware: RouteMiddleware): () => void

interface AddRouteMiddlewareOptions {
  global?: boolean
}
```

## 参数

### `name`

- **类型：** `string` | `RouteMiddleware`

第一个参数可以是字符串或 `RouteMiddleware` 函数。该函数的第一个参数是下一条路由 `to`，第二个参数是当前路由 `from`。两者都是 Vue 路由对象。

了解有关[路由对象](/docs/api/composables/use-route)可用属性的更多信息。

### `middleware`

- **类型：** `RouteMiddleware`

第二个参数是 `RouteMiddleware` 函数。它接收 `to` 和 `from` 路由对象。如果 `addRouteMiddleware()` 的第一个参数已经是函数，则此参数可选。

### `options`

- **类型：** `AddRouteMiddlewareOptions`

可选。将 `global` 设为 `true` 可将该路由中间件标记为全局中间件。默认值为 `false`。

## 返回值

`addRouteMiddleware()` 返回一个移除该中间件的函数。如果中间件只应在应用生命周期的一部分时间内生效，请使用此返回值：

```ts [app/plugins/onboarding.ts]
export default defineNuxtPlugin(() => {
  const onboarded = useCookie<boolean>('onboarded')
  if (onboarded.value) {
    return
  }

  const unregister = addRouteMiddleware((to) => {
    if (to.path !== '/onboarding') {
      return navigateTo('/onboarding')
    }
  })

  watch(onboarded, (value) => {
    if (value) {
      unregister()
    }
  })
})
```

从组件中注册中间件时，请在组件卸载时调用返回的函数，例如使用 `onScopeDispose(unregister)`。如果要在离开当前页面时执行守卫，请改用 [`onBeforeRouteLeave`](https://router.vuejs.org/api/functions/onBeforeRouteLeave.html)。

删除覆盖 `app/middleware/` 目录中的中间件的命名中间件可恢复原始中间件。如果该名称此后已使用不同的函数再次注册，则返回的函数不执行任何操作。

## Example

### 命名路由中间件

```ts [app/plugins/my-plugin.ts]
export default defineNuxtPlugin(() => {
  addRouteMiddleware('named-middleware', () => {
    console.log('在 Nuxt 插件中添加的命名中间件')
  })
})
```

以这种方式注册的具名中间件会覆盖 `app/middleware/` 目录中已有的同名中间件。

### 全局路由中间件

可以通过两种方式定义全局路由中间件：

- 将函数作为第一个参数传入，不提供名称。Nuxt 会将它视为全局中间件，并在每次路由更改时运行。

  ```ts [app/plugins/my-plugin.ts]
  export default defineNuxtPlugin(() => {
    addRouteMiddleware((to, from) => {
      console.log('在每次路由变化时运行的匿名全局中间件')
    })
  })
  ```

- 设置可选的第三个参数 `{ global: true }`，指明路由中间件是否全局生效。

  ```ts [app/plugins/my-plugin.ts]
  export default defineNuxtPlugin(() => {
    addRouteMiddleware('global-middleware', (to, from) => {
      console.log('在每次路由变化时运行的全局中间件')
    },
    { global: true },
    )
  })
  ```

通过 `addRouteMiddleware` 添加的全局中间件在 `app/middleware/` 目录中的全局中间件之后运行（除非注册的是某个全局中间件文件导出的同一个函数，此时 Nuxt 会将其去重并保留原有位置）。
