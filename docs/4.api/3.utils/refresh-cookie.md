---
title: "refreshCookie"
description: "当 cookie 已更改时，手动刷新 useCookie 的值"
minimalVersion: "3.10"
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/cookie.ts
    size: xs
---

::important
此工具自 [Nuxt v3.10](/blog/v3-10) 起可用。
::

## 目的

`refreshCookie` 函数用于刷新由 `useCookie` 返回的 cookie 值。

当我们知道浏览器中已设置新的 cookie 值时，这对于更新 `useCookie` 的 ref 很有用。

::tip
:badge[v5.0]{color="info" size="xs" class="align-middle"} 使用 `$cookie.set()` 或 `$cookie.remove()` 修改当前文档可见的 Cookie 时，会同时更新已有的 `useCookie` ref，因此只有在 Nuxt 之外修改了 Cookie（例如通过 `Set-Cookie` 响应头）时才需要使用 `refreshCookie`。`$cookie.get()` 可以直接读取当前 Cookie 值，无需刷新。
::

## 用法

```vue [app/app.vue]
<script setup lang="ts">
const tokenCookie = useCookie('token')

const login = async (username, password) => {
  const token = await $fetch('/api/token', { /** ... */ }) // 在响应中设置 `token` cookie
  refreshCookie('token')
}

const loggedIn = computed(() => !!tokenCookie.value)
</script>
```

::note{to="/docs/guide/going-further/experimental-features#cookiestore"}
自 [Nuxt v3.12.0](https://github.com/nuxt/nuxt/releases/tag/v3.12.0) 起，实验性的 `cookieStore` 选项默认启用。当浏览器中的 cookie 发生变化时，它会自动刷新 `useCookie` 的值。
::

## 类型

```ts [Signature]
export function refreshCookie (name: string): void
```
