---
title: 'useRequestURL'
description: '使用 useRequestURL 可组合函数获取传入的请求 URL。'
minimalVersion: "3.5"
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/url.ts
    size: xs
---

`useRequestURL` 是一个辅助函数，返回一个在服务器端和客户端均可使用的 [URL 对象](https://developer.mozilla.org/en-US/docs/Web/API/URL/URL)。

::important
使用带缓存策略的[混合渲染](/docs/guide/concepts/rendering#hybrid-rendering)时，通过 [Nitro 缓存层](https://nitro.build/docs/cache)处理缓存响应会丢弃所有传入请求的标头（这意味着 `useRequestURL` 返回的 `host` 会是 `localhost`）。

可以通过 [`cache.varies` 选项](https://nitro.build/docs/cache#options)指定在缓存和提供响应时需要考虑的标头，例如多租户环境中的 `host` 和 `x-forwarded-host`。
::

::note
如果你设置了 [`app.baseURL`](/docs/api/nuxt-config#baseurl)，服务器返回的路径将相对于它，因此 `/base/about` 会以 `/about` 的形式提供。在客户端，`useRequestURL` 会读取包含 base URL 的 `window.location`。
::

::code-group

```vue [app/pages/about.vue]
<script setup lang="ts">
const url = useRequestURL()
</script>

<template>
  <p>URL 为：{{ url }}</p>
  <p>路径为：{{ url.pathname }}</p>
</template>
```

```html [Result in development]
<p>URL 为： http://localhost:3000/about</p>
<p>路径为： /about</p>
```

::

::tip{icon="i-simple-icons-mdnwebdocs" to="https://developer.mozilla.org/en-US/docs/Web/API/URL#instance_properties" target="_blank"}
请参阅 MDN 文档中关于 URL 实例属性的说明。
::
