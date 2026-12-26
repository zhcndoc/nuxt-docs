---
navigation.title: '安全'
title: 安全与内容安全策略
description: 使用 nonce 和哈希，让 Nuxt 应用发送严格的内容安全策略（CSP）。
---

[内容安全策略](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)会告知浏览器页面可以加载哪些脚本、样式和其他资源。Nuxt 可以发送一份仅允许其自身渲染的内联脚本和样式的策略，避免注入页面的标记执行代码。

## 启用 CSP

CSP 默认关闭。请在 `nuxt.config.ts` 中启用：

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  csp: true,
})
```

随后，Nuxt 会发送包含以下指令的策略：

- `default-src 'self'`
- `base-uri 'none'`
- `object-src 'none'`
- `frame-ancestors 'none'`
- `script-src 'strict-dynamic'`
- `style-src 'self'`
- `style-src-attr 'unsafe-inline'`
- `img-src 'self' data:`
- `font-src 'self' data:`

如果在构建时设置了 [`app.cdnURL`](/docs/api/nuxt-config#cdnurl)，也会允许其来源。如果仅在运行时通过 `NUXT_APP_CDN_URL` 设置来源，则必须将其添加到 `directives` 中。

## Nonce 和哈希

允许内联脚本和样式的方式取决于页面的提供方式：

| 页面 | 允许方式 | 发送形式 |
| --- | --- | --- |
| 为每个请求渲染，包括流式渲染 | 每次请求使用新的 nonce | 响应头 |
| 已缓存（`cache`、`swr` 或 `isr` 路由规则，或 `Cache-Control: s-maxage=600` 等标头） | 哈希 | 响应头 |
| 预渲染页面，或使用 `@nuxt/vite-server` 构建的静态 SPA | 哈希 | `<meta>` 标签 |

通过 [`useHead`](/docs/api/composables/use-head) 添加的标签会自动包含在内。渲染后的 `<body>` 中的脚本不会自动包含在内，因此注入的 `<script>` 会被阻止。

对于使用哈希的页面：

- `'strict-dynamic'` 会被替换为 `'self'`，因为浏览器不会将其信任范围扩展到模块的静态导入。请将第三方脚本的来源添加到 `script-src`。系统会省略为旧版浏览器准备、允许任意脚本的后备值，例如 `https:`。
- 在浏览器中导航后添加的内联脚本会被阻止。请改用 `src` 加载它们。
- 在服务端渲染的页面上，通过 `render:html` 钩子添加的内联脚本和样式会被阻止，因为该钩子在哈希计算完毕后才运行。请改用 `useHead` 添加，或在模块中通过 [`setGlobalHead`](/docs/api/kit/head#setglobalhead) 添加。在使用 `@nuxt/vite-server` 构建的静态 SPA 中，它们会纳入哈希计算。
- 导航后添加的内联样式会作为构造样式表应用，这类样式表不支持 `@import`。它们始终在通过 `<link>` 加载的样式表之后生效，即使该样式表在 head 中的位置更靠后也是如此。如果 `style-src-elem`（未设置时则看 `style-src`）为 `'none'` 或允许 `'unsafe-inline'`，就不会发生这种情况。启用 `reportOnly` 时也不会这样处理，而会报告这些样式。以这种方式应用的样式包括远程组件岛的样式，在 `csp.directives` 中将该指令设为 `'none'` 可以禁止这些样式，仅靠响应头无法做到这一点。
- `frame-ancestors`、`report-uri` 和 `sandbox` 不会写入 `<meta>` 标签，因为该标签不支持它们。请在托管平台上通过响应头设置。

::warning
Nuxt 无法检测到因 CDN 自身配置而缓存 HTML 的情况，也无法检测页面渲染后设置的缓存标头或由流式页面设置的缓存标头。这些情况下请将 `csp.nonce` 设为 `false`，确保 nonce 不会重复使用。
::

## 更改指令

`csp.directives` 中的每个键都会替换对应指令的默认值。请传入来源列表；对于不带值的指令，传入 `true`；要移除指令，则传入 `false`：

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  csp: {
    directives: {
      'img-src': ['\'self\'', 'data:', 'https://images.example.com'],
      'connect-src': ['\'self\'', 'https://api.example.com'],
      'upgrade-insecure-requests': true,
    },
  },
})
```

在开发环境中，除非开发服务器使用 HTTPS，否则会省略 `upgrade-insecure-requests`。

## 更改某条路由的策略

要替换某条路由的策略，请使用路由规则设置响应头：

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  csp: true,
  routeRules: {
    '/embed/**': {
      headers: { 'content-security-policy': 'frame-ancestors https://partner.example.com' },
    },
  },
})
```

要更改策略的一部分并保留其 nonce 或哈希，请在 `render:html` 钩子中编辑响应头。通过 [`addRendererPlugin`](/docs/api/kit/server#addrendererplugin) 从模块中注册该钩子：

```ts [modules/embed/runtime/renderer.ts]
import type { RendererPlugin } from 'nuxt/server'

export default (({ hooks }) => {
  hooks.hook('render:html', (_html, { event }) => {
    const policy = event.res.headers.get('content-security-policy')
    if (policy && event.url.pathname.startsWith('/embed/')) {
      event.res.headers.set('content-security-policy', policy.replace('frame-ancestors \'none\'', 'frame-ancestors https://partner.example.com'))
    }
  })
}) satisfies RendererPlugin
```

::note
两种方式都不会更改预渲染页面的 `<meta>` 标签。浏览器会同时执行该标签和响应头中的策略，因此响应头只能让此页面的策略更加严格。
::

## 测试策略

设置 `reportOnly` 可以只报告违规情况，不阻止任何内容：

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  csp: {
    reportOnly: true,
    directives: {
      'report-uri': ['/api/csp-report'],
    },
  },
})
```

浏览器不支持在 `<meta>` 标签中使用此模式，因此启用后，预渲染页面将没有策略。

要使用 `report-to`，请在该指令中指定一个端点名称，并通过 `reporting-endpoints` 标头定义该端点：

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  csp: {
    directives: {
      'report-to': ['csp'],
    },
  },
  routeRules: {
    '/**': { headers: { 'reporting-endpoints': 'csp="https://reports.example.com/csp"' } },
  },
})
```

## 读取 nonce

使用 [`useCspNonce`](/docs/api/composables/use-csp-nonce) 将 nonce 提供给会自行创建标签的第三方库：

```vue [app/pages/index.vue]
<script setup lang="ts">
const nonce = useCspNonce()
</script>
```

在使用哈希的页面上，它的值为 `undefined`。

## 从模块添加来源

模块可以将所需的来源添加到解析后的选项中：

```ts [modules/images.ts]
import { defineNuxtModule } from '@nuxt/kit'

export default defineNuxtModule({
  setup (_options, nuxt) {
    const sources = nuxt.options.csp && nuxt.options.csp.directives['img-src']
    if (Array.isArray(sources) && !sources.includes('\'none\'')) {
      sources.push('https://images.example.com')
    }
  },
})
```
