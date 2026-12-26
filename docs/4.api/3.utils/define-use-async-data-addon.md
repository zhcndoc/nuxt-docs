---
title: 'defineUseAsyncDataAddon'
description: 定义一个可复用的扩展，用于扩展通过 createUseAsyncData 创建的组合式函数。
minimalVersion: "4.6"
links:
  - label: Source
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/addons.ts
    size: xs
---

`defineUseAsyncDataAddon` 为通过 [`createUseAsyncData`](/docs/api/composables/create-use-async-data) 创建的 `useAsyncData` 组合式函数定义可复用的扩展。

扩展可以声明自定义调用选项、使用中间件包装处理程序、附加自定义响应式逻辑，或扩展返回的对象。

:read-more{to="/docs/api/utils/define-use-fetch-addon" title="defineUseFetchAddon：useAsyncData 的扩展与 useFetch 的扩展工作方式相同"}

## 用法

例如，添加一个 `pollEvery` 选项的扩展，可按间隔刷新数据：

```ts [app/composables/usePolledAsyncData.ts]
const polling = defineUseAsyncDataAddon({
  setup: (options: UseAsyncDataAddonOptions<{ pollEvery?: number }>) => {
    if (import.meta.server || !options.pollEvery) { return }
    return (asyncData) => {
      const interval = setInterval(() => asyncData.refresh(), options.pollEvery)
      onScopeDispose(() => clearInterval(interval))
    }
  },
})

export const usePolledAsyncData = createUseAsyncData({ addons: [polling] })
```

```vue [app/pages/index.vue]
<script setup lang="ts">
// refreshes the data every 30 seconds
const { data } = await usePolledAsyncData(
  'mountains',
  () => $fetch('https://api.nuxtjs.dev/mountains'),
  { pollEvery: 30_000 },
)
</script>
```

::note
扩展按 `addons` 数组中的顺序运行，第一个扩展的中间件作为最外层包装器。同一个扩展对象在列表中出现多次时，也只会运行一次。
::

## 扩展返回值

如果 `setup` 返回函数，调用该函数时会传入异步数据实例。该函数返回的任何对象都会合并到组合式函数的返回值中。

`then`、`catch` 和 `finally` 键不会参与合并。这些键下的函数会包装对应的 Promise 方法。非函数值（例如 `then` 下的字符串）会被忽略，不会暴露在组合式函数上。请参阅[包装 `then`、`catch` 和 `finally`](/docs/api/utils/define-use-fetch-addon#wrapping-then-catch-and-finally)。

例如，下面的附加组件通过自定义 `refreshOnFocus` 选项控制是否在窗口重新获得焦点时刷新数据，并向调用方提供焦点状态：

```ts [app/composables/useCustomAsyncData.ts]
import { useWindowFocus } from '@vueuse/core'

const refreshOnFocus = defineUseAsyncDataAddon({
  // augment the call-site options for the custom useAsyncData instance 👇
  setup: (options: UseAsyncDataAddonOptions<{ refreshOnFocus?: boolean }>) => {
    // 👈 run code *before* creating the `useAsyncData` instance
    return (asyncData) => {
      // 👈 run code *after* creating the `useAsyncData` instance
      const focused = import.meta.client ? useWindowFocus() : shallowRef(false)

      if (import.meta.client && options.refreshOnFocus) {
        watch(focused, (isFocused) => {
          if (isFocused) { asyncData.refresh() }
        })
      }

      return { focused } // 👈 extend the returned object with a new property
    }
  },
})

export const useCustomAsyncData = createUseAsyncData({ addons: [refreshOnFocus] })
```

```vue [app/pages/index.vue]
<script setup lang="ts">
// `refreshOnFocus` is typed on the created composable
const { data, focused } = await useCustomAsyncData(
  'mountains',
  () => $fetch('https://api.nuxtjs.dev/mountains'),
  { refreshOnFocus: true },
)
</script>
```

::note
如果 `setup` 提前返回（返回 `undefined`），运行时会省略所有扩展属性，即使 TypeScript 已从返回的对象推断出这些属性。如果调用方期望每次调用都具有这些属性，包括 SSR 期间，请始终返回扩展对象。
::

## 类型

```ts [Signature]
function defineUseAsyncDataAddon<Opts extends Record<string, any> = {}, Ext = {}> (addon: {
  setup: (options: UseAsyncDataAddonOptions<Opts>) => ((asyncData: AsyncDataAddonInstance) => Ext | void) | void
}): UseAsyncDataAddon<Opts, Ext>
```
