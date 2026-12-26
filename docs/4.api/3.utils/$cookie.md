---
title: "$cookie"
description: "以命令式方式在服务端和客户端读写 Cookie，无需创建响应式 ref。"
minimalVersion: "5.0"
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/cookie.ts
    size: xs
---

## 用法

使用 `$cookie` 读取、写入、移除或监听 Cookie，省去响应式 `useCookie` ref 的开销。

::note
在服务端，`$cookie` 需要 [Nuxt 上下文](/docs/guide/going-further/nuxt-app#the-nuxt-context)。写入操作（`$cookie.set()` / `$cookie.remove()`）必须在发送响应头之前完成（例如启用 [`ssrStreaming`](/docs/guide/going-further/experimental-features#ssrstreaming) 时应在页面外壳发出前完成）。在客户端，你可以在任意位置调用它。
::

```ts twoslash
import { $cookie } from '#app'
import type { CookieOptions } from '#app'

const opts: CookieOptions = {}
// ---cut---
$cookie.get('session', opts)
$cookie.getAll(opts)
$cookie.has('session')
$cookie.set('session', 'value', opts)
$cookie.remove('session', opts)
const stop = $cookie.onChange('session', (newValue) => {
  console.log(newValue)
}, opts)
```

## 方法

| 方法 | 说明 |
|--------|-------------|
| `get(name, opts?)` | 读取并解码 Cookie。如果不存在，则返回 `undefined`。提供了 `default` 选项时，如果 Cookie 不存在或解码结果为 `null` 或 `undefined`，就返回该值。`default` 应在每次调用时返回新对象或数组。返回值不会被克隆，因此在服务端，共享对象会将一次请求的更改带入下一次请求。 |
| `getAll(opts?)` | 读取并解码当前请求（服务端）或文档（客户端）可见的所有 Cookie。返回的对象没有原型，因此无法在其上使用 `hasOwnProperty` 或 `toString` 等方法。 |
| `has(name)` | 如果 Cookie 存储中存在名为 `name` 的 Cookie，则返回 `true`。 |
| `set(name, value, opts?)` | 立即编码并写入 Cookie。传入 `null` 或 `undefined` 会将其移除。 |
| `remove(name, opts?)` | 移除 Cookie。请传入与设置 Cookie 时相同的 `path` 和 `domain`。 |
| `onChange(name, callback, opts?)` | 每当 Cookie 发生变化时（包括在其他标签页中），就会以解码后的值（删除时为 `undefined`）调用 `callback`。返回一个用于停止监听的函数，并在作用域销毁或 `opts.signal` 中止时自动清理。不应用 `default` 选项。在服务端不执行任何操作。 |
| `create(defaults?)` | 创建新的 `$cookie` 实例。`defaults` 会与调用此方法的实例的选项合并。 |

`$cookie.options` 包含实例的默认选项。不要修改它：请使用 [`$cookie.create()`](#cookie-factory) 创建带有其他选项的实例。

::note
`onChange` 使用 [CookieStore API](/docs/guide/going-further/experimental-features#cookiestore)。在不支持该 API 的浏览器中，或禁用了 `experimental.cookieStore` 时，通知会回退到 `BroadcastChannel`：只有通过 `$cookie` 或 `useCookie` 进行的更改，或通过 [`refreshCookie`](/docs/api/utils/refresh-cookie) 报告的更改，才会触发回调。如果 `BroadcastChannel` 不可用或无法创建通道（例如在 iframe 中），就不会注册监听器，这些写入操作也无法通知回调。
::

## `$cookie` 工厂 {#cookie-factory}

创建一个使用共享选项的实例，例如指定 `serializer`（`'string'` 或 `'json'`）或自定义 `encode` 和 `decode` 函数：

```ts twoslash
import { $cookie } from '#app'
import type { CookieOptions } from '#app'

const opts: CookieOptions = {}
// ---cut---
const $myCookie = $cookie.create(opts)
const $jsonCookie = $cookie.create({ serializer: 'json' })
```

## 示例

在路由中间件中使用 `$cookie.has()`，无需通过 `useCookie()` 创建响应式 ref：

```ts twoslash [app/middleware/auth.global.ts]
import { $cookie, defineNuxtRouteMiddleware, navigateTo } from '#app'

// ---cut---
export default defineNuxtRouteMiddleware((to) => {
  if (to.path.startsWith('/dashboard') && !$cookie.has('session')) {
    return navigateTo('/login')
  }
})
```

使用 `$cookie` 选项向 [`useCookie()`](/docs/api/composables/use-cookie) 传入实例，即可通过它读写 ref。该实例的选项会成为 ref 的默认选项：

```ts twoslash [app/composables/useTheme.ts]
import { $cookie, useCookie } from '#app'

// ---cut---
export const $preferences = $cookie.create({
  maxAge: 60 * 60 * 24 * 365,
  sameSite: 'lax',
})

export const useTheme = () => useCookie('theme', { $cookie: $preferences, default: () => 'light' })
```
