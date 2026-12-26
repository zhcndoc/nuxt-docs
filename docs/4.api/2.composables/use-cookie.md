---
title: 'useCookie'
description: useCookie 是一个 SSR 友好的可组合函数，用于读取和写入 cookies。
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/cookie.ts
    size: xs
---

## 用法

在页面、组件和插件中，你可以使用 `useCookie` 以一种支持 SSR 的方式读取和写入 cookies。

```ts [用法]
const cookie = useCookie(name, options)
```

::note
`useCookie` 仅在 [Nuxt 上下文](/docs/guide/going-further/nuxt-app#the-nuxt-context)中有效。
::

::tip
:badge[v5.0]{color="info" size="xs" class="align-middle"} 如果你只需读写一次 Cookie，不需要响应式 ref，例如在路由中间件、插件或事件处理程序中，请改用 `$cookie` 工具（`$cookie.get()`、`$cookie.has()`、`$cookie.set()`、`$cookie.remove()`）。
::

::important
:badge[v5.0]{color="info" size="xs" class="align-middle"} Cookie 值以 URI 编码的字符串存储，读取时也返回字符串。要存储对象、数组、数字或布尔值，请传入 `serializer: 'json'`、自定义 `encode` 和 `decode` 函数，或带有这些选项的 [`$cookie` 实例](#json-values)。
::

## 类型

```ts [Signature]
import type { Ref } from 'vue'
import type { CookieSerializeOptions } from 'cookie-es'

export interface CookieOptions<T = any> extends Omit<CookieSerializeOptions, 'encode'> {
  /**
   * @since 5.0.0
   */
  serializer?: 'string' | 'json'
  decode?: (value: string | null | undefined) => T
  encode?: (value: T) => string
  default?: () => T | Ref<T>
}

export interface UseCookieOptions<T = any> extends Omit<CookieOptions<T>, 'expires'> {
  expires?: Date | (() => Date | undefined)
  watch?: boolean | 'shallow'
  readonly?: boolean
  refresh?: boolean
  filter?(key: string): boolean
  /**
   * @since 5.0.0
   */
  $cookie?: $Cookie<any>
}

export interface CookieRef<T> extends Ref<T> {}

export function useCookie<T = string | null | undefined> (
  name: string,
  options?: UseCookieOptions<T>,
): CookieRef<T>

export interface UseCookie<D = string | null | undefined> {
  <T = D> (name: string, options?: UseCookieOptions<T>): CookieRef<T>
}

/**
 * @since 5.0.0
 */
export function createUseCookie<D = string | null | undefined> (
  defaults?: UseCookieOptions<D>,
): UseCookie<D>
```

## 参数

`name`：cookie 的名称。

`options`：用于控制 cookie 行为的选项。该对象可以包含以下属性：

大多数选项将直接传递给 [cookie](https://github.com/jshttp/cookie) 包。

| 属性          | 类型                   | 默认值                                                         | 描述                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|---------------|------------------------|----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `serializer` :badge[v5.0]{color="info" size="xs" class="align-middle"} | `'string' \| 'json'` | `'string'` | Cookie 值的编码和解码方式。`'string'` 存储经 URI 编码的字符串，`'json'` 存储经 URI 编码的 JSON。如果同时传入 `encode` 或 `decode`，它们各自仅替换序列化器中对应的部分。调用时传入的 `serializer` 会替换 `createUseCookie()` 或 `$cookie.create()` 默认选项中设置的所有 `encode` 和 `decode`。 |
| `decode` | `(value: string \| null \| undefined) => T` | `serializer` 的 `decode` | 解码 Cookie 值的自定义函数。由于 Cookie 值可用的字符集有限（且必须是简单字符串），可以使用此函数将之前编码过的 Cookie 值解码为 JavaScript 字符串或其他对象。<br/> **注意：** 不会捕获自定义 `decode` 抛出的错误；内置序列化器会回退到原始值（`'string'`）或 `undefined`（`'json'`）。 |
| `encode` | `(value: T) => string` | `serializer` 的 `encode` | 编码 Cookie 值的自定义函数。由于 Cookie 值可用的字符集有限（且必须是简单字符串），可以使用此函数将值编码为适合作为 Cookie 值的字符串。对于非原始值，请为相同的值返回相同的字符串：`useCookie` 通过比较编码结果检测变化，因此如果输出不固定（例如使用随机 IV 加密），即使 Cookie 未变也会被重写，且每个使用该 Cookie 的 SSR 响应都会发送 `Set-Cookie` 标头。 |
| `default` | `() => T \| Ref<T>` | `undefined` | 在 Cookie 不存在时返回默认值的函数。此函数也可以返回 `Ref`。因为不会克隆返回值，请在每次调用时返回一个新对象。 |
| `watch`       | `boolean \| 'shallow'` | `true`                                                         | 是否监听变化并更新 cookie。`true` 表示深度监听，`'shallow'` 表示浅层监听，即只监听顶层属性的数据变化；`false` 表示禁用。<br/> **注意：**当 cookie 发生变化时，请使用 [`refreshCookie`](/docs/api/utils/refresh-cookie) 手动刷新 `useCookie` 的值。                                                                                                                                                                                                                                                                                                                           |
| `refresh` :badge[v4.4]{color="info" size="xs" class="align-middle"} | `boolean`              | `false`                                                        | 如果为 `true`，每次显式写入时（例如，`cookie.value = cookie.value`），都会刷新 cookie 的过期时间，即使值本身没有改变。注意：过期时间不会自动刷新——你必须赋值给 `.value` 才能触发刷新。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `readonly`    | `boolean`              | `false`                                                        | 如果为 `true`，则会在服务端和客户端禁用对 cookie 的写入。组合式函数仍会返回 `default` 值，但不会将其持久化到浏览器。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `filter` | `(key: string) => boolean` | `key => key === name` | 以 Cookie 名称为参数调用此函数，决定是否读取现有的 Cookie 值。如果返回 `false`，读取时会将该 Cookie 视为不存在。写入操作不受影响。 |
| `maxAge`      | `number`               | `undefined`                                                    | cookie 的最大存续时间（秒），即 [`Max-Age` `Set-Cookie` 属性](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.2)的值。给定的数字将向下舍入为整数。默认情况下，不设置最大存续时间。                                                                                                                                                                                                                                                                                                                                                                                   |
| `expires`     | `Date \| (() => Date \| undefined)` | `undefined`                                                    | cookie 的过期日期，或返回过期日期的 getter。提供函数时，每次写入 cookie 都会调用该函数，因此重新设置值时可以刷新过期时间。返回 `undefined` 会创建一个会话 cookie。getter 应当是纯函数（没有副作用）。默认情况下，不设置过期时间。大多数客户端会将其视为“非持久性 cookie”，并在退出 Web 浏览器应用程序等情况下删除它。<br/> **注意：**[cookie 存储模型规范](https://datatracker.ietf.org/doc/html/rfc6265#section-5.3)规定，如果同时设置了 `expires` 和 `maxAge`，则以 `maxAge` 为准，但并非所有客户端都会遵循此规定，因此，如果同时设置了两者，它们应当指向同一个日期和时间！<br/>如果既未设置 `expires` 也未设置 `maxAge`，则 cookie 仅在会话期间有效，并会在用户关闭浏览器时被删除。 |
| `httpOnly`    | `boolean`              | `false`                                                        | 设置 HttpOnly 属性。<br/> **注意：**设置为 `true` 时请务必小心，因为遵循规范的客户端不允许客户端 JavaScript 通过 `document.cookie` 读取 cookie。                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `secure`      | `boolean`              | `false`                                                        | 设置 [`Secure` `Set-Cookie` 属性](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.5)。<br/>**注意：**设置为 `true` 时请务必小心，因为如果浏览器没有 HTTPS 连接，遵循规范的客户端将不会在之后向服务器发送该 cookie。这可能导致 hydration 错误。                                                                                                                                                                                                                                                                                                                |
| `partitioned` | `boolean`              | `false`                                                        | 设置 [`Partitioned` `Set-Cookie` 属性](https://datatracker.ietf.org/doc/html/draft-cutler-httpbis-partitioned-cookies#section-2.1)。<br/>**注意：**该属性尚未完全标准化，未来可能会发生变化。<br/>这也意味着，许多客户端在理解该属性之前可能会忽略它。<br/>更多信息请参阅[提案](https://github.com/privacycg/CHIPS)。                                                                                                                                                                                                            |
| `domain`      | `string`               | `undefined`                                                    | 设置 [`Domain` `Set-Cookie` 属性](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.3)。默认情况下，不设置 domain，大多数客户端会将 cookie 仅应用于当前 domain。                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `path`        | `string`               | `'/'`                                                          | 设置 [`Path` `Set-Cookie` 属性](https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.4)。默认情况下，路径被视为[“默认路径”](https://datatracker.ietf.org/doc/html/rfc6265#section-5.1.4)。                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `sameSite`    | `boolean \| string`    | `undefined`                                                    | 设置 [`SameSite` `Set-Cookie` 属性](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis-03#section-4.1.2.7)。<br/>- `true` 会将 `SameSite` 属性设置为 `Strict`，以严格强制执行同站策略。<br/>- `false` 不会设置 `SameSite` 属性。<br/>- `'lax'` 会将 `SameSite` 属性设置为 `Lax`，以宽松地强制执行同站策略。<br/>- `'none'` 会将 `SameSite` 属性设置为 `None`，用于显式跨站 cookie。<br/>- `'strict'` 会将 `SameSite` 属性设置为 `Strict`，以严格强制执行同站策略。                                                                    |
| `$cookie` :badge[v5.0](/docs/api/utils/$cookie){color="info" size="xs" class="align-middle"} | `$Cookie<any>` | `$cookie` | 设置底层使用的 [`$cookie` 实例]。该实例的选项会用作此 Cookie 的默认选项。 |

::warning
`useCookie` 直接使用 `default` 返回的值，不会克隆它。存储对象或数组时，每次调用都要返回新实例，包括其中的嵌套对象，不要返回共享常量：在服务端，修改共享对象会将一次请求的更改带到下一次请求中。

```ts
const defaults = { theme: 'light' }

// Shared across requests on the server
useCookie('settings', { serializer: 'json', default: () => defaults })

// A new object on each call
useCookie('preferences', { serializer: 'json', default: () => ({ theme: 'light' }) })
```
::

## 返回值

返回一个表示 cookie 值的 Vue `Ref<T>`。更新该 ref 将更新 cookie（除非设置了 `readonly`）。该 ref 支持 SSR，可在客户端和服务端使用。

## 示例

### 基本用法

下例创建了一个名为 `counter` 的 Cookie。如果该 Cookie 不存在，就以随机值初始化。每当更新 `counter` 变量时，Cookie 都会随之更新。`encode` 和 `decode` 选项使该值以数字形式存取。

```vue [app/app.vue]
<script setup lang="ts">
const counter = useCookie<number | null>('counter', {
  encode: value => String(value),
  decode: (value) => {
    const number = Number(value)
    return value && Number.isFinite(number) ? number : null
  },
})

counter.value ||= Math.round(Math.random() * 1000)
</script>

<template>
  <div>
    <h1>Counter: {{ counter || '-' }}</h1>
    <button @click="counter = null">
      reset
    </button>
    <button @click="counter--">
      -
    </button>
    <button @click="counter++">
      +
    </button>
  </div>
</template>
```

### JSON 值 {#json-values}

可以将 `serializer: 'json'` 直接传给 `useCookie`，使用 `createUseCookie({ serializer: 'json' })` 创建可复用的组合式函数并直接调用它，或使用 `$cookie.create({ serializer: 'json' })` 创建 `$cookie` 实例并通过 `$cookie` 选项传入。

```ts [app/utils/json-cookie.ts]
export const $jsonCookie = $cookie.create({ serializer: 'json' })
```

### 只读 Cookies

```vue [app/app.vue]
<script setup lang="ts">
const user = useCookie(
  'userInfo',
  {
    $cookie: $jsonCookie,
    default: () => ({ score: -1 }),
    watch: false,
  },
)

if (user.value) {
  // the actual `userInfo` cookie will not be updated
  user.value.score++
}
</script>

<template>
  <div>User score: {{ user?.score }}</div>
</template>
```

### 可写 Cookies

```vue [app/app.vue]
<script setup lang="ts">
const list = useCookie<number[]>(
  'list',
  {
    $cookie: $jsonCookie,
    default: () => [],
    watch: 'shallow',
  },
)

function add () {
  list.value?.push(Math.round(Math.random() * 1000))
  // list cookie won't be updated with this change
}

function save () {
  // the actual `list` cookie will be updated
  list.value &&= [...list.value]
}
</script>

<template>
  <div>
    <h1>List</h1>
    <pre>{{ list }}</pre>
    <button @click="add">
      Add
    </button>
    <button @click="save">
      Save
    </button>
  </div>
</template>
```

### 刷新 Cookies

```vue [app/app.vue]
<script setup lang="ts">
const session = useCookie(
  'session', {
    maxAge: 60 * 60, // 1 小时
    refresh: true,
    default: () => 'active',
  })

// 即使值没有改变，
// 每次设置器被调用时，
// cookie 的过期时间都会被刷新
session.value = 'active'
</script>

<template>
  <div>会话：{{ session }}</div>
</template>
```

### 使用 Getter 动态设置过期时间

当你希望 cookie 每次被写入时都拥有一个新的过期日期时，请为 `expires` 使用一个函数（例如，滑动会话或令牌）：

```vue [app/app.vue]
<script setup lang="ts">
const token = useCookie('token', {
  // 每次写入时都会重新计算——请保持这个 getter 纯净
  expires: () => new Date(Date.now() + 60 * 60 * 1000), // 1 小时后
})

// 赋予新值也会刷新 cookie 的过期时间
token.value = 'new-token'
</script>
```

### 使用 `createUseCookie` 共享默认值 {#shared-defaults-with-createusecookie}

:badge[v5.0]{color="info" size="xs" class="align-middle"} 使用 `createUseCookie` 创建带有默认选项的自定义 `useCookie` 组合式函数。调用时传入的选项会覆盖默认值。为对象或数组传入 `default` 选项时，请在每次调用时返回一个新实例，因为不会克隆该值。

::code-group

```ts [app/composables/use-preference-cookie.ts]
export const usePreferenceCookie = createUseCookie({
  maxAge: 60 * 60 * 24 * 365,
  sameSite: 'lax',
})
```

```vue [app/app.vue]
<script setup lang="ts">
const theme = usePreferenceCookie('theme', { default: () => 'light' })
</script>
```

::

默认选项仅适用于使用此组合式函数创建的 ref。如果要与 [`$cookie`](/docs/api/utils/$cookie) 调用共享选项，请使用 `$cookie.create()` 创建 `$cookie` 实例，并通过 `$cookie` 选项传入。

### API 路由中的 Cookies

可以使用 [`nuxt/server`](/docs/guide/going-further/server-imports) 中的 `getCookie` 和 `setCookie`，在服务端 API 路由中读取和设置 Cookie。

```ts [server/api/counter.ts]
import { defineEventHandler, getCookie, setCookie } from 'nuxt/server'

export default defineEventHandler((event) => {
  // Read counter cookie
  let counter = Number(getCookie(event, 'counter') || 0)

  // Increase counter cookie by 1
  setCookie(event, 'counter', String(++counter))

  // Send JSON response
  return { counter }
})
```

:link-example{to="/docs/examples/advanced/use-cookie"}
