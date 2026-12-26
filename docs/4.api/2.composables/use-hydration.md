---
title: 'useHydration'
description: '允许对 hydration 周期进行完全控制，以便从服务器设置和接收数据。'
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/hydrate.ts
    size: xs
---

`useHydration` 在服务端为每个 HTTP 请求设置数据，并在客户端还原这些数据。需要完全控制水合周期时，可以使用它。

::note
这是一个供插件和 Nuxt 模块在 SSR 期间同步及还原状态的高级组合式函数。如果你在应用中需要全局响应式且对 SSR 友好的状态，请改用 [`useState`](/docs/api/composables/use-state)。
::

## 用法

在服务端，`useHydration` 将 `get` 的结果存储在 `nuxtApp.payload` 中你提供的键下。水合期间，客户端读取该值并传给 `set`。这样可以避免重复计算或重复调用 API。

::code-group

```ts [With useHydration]
export default defineNuxtPlugin(() => {
  const myStore = new MyStore()

  useHydration(
    'myStoreState',
    () => myStore.getState(),
    data => myStore.setState(data),
  )
})
```

```ts [Without useHydration]
export default defineNuxtPlugin((nuxtApp) => {
  const myStore = new MyStore()

  if (import.meta.server) {
    nuxtApp.hooks.hook('app:rendered', () => {
      nuxtApp.payload.myStoreState = myStore.getState()
    })
  }

  if (import.meta.client) {
    nuxtApp.hooks.hook('app:created', () => {
      myStore.setState(nuxtApp.payload.myStoreState)
    })
  }
})
```
::

## 类型

```ts [Signature]
export const useHydration: <K extends keyof NuxtPayload, T = NuxtPayload[K]>(key: K, get: () => T, set: (value: T) => void) => void
```

## 参数

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| `key` | `K extends keyof NuxtPayload` | 用于标识 `nuxtApp.payload` 中数据的唯一键。 |
| `get` | `() => T` | **仅在服务端**运行的函数（SSR 渲染完成后），返回要存入 payload 的值。 |
| `set` | `(value: T) => void` | **仅在客户端**运行的函数，用于接收数据（在应用创建时运行，如果在水合期间稍后注册，则立即运行）。 |

## 返回值

此可组合项不返回任何值。

::read-more{to="/docs/api/composables/on-prehydrate"}
进一步了解如何使用 `onPrehydrate` 在即将水合前于浏览器中运行回调。
::
