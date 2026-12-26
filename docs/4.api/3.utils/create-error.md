---
title: 'createError'
description: 创建一个带有额外元数据的错误对象。
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/error.ts
    size: xs
---

你可以使用此函数创建带有额外元数据的错误对象。它在 Vue 应用和服务端代码中都可用，所创建的错误对象用于抛出。在服务端代码中，请从 `nuxt/server` 导入它（见[服务端错误](/docs/api/server/errors)）。

## 参数

- `err`: `string | { cause, data, message, name, stack, status, statusText, fatal }`

你可以向 `createError` 传入字符串或对象。如果传入字符串，则该字符串将作为错误的 `message`，并且 `status` 默认为 `500`。如果传入对象，则可以设置错误的多个属性，例如 `status`、`message` 以及其他错误属性。

## 在 Vue 应用中

如果你抛出由 `createError` 创建的错误：

- 在服务端，会触发全屏错误页面，你可以使用 `clearError` 清除它。
- 在客户端，会抛出一个非致命错误以便你处理。如果你需要触发全屏错误页面，可以通过设置 `fatal: true` 来实现。

### 示例

```vue [app/pages/movies/[slug\\].vue]
<script setup lang="ts">
const route = useRoute()
const { data } = await useFetch(`/api/movies/${route.params.slug}`)
if (!data.value) {
  throw createError({ status: 404, statusText: '页面未找到' })
}
</script>
```

### 错误原因

创建错误时，你可以传入 `cause`，以保留你正在包装的原始错误：

```ts
try {
  await fetchMovie(route.params.slug)
} catch (cause) {
  throw createError({
    status: 500,
    message: '无法加载电影',
    cause,
  })
}
```

在开发环境中，错误原因链会通过错误对象的 `cause` 属性暴露给你的[错误页面](/docs/getting-started/error-handling#error-page)，并序列化为 `{ name, message, stack, cause }`（原始类型的原因会按原样传递；其他值则会被省略）。在生产环境中，原因永远不会包含在错误响应或错误页面负载中。

## 在服务端代码中

在服务端代码中，从 `nuxt/server` 导入 `createError`，并在处理程序中抛出它创建的错误。发送错误响应时将使用错误的 `status`、`statusText` 和 `headers`。

### 示例

```ts [server/api/error.ts]
import { createError, defineHandler } from 'nuxt/server'

export default defineHandler(() => {
  throw createError({
    status: 404,
    statusText: 'Page Not Found',
  })
})
```

使用 `data` 属性将数据传回客户端。使用 `useFetch` 处理错误时，可以通过 `error.value.data.data` 获取自定义数据。`data` 中的所有内容都会传到客户端。为避免潜在的安全问题，请勿在消息中放入用户动态输入的内容。

::read-more{to="/docs/api/server/errors"}
了解服务端代码中的 `createError`、`isNuxtError` 和错误类型。
::

:read-more{to="/docs/getting-started/error-handling"}
