---
title: server
head.title: 'server/'
description: server/ 目录用于为应用注册 API 路由、服务端路由、中间件和其他服务端代码。
navigation.title: 概览
navigation.icon: i-vscode-icons-folder-type-server
---

Nuxt 扫描 `server/` 目录，注册应用的服务端路由、中间件和其他服务端代码，并在开发期间于这些文件发生更改时重新加载它们。

```bash [Directory Structure]
-| server/
---| api/
-----| hello.ts      # /api/hello
---| routes/
-----| bonjour.ts    # /bonjour
---| middleware/
-----| log.ts        # log all requests
---| plugins/
-----| setup.ts      # runs when the server starts
---| utils/
-----| format.ts     # auto-imported in server code
---| types/
-----| todo.ts       # auto-imported types for server code
---| tasks/
-----| db/
-------| seed.ts     # the `db:seed` task
---| assets/
-----| data.json     # bundled with the server, read at runtime
```

```ts twoslash [server/api/hello.ts]
import { defineHandler } from 'nuxt/server'

export default defineHandler((event) => {
  return {
    hello: 'world',
  }
})
```

现在，你可以在页面和组件中调用此 API，服务端和浏览器中都可以：

```vue [app/pages/index.vue]
<script setup lang="ts">
const { data } = await useFetch('/api/hello')
</script>

<template>
  <pre>{{ data }}</pre>
</template>
```

::read-more{to="/docs/guide/going-further/server-imports"}
`nuxt/server` 是导入服务端工具的统一入口。它不与特定版本的 h3 或 Nitro 绑定。
::

## 服务端构建器

基于 Nitro 的服务端构建器负责处理 `server/` 目录，包括 `@nuxt/nitro-server`（默认使用，运行 Nitro v3）和 `@nuxt/nitropack-server`（Nitro v2）。该目录中的某些功能仅在 Nitro 上可用，例如[服务端插件](/docs/directory-structure/server/plugins)、[任务](/docs/directory-structure/server/tasks)和[服务端资源](/docs/directory-structure/server/assets)，这些功能都带有相应标记。

实验性的 `@nuxt/vite-server` 构建器不处理 `server/` 目录，项目中存在该目录时会发出警告。

:read-more{to="/docs/guide/going-further/builders#serving-server-handlers"}

## Vue 应用与服务端代码

::important
不要在服务端路由或工具函数中导入 Vue 应用代码（组件、组合式函数或其他仅在应用中可用的工具），也不要在 Vue 应用中导入仅在服务端可用的代码。
::

Vue 应用和服务端会分别打包，并在不同的上下文中运行。两者都需要的代码应放在 [`shared/`](/docs/directory-structure/shared) 目录中。

:read-more{to="/docs/directory-structure/shared#vue-app-and-server-code" title="Vue 应用与服务端代码"}

## 服务器别名 :badge[v4.3]{color="info" size="xs" class="align-middle"}

无论导入文件位于何处，都可以使用 `#server` 别名导入 `server/` 目录内任意位置的文件。

```ts [server/api/users/[id\\]/profile.ts]
import { defineHandler, getRouterParam } from 'nuxt/server'
import { formatUser } from '#server/utils/formatUser'

export default defineHandler((event) => {
  return formatUser(getRouterParam(event, 'id'))
})
```

::note
`#server` 别名只能在 `server/` 目录内使用。在 Vue 应用中从 `#server` 导入会导致构建失败。
::

## TypeScript

服务端代码与 Vue 应用在不同的上下文中运行，拥有自己的自动导入和类型。Nuxt 会生成涵盖 `server/` 目录的 `.nuxt/tsconfig.server.json`，项目根目录的 [`tsconfig.json`](/docs/directory-structure/tsconfig) 会引用它。要更改其选项，请使用 `nuxt.config` 中的 `typescript.serverTsConfig`。

:read-more{to="/docs/guide/concepts/typescript#project-references"}

## 服务端路由

`server/api/` 中的文件注册为带 `/api` 前缀的路由，`server/routes/` 中的文件则注册为不带前缀的路由。

::card-group
  ::card{icon="i-vscode-icons-folder-type-api" title="server/api/" to="/docs/directory-structure/server/api"}
  API 路由、路由参数、HTTP 方法以及常见的请求和响应处理示例。
  ::
  ::card{icon="i-vscode-icons-folder-type-route" title="server/routes/" to="/docs/directory-structure/server/routes"}
  不带 `/api` 前缀的服务端路由，例如生成的 `/sitemap.xml`。
  ::
::

## 服务端中间件 {#server-middleware}

`server/middleware/` 中的文件在每个请求到达时运行，先于匹配的服务端路由或页面。

:read-more{to="/docs/directory-structure/server/middleware"}

## 服务端插件 {#server-plugins}

`server/plugins/` 中的文件会注册为 Nitro 插件，在服务器启动时运行一次。

:read-more{to="/docs/directory-structure/server/plugins"}

## 服务端工具函数 {#server-utilities}

`server/utils/` 中文件的导出会在服务端代码中自动导入。

:read-more{to="/docs/directory-structure/server/utils"}

## 服务端类型 {#server-types}

`server/types/` 中的文件导出的类型会在服务端代码中自动导入。

:read-more{to="/docs/directory-structure/server/types"}

## 服务端任务

`server/tasks/` 中的文件用于定义按需或定时运行的 Nitro 任务。

:read-more{to="/docs/directory-structure/server/tasks"}

## 服务端资源

`server/assets/` 中的文件随服务器一起打包，服务器可以在运行时读取它们。

:read-more{to="/docs/directory-structure/server/assets"}

## Nitro 配置

使用 Nitro 服务端构建器时，`nuxt.config` 中的 `nitro` 键可以直接配置 Nitro，包括其 KV 存储。

::read-more{to="/docs/guide/nitro"}
请在 Nitro 指南中进一步了解 Nitro 配置、Nitro 构建器和存储。
::
