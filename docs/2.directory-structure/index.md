---
title: 'Nuxt 目录结构'
description: '了解 Nuxt 应用程序的目录结构及其使用方法。'
navigation: false
---

Nuxt 应用程序具有特定的目录结构，用于组织代码。该结构设计为易于理解且使用方式统一。

## 根目录

Nuxt 应用程序的根目录是包含 `nuxt.config.ts` 文件的目录。此文件用于配置 Nuxt 应用程序。

## 应用目录

`app/` 目录是 Nuxt 应用程序的主目录。它包含以下子目录：
- [`assets/`](/docs/directory-structure/app/assets)：由构建工具（Vite 或 webpack）处理的网站资源
- [`components/`](/docs/directory-structure/app/components)：应用程序的 Vue 组件
- [`composables/`](/docs/directory-structure/app/composables)：添加 Vue 组合式函数
- [`layouts/`](/docs/directory-structure/app/layouts)：包裹页面并避免在页面间重新渲染的 Vue 组件
- [`middleware/`](/docs/directory-structure/app/middleware)：在导航到特定路由之前运行代码
- [`pages/`](/docs/directory-structure/app/pages)：基于文件的路由，用于在 Web 应用程序中创建路由
- [`plugins/`](/docs/directory-structure/app/plugins)：在创建 Nuxt 应用程序时使用 Vue 插件等
- [`utils/`](/docs/directory-structure/app/utils)：添加可在组件、组合式函数和页面中使用的应用程序函数。

此目录还包含一些特定文件：
- [`app.config.ts`](/docs/directory-structure/app/app-config)：应用程序中的响应式配置
- [`app.vue`](/docs/directory-structure/app/app)：Nuxt 应用程序的根组件
- [`error.vue`](/docs/directory-structure/app/error)：Nuxt 应用程序的错误页面
- [`spa-loading-template.html`](/docs/directory-structure/app/spa-loading-template)：客户端渲染（`ssr: false`）页面初始化时显示的加载画面

## 公共目录

[`public/`](/docs/directory-structure/public) 目录包含 Nuxt 应用程序的公共文件。此目录中的文件会在根路径下提供，且不会被构建流程修改。

适用于必须保持文件名不变（例如 `robots.txt`）或内容不常变化（例如 `favicon.ico`）的文件。

## 服务器目录

[`server/`](/docs/directory-structure/server) 目录包含 Nuxt 应用的服务端代码。它包含以下子目录：
- [`api/`](/docs/directory-structure/server/api)：包含应用的 API 路由，带有 `/api` 前缀。
- [`routes/`](/docs/directory-structure/server/routes)：包含应用中不带前缀的服务端路由（例如生成的 `/sitemap.xml`）。
- [`middleware/`](/docs/directory-structure/server/middleware)：在每个到达服务端路由或页面的请求被处理前运行代码。
- [`plugins/`](/docs/directory-structure/server/plugins)：注册 Nitro 插件，在服务器启动时运行一次。
- [`utils/`](/docs/directory-structure/server/utils)：添加会在服务端代码中自动导入的函数。
- [`types/`](/docs/directory-structure/server/types)：添加会在服务端代码中自动导入的类型。
- [`tasks/`](/docs/directory-structure/server/tasks)：定义按需或定时运行的 Nitro 任务。
- [`assets/`](/docs/directory-structure/server/assets)：包含随服务器打包、服务端代码可在运行时读取的文件。

## 共享目录

[`shared/`](/docs/directory-structure/shared) 目录存放 Vue 应用和服务端共享的代码。这些代码可以在两者中使用。

## 测试目录

[`test/`](/docs/directory-structure/test) 目录是存放应用程序测试（单元测试、Nuxt 运行时测试和端到端测试）的推荐位置。有关布局和设置的详细信息，请参阅[组织测试](/docs/getting-started/testing#organizing-your-tests)。

## 内容目录

[`content/`](/docs/directory-structure/content) 目录由 [Nuxt Content](https://content.nuxt.com) 模块启用。它用于使用 Markdown 文件为应用程序创建基于文件的 CMS。

## 模块目录

[`modules/`](/docs/directory-structure/modules) 目录包含 Nuxt 应用程序的本地模块。模块用于扩展 Nuxt 应用程序的功能。

## Layers 目录

[`layers/`](/docs/directory-structure/layers) 目录可用于组织和共享可复用的代码、组件、组合式函数和配置。此目录中的 Layers 会在项目中自动注册。

## Nuxt 文件

- [`nuxt.config.ts`](/docs/directory-structure/nuxt-config) 文件是 Nuxt 应用程序的主配置文件。
- [`.nuxtrc`](/docs/directory-structure/nuxtrc) 文件是配置 Nuxt 应用程序的另一种语法（适用于全局配置）。
- [`.nuxtignore`](/docs/directory-structure/nuxtignore) 文件用于在构建阶段忽略根目录中的文件。
