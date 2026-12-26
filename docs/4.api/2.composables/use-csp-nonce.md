---
title: "useCspNonce"
description: "使用 useCspNonce 读取当前请求的内容安全策略 nonce。"
minimalVersion: "5.0"
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/ssr.ts
    size: xs
---

`useCspNonce` 返回为当前 SSR 请求生成的加密安全的内容安全策略 nonce，或在客户端从 `<meta property="csp-nonce">` 中读取该值。

```ts
const nonce = useCspNonce()
```

在服务端，禁用 [`csp`](/docs/api/nuxt-config#csp) 或其 `nonce` 选项时、在预渲染页面上以及在缓存路由中（`cache`、`isr`、`swr`，或设置了 `Cache-Control: s-maxage=600` 等标头的路由规则），它会返回 `undefined`。在客户端，它返回首次加载的页面的 nonce，该值不会随导航改变。

如果页面使用 nonce，请在路由规则中设置这类标头，不要在页面中设置。否则，`useCspNonce` 在服务端会返回策略中不存在的 nonce，在客户端则返回 `undefined`。如果页面以流式方式传输，其 nonce 会保留在策略中，此时 CDN 可能会缓存它。

::note
通过 [`useHead`](/docs/api/composables/use-head) 注册的标签无需手动添加 `nonce` 属性。Nuxt 会自动为符合条件的 `<script>`、`<style>` 和 `<link>` 元素添加该属性。
::

## 类型

```ts
function useCspNonce (nuxtApp?: NuxtApp): string | undefined
```

## 示例

手动创建 DOM `<script>` 或 `<style>` 元素时，附上请求的 nonce：

```vue [app/components/DynamicWidget.vue]
<script setup lang="ts">
const nonce = useCspNonce()

onMounted(() => {
  const style = document.createElement('style')
  if (nonce) {
    style.setAttribute('nonce', nonce)
  }
  style.textContent = '.widget { color: green; }'
  document.head.appendChild(style)
})
</script>
```

:read-more{to="/docs/guide/best-practices/security"}
