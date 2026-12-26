---
title: 'createUseFetch'
description: 用于创建具有预定义默认选项的自定义 useFetch 组合式函数的工厂函数。
minimalVersion: "4.4"
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/fetch.ts
    size: xs
---

`createUseFetch` 创建一个带预定义选项的自定义 [`useFetch`](/docs/api/composables/use-fetch) 组合式函数。生成的组合式函数有完整的类型信息，行为与 `useFetch` 完全相同。每次调用时，它会将工厂选项作为默认值或覆盖值应用（见[默认模式与覆盖模式](#default-vs-override-mode)）。

::note
`createUseFetch` 是一个编译器宏。必须在应用或图层的 `composables/` 目录中将它用作**导出的**声明。Nuxt 会在构建时自动注入去重键。
::

## 用法

```ts [app/composables/useAPI.ts]
export const useAPI = createUseFetch({
  baseURL: 'https://api.nuxt.com',
})
```

```vue [app/pages/modules.vue]
<script setup lang="ts">
const { data: modules } = await useAPI('/modules')
</script>
```

## 默认模式 vs 覆盖模式 {#default-vs-override-mode}

### 默认模式（普通对象）

传入普通对象时，工厂选项会作为**默认值**。调用方可以覆盖任何选项：

```ts [app/composables/useAPI.ts]
export const useAPI = createUseFetch({
  baseURL: 'https://api.nuxt.com',
  lazy: true,
})
```

```ts
// 使用默认的 baseURL
const { data } = await useAPI('/modules')

// 调用方覆盖 baseURL
const { data } = await useAPI('/modules', { baseURL: 'https://other-api.com' })
```

### 覆盖模式（函数）

传入函数时，工厂选项会**覆盖**调用方的选项。该函数接收调用方的选项作为参数，可以读取这些选项来计算要覆盖的配置：

```ts [app/composables/useAPI.ts]
// 无论调用方传什么，baseURL 都会被强制设置
export const useAPI = createUseFetch(callerOptions => ({
  baseURL: 'https://api.nuxt.com',
}))
```

这适用于强制使用调用方不应修改的设置，例如身份验证标头或特定的基础 URL。

## 类型

```ts [Signature]
function createUseFetch (
  options?: Partial<UseFetchOptions> & { addons?: UseFetchAddon[] },
): typeof useFetch

function createUseFetch (
  options: (callerOptions: UseFetchOptions) => Partial<UseFetchOptions>,
): typeof useFetch

// where the client declares the routes it serves
function createUseFetch<Routes> (
  options: Partial<UseFetchOptions> & { routes: Routes, addons?: UseFetchAddon[] },
): DeclaredUseFetch<Routes>
```

返回的组合式函数的签名包含[附加组件](#addons)提供的自定义选项和返回值扩展。

## 参数

`createUseFetch` 接受普通选项对象，或在每次调用时覆盖调用方选项的函数 `(callerOptions) => options`。对象形式接受与 [`useFetch`](/docs/api/composables/use-fetch#parameters) 相同的选项，另加 [`addons`](#addons)。使用对象形式时可以传入 [`routes`](#typing-a-third-party-api)，为调用其他 API 的客户端提供类型。请参阅[默认模式与覆盖模式](#default-vs-override-mode)。只有传入普通选项对象时才支持 `addons`。

| 参数形式 | 传入的内容 | `addons` | `routes` | 优先级 |
|---|---|---|---|---|
| 普通对象 | `Partial<UseFetchOptions>` | 支持 | 支持 | 工厂选项作为默认值，调用方选项优先。 |
| 函数 | `(callerOptions) => Partial<UseFetchOptions>` | 不支持 | 不支持 | 工厂选项覆盖调用方选项。 |

## 返回值

`createUseFetch` 返回一个自定义组合式函数，它与 [`useFetch`](/docs/api/composables/use-fetch#return-values) 具有相同的签名和可等待的返回值：`data`、`pending`、`error`、`status`、`refresh`、`execute` 和 `clear`。它还包含其 [`addons`](#addons) 提供的自定义选项和返回值扩展。

## 为第三方 API 添加类型 {#typing-a-third-party-api}

默认情况下，使用 `createUseFetch` 创建的组合式函数根据你自己的服务器提供的路由推断类型。因此，发送到其他 API 的请求会解析为 `unknown`。传入 `routes` 可以说明该 API 提供了哪些路由，随后该组合式函数发出的每个请求都会改为根据这些路由进行解析：

```ts [app/composables/usePetStore.ts]
import type { DynamicParam, Endpoint } from 'nuxt/app'

interface Pet { id: number, name: string }

interface PetStoreRoutes {
  '/pets': {
    [Endpoint]: {
      GET: { response: Pet[], query: { limit?: number } }
      POST: { response: Pet, body: { name: string } }
    }
    // a path parameter, matched positionally
    [DynamicParam]: {
      [Endpoint]: { GET: { response: Pet } }
    }
  }
}

export const usePetStore = createUseFetch({
  baseURL: 'https://api.example.com',
  routes: {} as PetStoreRoutes,
})
```

```ts
const { data: pets } = await usePetStore('/pets')
//      ^? Pet[]
const { data: pet } = await usePetStore('/pets/42')
//      ^? Pet
await usePetStore('/pets', { method: 'post', body: { name: 'Rex' } })
await usePetStore('/pets', { method: 'post' })
//                          ^ body is required
```

```ts
// With experimental.strictRouteTypes enabled:
await usePetStore('/pats')
//                ^ no GET route matches '/pats'
await usePetStore('/pets', { method: 'put' })
//                          ^ no PUT route matches '/pets'
```

只会读取 `routes` 的类型，因此请传入 `{} as Routes`，请求发出前会丢弃该值。声明的路径会**按原样**匹配，因为这些路径来自 API 文档。不要为它们添加 `baseURL` 前缀。在运行时构造的路径会解析为 `unknown`。

默认情况下，`experimental.strictRouteTypes` 处于禁用状态。对于声明的路由未提供的路径或方法，与自己的服务端路由一样，代码仍可编译并解析为 `unknown`。启用 [`experimental.strictRouteTypes`](/docs/guide/going-further/experimental-features#strictroutetypes) 后，声明的路由集不支持的路径和方法会被拒绝。绝对 URL 不受此检查限制，未匹配的绝对 URL 会解析为 `unknown`。

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  experimental: {
    strictRouteTypes: true,
  },
})
```

::note
客户端声明的路由归该客户端所有。它们不会添加到应用的路由集中，因此普通的 `$fetch` 和 `useFetch` 不受影响。此客户端会根据声明的路由解析请求，无需使用你自己服务器的路由。
::

::tip
上述接口采用 [`fetchdts`](https://github.com/unjs/fetchdts) 所用的结构，Nuxt 为你的服务端路由生成的也是这种结构。因此，模块可以通过 `fetchdts/compiler` 中的 `compileRoutes`，根据 OpenAPI 文档等 API 描述生成这样的接口。然后将生成的接口传给 `routes`。
::

## 搭配自定义 `$fetch`

你可以向 `createUseFetch` 传入自定义的 `$fetch` 实例：

```ts [app/composables/useAPI.ts]
export const useAPI = createUseFetch(callerOptions => ({
  $fetch: useNuxtApp().$api as typeof $fetch,
  ...callerOptions,
}))
```

::important
这里必须使用**函数签名**（覆盖模式）。这样可以确保 [`useNuxtApp()`](/docs/api/composables/use-nuxt-app) 是在组合式函数调用位置的 setup 上下文中调用的，避免在模块作用域内调用。在模块作用域中，没有可用的 Nuxt 实例。
::

## 扩展 {#addons}

除了 `useFetch` 选项外，`createUseFetch` 还接受 `addons` 数组：badge[v4.6]{color="info" size="xs" class="align-middle"}。插件是使用 [`defineUseFetchAddon`](/docs/api/utils/define-use-fetch-addon) 定义的可重用行为单元。他们可以声明自定义调用站点选项，围绕处理程序运行中间件，扩展返回的对象，并将自定义逻辑附加到可组合项。

:read-more{to="/docs/api/utils/define-use-fetch-addon"}

:read-more{to="/docs/guide/recipes/custom-usefetch"}
