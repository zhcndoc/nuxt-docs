---
title: "$fetch"
description: $fetch 是 Vue 应用的 HTTP 请求辅助函数，支持 JSON 处理、重试、拦截器和类型化服务端路由。
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/core/templates.ts
    size: xs
---

`$fetch` 从你的 Vue 应用发起 HTTP 请求。它在应用代码中自动导入，基于 [ofetch](https://github.com/unjs/ofetch) 构建。

与原生 `fetch` 相比，`$fetch` 会序列化 JSON 请求体、解析响应体、在收到 `4xx` 和 `5xx` 响应时抛出错误，并重试失败的请求。

::tip{icon="i-lucide-rocket"}
服务端渲染期间，使用以 `/` 开头的路径调用 `$fetch` 时，可以在进程内调用匹配的 [API 路由](/docs/directory-structure/server/api)（模拟请求），**省去一次额外的网络调用**。传入 `Request` 对象则会改为通过 `globalThis.fetch` 发起请求。
::

::note{color="blue" icon="i-lucide-info"}
在组件中使用 `$fetch` 而不通过 [`useAsyncData`](/docs/api/composables/use-async-data) 封装，会导致数据被获取两次：最初在服务端获取一次，然后在客户端水合期间再次获取，因为 `$fetch` 不会将状态从服务端传递到客户端。因此，客户端必须重新获取数据，导致两端都会执行 fetch。
::

::note
`$fetch` 不属于 `nuxt/server`。在服务端路由中，使用 [`serverFetch`](/docs/api/server/fetch) 调用应用的其他路由，使用原生 `fetch` 请求其他 URL。
::

## 用法

使用 [`useFetch`](/docs/api/composables/use-fetch) 或 [`useAsyncData`](/docs/api/composables/use-async-data) + `$fetch` 获取组件数据，避免重复请求。

```vue [app/app.vue]
<script setup lang="ts">
// During SSR data is fetched twice, once on the server and once on the client.
const dataTwice = await $fetch('/api/item')

// During SSR data is fetched only on the server side and transferred to the client.
const { data } = await useAsyncData('item', () => $fetch('/api/item'))

// You can also useFetch as shortcut of useAsyncData + $fetch
const { data } = await useFetch('/api/item')
</script>
```

:read-more{to="/docs/getting-started/data-fetching"}

在仅在客户端运行的方法中使用 `$fetch`。

```vue [app/pages/contact.vue]
<script setup lang="ts">
async function contactForm () {
  await $fetch('/api/contact', {
    method: 'POST',
    body: { hello: 'world' },
  })
}
</script>

<template>
  <button @click="contactForm">
    Contact
  </button>
</template>
```

::tip
在 Nuxt 中，`$fetch` 是发起 HTTP 调用的首选方式，替代为 Nuxt 2 设计的 [@nuxt/http](https://github.com/nuxt/http) 和 [@nuxtjs/axios](https://github.com/nuxt-community/axios-module)。
::

::note
如果在开发期间使用 `$fetch` 请求带自签名证书的（外部）HTTPS URL，请在环境中设置 `NODE_TLS_REJECT_UNAUTHORIZED=0`。
::

## 类型

`$fetch` 的类型为 `TypedFetch`（也从 `nuxt/app` 以 `$Fetch` 的名称导出）。省略类型实参 `T` 时，解析后的类型根据匹配的服务端路由（`TypedServerResponse`）推断；如果没有路由匹配，则为 `unknown`。传入 `T` 会覆盖推断出的响应类型。

类型化调用的选项使用 `TypedFetchOptions`。对于外部 URL 或应用未提供服务的路径，`nuxt/app` 导出了 `FetchOptions`（`TypedFetchOptions<string, AnyServerRouteMethod>`）。

```ts
const $fetch: TypedFetch
```

## 选项 {#options}

`$fetch` 接受原生 [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/RequestInit) 的所有选项，例如 `signal`、`cache` 和 `credentials`，以及以下选项。在 `experimental.defaults.useFetch` 下配置的默认值（`timeout`、`retry`、`retryDelay`、`retryStatusCodes`）会应用于 [`useFetch`](/docs/api/composables/use-fetch)，不影响直接调用 `$fetch`。

| 选项 | 类型 | 默认值 | 说明 |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `method` | `AnyServerRouteMethod` | `'GET'` | HTTP 方法。发送请求前会转换为大写。启用 [`experimental.strictRouteTypes`](/docs/guide/going-further/experimental-features#strictroutetypes) 后，匹配的路由不处理的方法会产生类型错误。该标志默认为 `false`，因此即使没有匹配的路由处理某个方法，仍会接受 `AnyServerRouteMethod` 中的任意有效 HTTP 方法。 |
| `query` | `Record<string, any>` | - | 添加到 URL 的查询参数。单个值会替换 URL 中已有的同名键，数组会为每一项添加一个条目并保留已有条目，`undefined` 则会移除该键。对象会进行 JSON 编码。 |
| `body` | `BodyInit \| Record<string, any> \| any[]` | - | 请求体。请参阅[请求体](#request-body)。 |
| `headers` | `Record<string, string> \| [string, string][] \| Headers` | - | 请求头。 |
| `baseURL` | `string` | - | 请求路径的前缀。未提供时，Nuxt 会为相对路径添加 `app.baseURL` 前缀。请参阅[基础 URL](#base-url)。 |
| `retry` | `number \| false` | `1`，对于 `POST`、`PUT`、`PATCH`、`DELETE` 为 `0` | 请求失败时的重试次数。请参阅[重试](#retries)。 |
| `retryDelay` | `number \| (context) => number` | `0` | 每次重试前的等待时间，以毫秒为单位。 |
| `retryStatusCodes` | `number[]` | `[408, 409, 425, 429, 500, 502, 503, 504]` | 触发重试的响应状态码。 |
| `timeout` | `number` | - | 中止请求前等待的毫秒数。如果同时传入 `signal`，则两者结合使用。 |
| `responseType` | `'json' \| 'text' \| 'blob' \| 'arrayBuffer' \| 'stream'` | 自动检测 | 读取响应体的方式。请参阅[响应体](#response-body)。 |
| `parseResponse` | `(text: string) => any` | `JSON.parse` | 替代 `JSON.parse` 解析响应文本。设置后，除非响应体为空，否则始终会将其作为文本读取并传给此函数。 |
| `ignoreResponseError` | `boolean` | `false` | 收到 `4xx` 或 `5xx` 响应时，返回解析后的响应体，不抛出错误。 |
| `onRequest` | `(context) => void \| Promise<void>` | - | 在请求发送前调用。请参阅[拦截器](#interceptors)。 |
| `onRequestError` | `(context) => void \| Promise<void>` | - | 请求失败且没有收到响应时调用。 |
| `onResponse` | `(context) => void \| Promise<void>` | - | 每次收到响应并解析完响应体后调用。 |
| `onResponseError` | `(context) => void \| Promise<void>` | - | 响应状态码为 `4xx` 或 `5xx` 时，在 `onResponse` 之后调用，除非设置了 `ignoreResponseError`。 |

类型定义中没有 `params` 选项。请改用 `query`。

### 请求体 {#request-body}

对于 `POST`、`PUT`、`PATCH` 和 `DELETE` 请求，普通对象、数组或具有 `toJSON()` 方法的对象会通过 `JSON.stringify` 序列化。随后，除非你已自行设置，否则 `$fetch` 会将 `content-type` 和 `accept` 标头设为 `application/json`。如果将 `content-type` 设为 `application/x-www-form-urlencoded`，对象就会改为编码为表单字段。请求方法从 `method` 选项读取，因此传入 `Request` 对象时还需传入 `method`，才能序列化请求体。

其他内容（例如 `FormData`、`URLSearchParams`、`Blob`、`ArrayBuffer` 或字符串）会原样发送。除非自行设置，否则字符串请求体也会使用 JSON 的 `content-type` 和 `accept` 标头，因此要发送纯文本，请传入 `headers: { 'content-type': 'text/plain' }`。

```ts [app/utils/upload.ts]
export async function upload (file: File) {
  const form = new FormData()
  form.append('file', file)

  return await $fetch('/api/upload', {
    method: 'POST',
    body: form,
  })
}
```

### 响应体 {#response-body}

除非设置了 `responseType`，否则会根据响应的 `content-type` 读取响应体：

| `content-type` | 解析结果 |
| ---------------------------------------------------------------- | ------------------------------------- |
| `application/json`、`application/*+json` 或没有 `content-type` | 解析后的 JSON，若为空则为 `undefined` |
| `text/event-stream`                                              | A `ReadableStream`                    |
| `text/*`，或完全匹配 `application/xml`、`application/xhtml`、`application/html` 或 `image/svg` | 字符串 |
| 其他任何类型 | `Blob` |

对 `HEAD` 请求的响应以及状态码为 `204`、`205` 或 `304` 的响应没有可读取的响应体。

如果将 `responseType` 设为 `'json'` 以外的值，请自行指定结果类型：

```ts [app/utils/download.ts]
export async function download (id: string) {
  return await $fetch<Blob>(`/api/files/${id}`, { responseType: 'blob' })
}
```

### 基础 URL {#base-url}

`baseURL` 会添加到字符串请求的开头，除非请求已经以它开头。

未传入 `baseURL` 时，`$fetch` 会给相对路径添加应用的 [`app.baseURL`](/docs/api/nuxt-config#baseurl) 前缀，因此即使应用部署在子路径上，`$fetch('/api/hello')` 也能到达你的服务端路由。绝对 URL 和已将 `app.baseURL` 作为完整路径段前缀的路径保持不变（例如，当 `app.baseURL` 为 `/app` 时，`/app/api` 符合条件，`/application` 不符合）。传入 `baseURL` 会对本次调用关闭自动添加前缀的行为。`app.baseURL` 前缀是在发送请求时添加的，因此拦截器中的 `options.baseURL` 仍为 `undefined`。

### 重试 {#retries}

如果响应状态码位于 `retryStatusCodes` 中，就会重试请求。请求失败却没有收到响应（网络错误或 `timeout`）时，按状态码 `500` 处理，因此只有当 `500` 位于 `retryStatusCodes` 中时才会重试。只要没有设置 `timeout`，通过 `signal` 中止的请求就不会重试。

默认情况下，`GET` 和其他不带 payload 的方法会重试一次。`POST`、`PUT`、`PATCH` 和 `DELETE` 不会重试，以免有副作用的请求被发送两次。默认行为仅由 `method` 选项决定，因此传入 `Request` 对象时，请同时传入 `method` 或 `retry`。设置 `retry` 可启用或禁用重试。请仅对可以安全发送两次的请求启用重试，例如用于设置值的 `PUT` 请求：

```ts [app/utils/cart.ts]
export async function setQuantity (itemId: string, quantity: number) {
  return await $fetch(`/api/cart/${itemId}`, {
    method: 'PUT',
    body: { quantity },
    retry: 3,
    retryDelay: 500,
    retryStatusCodes: [503],
  })
}
```

每次重试都从上次尝试的 URL 开始，重新运行完整的请求流程，包括拦截器。因此，`onRequest` 添加到 `query` 的数组会在每次重试时再次追加所有条目，请在此处设置单个值。重试会复用首次尝试的 `signal`，所以请求一旦超时或被中止，之后的重试都会立即失败。

### 拦截器 {#interceptors}

`onRequest`、`onRequestError`、`onResponse` 和 `onResponseError` 选项分别接受一个函数，或按顺序运行的函数数组。每个函数都会收到上下文对象，也可以是 `async` 函数，此时 `$fetch` 会等待它执行完毕。

| 属性 | 说明 |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `request` | 传给 `$fetch` 的请求。 |
| `options` | 解析后的选项。`options.headers` 始终是 `Headers` 对象。在 `onRequest` 中所做的更改会应用于将要发送的请求。只有在请求为字符串时，对 `query` 和 `baseURL` 的更改才会生效，对 `Request` 对象不生效。 |
| `response` | `Response` 对象，解析后的响应体位于 `response._data`。在 `onResponse` 和 `onResponseError` 中设置。 |
| `error` | 导致请求失败的错误。在 `onRequestError` 中设置。 |

```ts [app/utils/api.ts]
export const api = $fetch.create({
  baseURL: 'https://api.example.com',
  onRequest ({ options }) {
    options.headers.set('x-request-id', crypto.randomUUID())
    options.query = { ...options.query, locale: 'en' }
  },
  onRequestError ({ request, error }) {
    console.error('Request failed', request, error)
  },
  onResponse ({ response }) {
    console.log('Received', response.status, response._data)
  },
  onResponseError ({ request, response }) {
    console.warn(`${request} responded with ${response.status}`)
  },
})
```

如果拦截器抛出错误，请求会以该错误被拒绝。

## 处理错误

请求失败且未收到响应，或响应状态码为 `4xx` 或 `5xx`（除非设置了 `ignoreResponseError`）时，`$fetch` 会以 `FetchError` 拒绝请求。所有重试执行完毕后才会抛出错误。

如果无法解析响应体，例如 `content-type` 为 JSON 但内容不是有效的 JSON，`$fetch` 会改为以解析错误（例如 `SyntaxError`）拒绝请求。此类错误不会触发重试，也不会调用 `onResponse` 和 `onResponseError`。

| 属性 | 说明 |
| ----------------------------- | ----------------------------------------------------------------------------------- |
| `message` | 方法、URL 和状态，例如 `[GET] "/api/todos/1": 404 Not Found`。 |
| `status` / `statusCode` | 响应状态码（如果有响应）。 |
| `statusText` / `statusMessage` | 响应状态文本（如果有响应）。 |
| `data` | 解析后的响应体，例如[服务端路由抛出的错误](/docs/api/server/errors)的 JSON 响应体。 |
| `request`、`options`、`response` | 请求、解析后的选项和 `Response`，与拦截器上下文中相同。 |
| `cause` | 请求失败且未收到响应时的底层错误。 |

```vue [app/pages/todo.vue]
<script setup lang="ts">
async function remove (id: number) {
  try {
    await $fetch(`/api/todos/${id}`, { method: 'DELETE' })
  } catch (error: any) {
    if (error.status === 404) {
      return
    }
    throw error
  }
}
</script>
```

## `$fetch.raw`

`$fetch.raw` 接受与 `$fetch` 相同的参数，但会解析为 `Response` 本身，解析后的响应体位于 `response._data`。可以用它读取响应头或状态码。

```ts [app/utils/list-todos.ts]
export async function listTodos () {
  const response = await $fetch.raw('/api/todos')

  return {
    todos: response._data,
    total: Number(response.headers.get('x-total-count')),
  }
}
```

## `$fetch.create`

`$fetch.create(defaults)` 返回带默认选项的新 `$fetch`。调用时传入的标头和查询参数会在默认值基础上逐键合并。调用时设置的其他任何选项（包括拦截器）都会替换默认值。

从 `$fetch` 创建的实例会保留服务端路由的类型信息，并根据实例的 `baseURL` 解析路由。在此设置 `baseURL` 也会对所有调用禁用 [`app.baseURL` 前缀](#base-url)，因此如果应用部署在子路径上，请在其中包含应用的基础路径。

```ts [app/plugins/api.ts]
export default defineNuxtPlugin(() => {
  return {
    provide: {
      api: $fetch.create({
        headers: { 'x-client': 'app' },
        timeout: 10_000,
      }),
    },
  }
})
```

然后在需要的位置调用 `useNuxtApp().$api('/api/todos')`。

::read-more{to="/docs/guide/recipes/custom-usefetch"}
进一步了解如何为外部 API 创建自定义请求函数。
::

## 类型化请求

`$fetch` 根据你的服务器提供的路由确定类型，因此响应的类型由响应请求的处理程序决定，而调用时则会强制检查处理程序校验的请求体、查询参数或标头。在运行时构造的路径、绝对 URL 或 `Request` 对象都会解析为 `unknown`。显式指定响应类型（`$fetch<Todo[]>(url)`）会覆盖 Nuxt 解析出的类型。

默认情况下，[`experimental.strictRouteTypes`](/docs/guide/going-further/experimental-features#strictroutetypes) 为 `false`，因此 `$fetch` 接受没有任何路由响应的路径或方法，并解析为 `unknown`。启用此选项（`true` 或 `'isomorphic'`）后，只要 Nuxt 能推断出路径和方法，就会在此类情况下产生类型错误。显式指定响应类型（例如 `$fetch<Todo[]>(...)`）会关闭路径推断，因此即使路由未注册，调用也仍会被接受。

::read-more{to="/docs/getting-started/data-fetching#typed-routes"}
进一步了解类型化路由，包括如何声明 Nuxt 无法识别的路由，以及如何拒绝没有路由响应的路径。
::

## 传递头和 Cookie

在浏览器中，`$fetch` 会将 `cookie` 等用户标头直接发送给 API。

服务端渲染期间，`$fetch` 不会包含用户浏览器中的 Cookie，也不会转发 fetch 响应中的 Cookie。这是为了防范服务端请求伪造（SSRF）和身份验证误用等安全风险。

::code-group

```vue [app/pages/index.vue]
<script setup lang="ts">
// This will NOT forward headers or cookies during SSR
const { data } = await useAsyncData(() => $fetch('/api/cookies'))
</script>
```

```ts [server/api/cookies.ts]
import { defineHandler, getCookie } from 'nuxt/server'

export default defineHandler((event) => {
  const foo = getCookie(event, 'foo')
  // ... Do something with the cookie
})
```
::

如果你需要在服务器上转发头部和 cookies，你必须手动传递它们：

```vue [app/pages/index.vue]
<script setup lang="ts">
// This will forward the user's headers and cookies to `/api/cookies`
const requestFetch = useRequestFetch()
const { data } = await useAsyncData(() => requestFetch('/api/cookies'))
</script>
```

在服务端，[`useFetch`](/docs/api/composables/use-fetch) 默认使用 [`useRequestFetch`](/docs/api/composables/use-request-fetch)。当请求 URL 为以 `/` 开头的字符串时，它会转发传入的标头和 Cookie（不包括 `host` 等不应转发的标头）。
