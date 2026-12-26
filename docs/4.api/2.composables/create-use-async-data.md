---
title: 'createUseAsyncData'
description: 用于创建自定义 useAsyncData 组合式函数的工厂函数，并可预先定义默认选项。
minimalVersion: "4.4"
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/asyncData.ts
    size: xs
---

`createUseAsyncData` 创建一个带预定义选项的自定义 [`useAsyncData`](/docs/api/composables/use-async-data) 组合式函数。生成的组合式函数有完整的类型信息，行为与 `useAsyncData` 完全相同，并在每次调用时将工厂选项作为默认值或覆盖值应用（见[默认模式与覆盖模式](#default-vs-override-mode)）。

::note
`createUseAsyncData` 是一个编译器宏。它必须作为 **导出** 声明使用，并放置在 `composables/` 目录（或 Nuxt 编译器扫描的任何目录）中。Nuxt 会在构建时自动注入去重键。
::

## 用法

```ts [app/composables/useCachedData.ts]
export const useCachedData = createUseAsyncData({
  getCachedData (key, nuxtApp, ctx) {
    if (ctx.cause !== 'initial' && !nuxtApp.isHydrating) {
      return undefined
    }
    if (Object.hasOwn(nuxtApp.payload.data, key) && nuxtApp.payload.data[key] !== undefined) {
      return nuxtApp.payload.data[key]
    }
    if (Object.hasOwn(nuxtApp.static.data, key)) {
      return nuxtApp.static.data[key]
    }
  },
})
```

此包装器在首次调用和水合期间优先复用 `payload.data` 中的缓存条目，其次使用 `static.data`。由于 [`experimental.granularCachedData`](/docs/guide/going-further/experimental-features#granularcacheddata) 默认启用，如果在 `refresh:manual`、`refresh:hook` 或 `watch` 时返回了缓存值，就会跳过处理程序。提供自定义 `getCachedData` 还会禁用通过 [`experimental.purgeCachedData`](/docs/guide/going-further/experimental-features#purgecacheddata) 执行的自动清理，因此缓存条目会一直保留在 `payload.data` 中，直到被清除。

```vue [app/pages/index.vue]
<script setup lang="ts">
const { data: mountains } = await useCachedData(
  'mountains',
  () => $fetch('https://api.nuxtjs.dev/mountains'),
)
</script>
```

生成的组合式函数具有与 [`useAsyncData`](/docs/api/composables/use-async-data) 相同的签名和返回类型。

## 类型

```ts [Signature]
function createUseAsyncData<
  FResT,
  FDataT = FResT,
  FPickKeys extends KeysOf<FDataT> = KeysOf<FDataT>,
  FDefaultT = undefined,
  const FAddons extends ReadonlyArray<UseAsyncDataAddon<any, any>> = [],
> (
  options?: Partial<AsyncDataOptions<FResT, FDataT, FPickKeys, FDefaultT>> & { addons?: FAddons },
): UseAsyncData<FResT, FDataT, FPickKeys, FDefaultT, MergedAddonsOptions<FAddons>, MergedAddonsExtensions<FAddons>>

function createUseAsyncData<
  FResT,
  FDataT = FResT,
  FPickKeys extends KeysOf<FDataT> = KeysOf<FDataT>,
  FDefaultT = undefined,
> (
  options: (callerOptions: AsyncDataOptions<unknown>) => Partial<AsyncDataOptions<FResT, FDataT, FPickKeys, FDefaultT>>,
): UseAsyncData<FResT, FDataT, FPickKeys, FDefaultT>
```

返回的组合式函数的签名包含[附加组件](#addons)提供的自定义选项和返回值扩展。

## 参数

`createUseAsyncData` 接受普通选项对象（与 [`useAsyncData`](/docs/api/composables/use-async-data#parameters) 的选项相同，另加 [`addons`](#addons)）或在每次调用时覆盖调用方选项的函数 `(callerOptions) => options`。请参阅[默认模式与覆盖模式](#default-vs-override-mode)。只有传入普通选项对象时才支持 `addons`。

## 返回值

`createUseAsyncData` 返回一个自定义组合式函数，它与 [`useAsyncData`](/docs/api/composables/use-async-data#return-values) 具有相同的签名和可等待的返回值（`data`、`pending`、`error`、`status`、`refresh`、`execute` 和 `clear`），还包括其 [`addons`](#addons) 提供的自定义选项和返回值扩展。

## 默认模式与覆盖模式 {#default-vs-override-mode}

### 默认模式（普通对象）

传入普通对象时，工厂选项将作为**默认值**，调用者可以覆盖任何选项：

```ts [app/composables/useLazyData.ts]
export const useLazyData = createUseAsyncData({
  lazy: true,
  server: false,
})
```

```ts
// Uses the defaults (lazy: true, server: false)
const { data: lazyData } = await useLazyData('lazy-mountains', () => $fetch('https://api.nuxtjs.dev/mountains'))

// Caller overrides server to true
const { data: serverData } = await useLazyData('server-mountains', () => $fetch('https://api.nuxtjs.dev/mountains'), { server: true })
```

### 覆盖模式（函数）

传入函数时，工厂选项将**覆盖**调用者的选项。该函数接收调用者选项作为参数：

```ts [app/composables/useStrictData.ts]
// 始终强制 deep 为 false
export const useStrictData = createUseAsyncData(callerOptions => ({
  deep: false,
}))
```

## 附加组件 {#addons}

除了 `useAsyncData` 选项外，`createUseAsyncData` 还接受 `addons` 数组：badge[v4.6]{color="info" size="xs" class="align-middle"}。插件是使用 [`defineUseAsyncDataAddon`](/docs/api/utils/define-use-async-data-addon) 定义的可重用行为单元。他们可以声明自定义调用站点选项，围绕处理程序运行中间件，扩展返回的对象，并将自定义逻辑附加到可组合项。

:read-more{to="/docs/api/utils/define-use-async-data-addon"}

:read-more{to="/docs/api/composables/create-use-fetch"}
