---
title: "useRouter"
description: "useRouter 组合函数返回路由实例。"
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/router.ts
    size: xs
---

```vue [app/pages/index.vue]
<script setup lang="ts">
const router = useRouter()
</script>
```

如果你只需要在模板内使用路由实例，可以使用 `$router`：

```vue [app/pages/index.vue]
<template>
  <button @click="$router.back()">
    返回
  </button>
</template>
```

如果你有一个 `app/pages/` 目录，`useRouter` 的行为与 `vue-router` 提供的完全相同。

::read-more{icon="i-simple-icons-vuedotjs" to="https://router.vuejs.org/api/interfaces/router#Properties-currentRoute-" target="_blank"}
阅读 `vue-router` 关于 `Router` 接口的文档。
::

## 基础操作

- [`addRoute()`](https://router.vuejs.org/api/interfaces/router#addRoute-): 向路由实例添加一个新路由。可以提供 `parentName` 将新路由添加为已有路由的子路由。
- [`removeRoute()`](https://router.vuejs.org/api/interfaces/router#removeRoute-): 通过路由名称移除一个已存在的路由。
- [`getRoutes()`](https://router.vuejs.org/api/interfaces/router#getRoutes-): 获取所有路由记录的完整列表。
- [`hasRoute()`](https://router.vuejs.org/api/interfaces/router#hasRoute-): 检查是否存在指定名称的路由。
- [`resolve()`](https://router.vuejs.org/api/interfaces/router#resolve-): 返回一个规范化后的路由定位对象，同时包含了 `href` 属性，`href` 会包含任何已有的基础路径。

```ts [Example]
const router = useRouter()

router.getRoutes()
router.hasRoute('index')
router.resolve({ name: 'index' })
```

::note
应用的路由表在构建时固定，因此 `addRoute()` 和 `removeRoute()` 会抛出错误。请改用 [`pages:extend`](/docs/api/advanced/hooks#nuxt-hooks-build-time) 钩子添加路由，或禁用 [`experimental.staticRoutes`](/docs/guide/going-further/experimental-features#staticroutes) 以便在运行时更改路由表。建议优先使用 `pages:extend`：在运行时更改路由表依赖 Vue Router 5。
::

## 基于 History API 的操作

- [`back()`](https://router.vuejs.org/api/interfaces/router#back-): 如果可以，则返回上一条历史记录，效果与 `router.go(-1)` 相同。
- [`forward()`](https://router.vuejs.org/api/interfaces/router#forward-): 如果可以，则前进到下一条历史记录，效果与 `router.go(1)` 相同。
- [`go()`](https://router.vuejs.org/api/interfaces/router#go-): 在历史记录中前进或后退，不受 `router.back()` 和 `router.forward()` 所施加的层级限制。
- [`push()`](https://router.vuejs.org/api/interfaces/router#push-): 通过向历史记录栈中推入一条记录，以编程方式导航到新的 URL。**建议改用 [`navigateTo`](/docs/api/utils/navigate-to)。**
- [`replace()`](https://router.vuejs.org/api/interfaces/router#replace-): 通过替换路由历史记录栈中的当前记录，以编程方式导航到新的 URL。**建议改用 [`navigateTo`](/docs/api/utils/navigate-to)。**

```ts [示例]
const router = useRouter()

router.back()
router.forward()
router.go(3)
router.push({ path: '/home' })
router.replace({ hash: '#bio' })
```

::read-more{icon="i-simple-icons-mdnwebdocs" to="https://developer.mozilla.org/en-US/docs/Web/API/History" target="_blank"}
了解更多浏览器 History API。
::

## 导航守卫

`useRouter` 组合函数提供了 `afterEach`、`beforeEach` 和 `beforeResolve` 辅助方法，作为导航守卫。

但是，Nuxt 还有一个 **路由中间件（route middleware）** 的概念，它简化了导航守卫的实现并提供更好的开发体验。

:read-more{to="/docs/directory-structure/app/middleware"}

## Promise 和错误处理

- [`isReady()`](https://router.vuejs.org/api/interfaces/router#isReady-): 返回一个 Promise，当路由完成初始导航后该 Promise 会被 resolve。
- [`onError`](https://router.vuejs.org/api/interfaces/router#onError-): 注册一个错误处理器，每当导航过程中发生未捕获错误时调用。

:read-more{icon="i-simple-icons-vuedotjs" to="https://router.vuejs.org/api/interfaces/router#Methods-" title="Vue Router 文档" target="_blank"}

## 通用路由实例

如果你没有 `app/pages/` 文件夹，那么 [`useRouter`](/docs/api/composables/use-router) 会返回一个带有类似辅助方法的通用路由实例，但请注意，并非所有功能都受支持，或者其行为可能与 `vue-router` 不完全相同。
