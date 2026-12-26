---
title: 'Nitro'
description: '使用 Nitro 专属功能，并了解 Nuxt 如何为你配置 Nitro。'
navigation.title: '概览'
---

:badge[Nitro]{color="neutral" size="xs" class="align-middle"} 本节介绍的功能仅在 Nuxt 运行于 [Nitro](https://nitro.build) 上时可用，Nitro 是默认服务端构建器背后的服务端引擎。这些功能不适用于不处理 `server/` 目录的 `@nuxt/vite-server`。

## Nitro 专属功能

[`nuxt/server`](/docs/guide/going-further/server-imports) 中的工具不与 Nitro 绑定，并且服务端路由和服务端中间件在两个 Nitro 服务端构建器下都能运行。以下部分功能仅在 Nitro 上可用：

- [KV 存储](/docs/guide/nitro/storage)
- [带缓存的处理程序和函数](/docs/guide/nitro/cache)，以及与它们共享缓存的缓存路由规则
- [WebSocket](/docs/guide/nitro/websocket)
- [SQL 数据库](/docs/guide/nitro/database)
- [自定义错误处理程序](/docs/guide/nitro/error-handler)和 `error` 运行时钩子
- [路由元数据和 OpenAPI 文档生成](/docs/guide/nitro/route-meta)
- [任务](/docs/directory-structure/server/tasks)
- [服务端资源](/docs/directory-structure/server/assets)
- [服务端插件](/docs/directory-structure/server/plugins)和 Nitro 运行时钩子
- [部署预设](/docs/getting-started/deployment)
- `nitro.prerender` 中的 [Nitro 专属预渲染选项](#prerendering)，例如 `ignoreStatusCodes`

如果 `nuxt/server` 能满足你的需求，请优先使用它。从 `nitro` 和 `nitro/*` 导入，以及使用 `nitro` 键下的大多数选项，都会使你的代码依赖 Nitro，在某些情况下还会依赖特定的 Nitro 主版本：

| 服务端构建器 | Nitro | Nitro 专属功能 |
| --- | --- | --- |
| `@nuxt/nitro-server`（默认） | Nitro v3 | 如本节各页所示，从 `nitro` 和 `nitro/*` 导入 |
| `@nuxt/nitropack-server` | Nitro v2 | 从 `nitropack/runtime` 导入，使用各页注明的 Nitro v2 名称 |
| `@nuxt/vite-server`（实验性） | 无 | 不可用，因为不处理 `server/` 目录 |

::tip
如果你编写模块，请参阅[服务端兼容性](/docs/guide/modules/server-compatibility)，了解如何编写能在所有服务端构建器下运行的服务端代码。
::

## `nitro` 键

你可以使用 `nuxt.config` 中的 `nitro` 键直接设置 Nitro 选项。其类型由当前使用的服务端构建器提供：使用 `@nuxt/nitro-server` 时是 Nitro v3 选项，使用 `@nuxt/nitropack-server` 时是 Nitro v2 选项。`@nuxt/vite-server` 仅读取 `nitro.output.dir`、`nitro.static` 和 `nitro.prerender`。

::warning
这是一个高级选项。自定义配置可能会影响生产部署，因为当 Nitro 在 Nuxt 的次要语义版本中升级时，配置接口可能会发生变化。
::

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  nitro: {
    preset: 'node-server',
  },
})
```

Nuxt 会自行设置许多 Nitro 选项，详见 [Nuxt 如何配置 Nitro](#how-nuxt-configures-nitro)。其他选项请参阅 [Nitro 配置参考](https://nitro.build/config)。

模块可以在 [`nitro:config`](/docs/api/advanced/hooks#nuxt-hooks-build-time) 钩子中更改 Nitro 配置，并在 `nitro:init` 钩子中或通过 [`useNitro()`](/docs/api/kit/server) 访问 Nitro 实例。

## 选择 Nitro 主版本

Nuxt 默认使用 Nitro v3 构建。项目安装的运行时决定了所使用的服务端构建器：

| 已安装的运行时 | 服务端构建器 | Nitro 主版本 |
| --- | --- | --- |
| `nitro` | `@nuxt/nitro-server`，随 `nuxt` 分发 | Nitro v3 |
| `nitropack` | `@nuxt/nitropack-server`，需要自行安装 | Nitro v2 |
| 均未安装 | `@nuxt/nitro-server` | Nitro v3 |

如果项目、包含它的包或工作区根目录在 `package.json` 中声明了某个运行时，就视为已安装。仅作为另一个包的依赖而存在的副本不计入。两者都安装时，优先使用 `nitro`。设置 [`server.builder`](/docs/api/nuxt-config#builder-1) 可以显式选择。

:read-more{to="/docs/getting-started/upgrade#choosing-the-nitro-major" title="选择 Nitro 主版本"}

## Nitro 构建器

Nitro 构建器负责打包服务器。本节适用于 Nitro v3。在 `@nuxt/nitropack-server` 下，Nitro v2 始终使用 Rollup 打包服务器，与应用构建分开执行，并且没有 `nitro.builder` 选项。

使用 Vite 应用构建器时，Nitro v3 会作为 Vite 环境，与应用在同一次 Vite 构建中生成。此时 `nitro.builder` 会被忽略，并发出警告。

使用其他应用构建器时，Nitro 默认使用 [Rolldown](https://rolldown.rs) 打包服务器。通过 `nitro.builder`（或 `NITRO_BUILDER` 环境变量）选择其他 Nitro 构建器：`rolldown`、`rollup`、`rspack` 或 `bun`。例如，使用 [Rsbuild](https://rsbuild.rs)（已安装 `@nuxt/rsbuild-builder`）构建应用，并使用 [Rspack](https://rspack.rs) 构建服务器：

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  builder: 'rsbuild',
  nitro: {
    builder: 'rspack',
  },
})
```

如果能从应用构建器解析到 `@rspack/core`，Nitro 的 `rspack` 构建器就会使用该副本。

::warning
Nitro 的 `rspack` 和 `bun` 构建器均为实验性功能。`bun` 构建器需要使用 Bun 运行 Nitro。
::

## Nuxt 如何配置 Nitro {#how-nuxt-configures-nitro}

Nuxt 根据你的 Nuxt 配置创建 Nitro 实例。以下选项由 Nuxt 设置，因此请通过相应的 Nuxt 选项设置，无需放在 `nitro` 下。

### 运行时配置

Nitro 读取顶层 [`runtimeConfig`](/docs/guide/going-further/runtime-config)，因此服务端路由中的 `useRuntimeConfig()` 会返回与服务端渲染期间 Vue 应用相同的配置。在浏览器中，Vue 应用仅接收 `public` 和 `app`。`nitro.runtimeConfig` 已弃用：Nuxt 会将它合并到 `runtimeConfig` 中，且优先使用它的值。

运行时，带有 `NUXT_` 前缀的环境变量会覆盖运行时配置值。

### 路由规则

Nitro 读取顶层 [`routeRules`](/docs/guide/concepts/rendering#route-rules)。`nitro.routeRules` 已弃用：在此处设置的路由会替换 `routeRules` 中的同一路由。

Nuxt 会在 Nitro 读取路由规则之前准备好这些规则，包括模块在 `nitro:config` 钩子中添加的规则：

- 在 Nitro v3 上，`redirect.statusCode` 会作为 `redirect.status` 应用，并发出警告。Nitro v2 读取 `redirect.statusCode`，忽略 `redirect.status`。
- 在 Nitro v3 上，路由模式只能包含一个兜底匹配（`*`、`**` 或含 `*` 或 `+` 的具名参数，例如 `:path+`），否则构建会失败。
- 设置 [`router.options.sensitive: false`](/docs/guide/recipes/custom-routing#route-rules-with-case-insensitive-routing) 时，路由规则也会匹配路径仅大小写不同的请求。
- 启用 payload 提取时（默认开启），具有缓存、重定向、代理、标头或 CORS 规则的路由会为其 `_payload.json` URL 获得相应的规则。请参阅[缓存页面的 payload](/docs/guide/nitro/cache#payloads-of-cached-pages)。

### 预渲染 {#prerendering}

顶层 [`prerender`](/docs/getting-started/prerendering) 选项包含所有服务端构建器都会读取的选项：`routes`、`ignore` 和 `crawlLinks`。控制预渲染器如何运行的选项位于 `nitro.prerender` 中。`@nuxt/vite-server` 还会从这里读取 `concurrency`、`interval`、`failOnError` 和 `autoSubfolderIndex`，而 `ignoreUnprefixedPublicAssets` 等选项仅适用于 Nitro，`ignoreStatusCodes` 则仅适用于 Nitro v3。

`nitro.prerender.routes`、`nitro.prerender.ignore` 和 `nitro.prerender.crawlLinks` 已弃用。如果在两处同时设置 `routes` 或 `ignore`，Nuxt 会合并两个列表并发出警告。

Nuxt 更改了 Nitro 的某些默认值：`failOnError` 为 `true`，因此某条路由预渲染失败时构建也会失败（在 Nitro v3 上，如果该状态码列在 `nitro.prerender.ignoreStatusCodes` 中则除外），而 `concurrency` 为 CPU 核心数的四倍。

### 服务端自动导入

在 Nuxt 5 中，Nitro 和 h3 提供的工具不会自动导入到服务端代码中。请从 `nuxt/server` 导入它们。如果使用 Nitro 专属功能，在 Nitro v3 上从 `nitro/*` 导入，在 Nitro v2 上则从 `nitropack/runtime` 导入。要在迁移期间自动导入它们，请启用 `experimental.nitroAutoImports`。

直接位于 `server/utils/` 和 `shared/utils/` 下的文件中你自己导出的内容，以及 `server/types/` 和 `shared/types/` 中的类型，仍会在服务端代码中自动导入。将 `nitro.imports` 设为 `false` 可以关闭这一行为。

:read-more{to="/docs/getting-started/upgrade#server-auto-imports-are-now-opt-in" title="服务端自动导入现需主动启用"}

### 服务端目录和图层

Nitro 扫描 Nuxt 的 [`serverDir`](/docs/api/nuxt-config#serverdir) 选项设置的目录（默认为 `server/`），查找 API 路由、普通路由、中间件、插件和任务。Nuxt 将每个[图层](/docs/getting-started/layers)的服务端目录添加到 Nitro 的 `scanDirs` 中，因此图层也能提供服务端代码。

### Nuxt 注册的内容

Nuxt 还会注册：

- 将**页面渲染器**注册为 Nitro 的渲染器，让 Vue 应用渲染没有服务端路由处理的请求。
- **错误处理程序**，为服务端路由和服务端中间件返回 JSON 错误响应。设置 `nitro.errorHandler` 会替换它。请参阅[错误处理程序](/docs/guide/nitro/error-handler)。
- **服务端插件**，在服务器启动时将环境变量应用到运行时配置并校验配置，还会为错误响应设置 `cache-control`。在开发环境中，还有其他插件将服务端日志和错误转发给浏览器。
- **公共资源**：每个图层的 `public/` 目录，以及位于 `app.buildAssetsDir` 下的客户端构建产物，后者在生产环境中以一年的 `max-age` 对外提供。
- **KV 挂载点**：在开发和预渲染期间，`root` 和 `src` 分别以只读方式挂载项目根目录和服务端目录。预渲染期间，Nuxt 还会挂载 `internal:nuxt:prerender`，以便在预渲染页面之间缓存数据。请参阅 [KV 存储](/docs/guide/nitro/storage#mounts-nuxt-uses)。
