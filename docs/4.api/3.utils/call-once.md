---
title: "callOnce"
description: "在 SSR 或 CSR 期间只运行一次函数或代码块。"
minimalVersion: "3.9"
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/once.ts
    size: xs
---

::important
此工具自 [Nuxt v3.9](/blog/v3-9) 起可用。
::

## 目的

`callOnce` 在以下过程中仅运行一次指定的函数或代码块：

- 服务端渲染期间运行，水合期间不运行
- 在客户端导航（CSR）期间执行一次

适用于只应运行一次的代码，例如记录事件或初始化全局状态。

## 用法

默认情况下，`callOnce` 只运行一次代码。如果代码在服务端运行过，客户端就不会再次运行。即使在客户端多次调用 `callOnce`，例如导航回此页面，代码也不会再次运行。

```vue [app/app.vue]
<script setup lang="ts">
const websiteConfig = useState('config')

await callOnce(async () => {
  console.log('这只会被记录一次')
  websiteConfig.value = await $fetch('https://my-cms.com/api/website-config')
})
</script>
```

要在之后的客户端导航时再次执行，同时避免初次加载时在服务端和客户端重复执行，请使用 `navigation` 模式 :badge[v3.15]{color="info" size="xs" class="align-middle"}。应在这次导航时会再次执行的位置调用 `callOnce`，例如页面初始化代码。`app.vue` 中的初始化代码不会在客户端导航时再次运行，因此无法在该文件中使用此模式重新运行函数。

```vue [app/pages/index.vue]
<script setup lang="ts">
const websiteConfig = useState('config')

await callOnce(async () => {
  console.log('This will only be logged once and then on later visits to this page')
  websiteConfig.value = await $fetch('https://my-cms.com/api/website-config')
}, { mode: 'navigation' })
</script>
```

::important
`navigation` 模式自 [Nuxt v3.15](/blog/v3-15) 起可用。
::

::tip{to="/docs/getting-started/state-management#usage-with-pinia"}
`callOnce` 与 [Pinia 模块](/modules/pinia)结合使用时，可用于调用 store 操作。
::

:read-more{to="/docs/getting-started/state-management"}

::warning
`callOnce` 返回 `Promise<void>`，不会返回 `fn` 的值。如果需要在 SSR 期间获取数据，请使用 [`useAsyncData`](/docs/api/composables/use-async-data) 或 [`useFetch`](/docs/api/composables/use-fetch)。
::

::note
`callOnce` 是一个可组合函数，应直接在 setup 函数、插件或路由中间件中调用，因为它需要将数据添加到 Nuxt payload，以避免页面在水合时在客户端重新调用该函数。
::

如果 `fn` 抛出错误，Nuxt 不会保存该键。下次用该键调用 `callOnce` 时可以再次运行 `fn`。

传入非函数类型的 `fn` 会抛出 [`NUXT_E7008`](/docs/errors/e7008)。如果在源码中省略 `key`，Nuxt 会在构建时注入一个键。传入空的 `key`（或在运行时调用 `callOnce` 时未解析出字符串键）会抛出 [`NUXT_E7010`](/docs/errors/e7010)。

## 类型

```ts [Signature]
export function callOnce (key?: string, fn?: (() => any | Promise<any>), options?: CallOnceOptions): Promise<void>
export function callOnce (fn?: (() => any | Promise<any>), options?: CallOnceOptions): Promise<void>

type CallOnceOptions = {
  /**
   * callOnce 函数的执行模式
   * @default 'render'
   */
  mode?: 'navigation' | 'render'
}
```

## 参数

| 名称 | 说明 |
| --- | --- |
| `key` | 确保代码只运行一次的唯一键。如果省略，Nuxt 会根据文件路径和文件中带键组合式函数（如 `useState`、`useAsyncData` 和 `callOnce`）的调用顺序生成键。如果需要在编辑代码后保持键不变，请显式传入键。 |
| `fn` | 要运行一次的函数。可以是异步函数。 |
| `options` | 设置模式：`navigation` 表示导航时重新执行，`render` 表示在应用的整个生命周期中只运行一次。默认为 `render`。 |

- `render`：仅在首次渲染（SSR 或 CSR）时运行一次。默认模式。
- `navigation`：首次渲染时运行一次，随后在客户端导航时，每当调用位置的代码重新执行（例如进入页面组件）就再次运行。

## 返回值

`callOnce` 返回 `Promise<void>`。如果 `fn` 是异步函数，请等待它完成。`fn` 解析出的值会被丢弃。
