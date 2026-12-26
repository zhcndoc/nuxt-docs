---
title: "onPrehydrate"
description: "使用 onPrehydrate 在 Nuxt 对页面进行 hydration 之前，立即在客户端运行一个回调。"
minimalVersion: "3.12"
links:
  - label: 源码
    icon: i-simple-icons-github
    to: https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/app/composables/ssr.ts
    size: xs
---

`onPrehydrate` 在 Nuxt 即将对页面进行水合之前，在客户端运行回调。

::note
这是一项高级工具。请谨慎使用。例如，[`nuxt-time`](https://github.com/danielroe/nuxt-time/pull/251) 和 [`@nuxtjs/color-mode`](https://github.com/nuxt-modules/color-mode/blob/main/src/script.js) 会操作 DOM 来避免水合不匹配。
::

## 使用

在 Vue 组件的 setup 函数（例如 `<script setup>`）或插件中调用 `onPrehydrate`。该调用在服务端执行，并从客户端构建中移除。Nuxt 序列化回调并将其内联到 HTML，使其在**浏览器**中于水合开始前立即运行。回调可以访问 `window` 等浏览器全局变量及 DOM。

## 类型

```ts [Signature]
export function onPrehydrate (callback: (el: HTMLElement) => void): string | undefined
```

## 参数

| 参数 | 类型 | 是否必需 | 描述 |
| ---- | --- | --- | --- |
| `callback` | `(el: HTMLElement) => void` | 是 | 在 Nuxt 水合前运行的函数。Nuxt 将其转换为字符串并内联到 HTML。它不能有外部依赖，也不能引用回调之外的变量。它在 Nuxt 运行时初始化之前运行，因此不能依赖 Nuxt 或 Vue 上下文。 |

## 返回值

- 在组件的 setup 函数中调用且回调接收 `el` 参数时，会在服务端返回一个字符串（`data-prehydrate-id` 属性值）。在高级用法中，可以使用此 ID 设置或访问 `data-prehydrate-id` 属性。
- 在其他所有情况下均返回 `undefined`（在客户端、回调不接收参数时，或在组件的 setup 函数之外调用时，例如在插件中调用）。

## Example

```vue twoslash [app/app.vue]
<script setup lang="ts">
declare const window: Window
// ---cut---
onPrehydrate(() => {
  // 在浏览器中运行，就在 Nuxt 开始水合之前
  console.log(window)
})

// 访问根元素
onPrehydrate((el) => {
  console.log(el.outerHTML)
  // <div data-v-inspector="app.vue:15:3" data-prehydrate-id=":b3qlvSiBeH:"> 你好 </div>
})

// 高级：自行访问/设置 `data-prehydrate-id`
const prehydrateId = onPrehydrate((el) => {})
</script>

<template>
  <div>
    你好
  </div>
</template>
```

在构建时，Nuxt 会将回调转换为字符串并进行压缩，然后以内联 `<script>` 标签的形式将其放在服务端渲染的 HTML 中，紧邻结束标签 `</body>` 之前。对于上面的示例，渲染后的 HTML 会包含类似以下内容：

```html
<div data-prehydrate-id=":b3qlvSiBeH:"> 你好 </div>
<script>(()=>{console.log(window)})()</script>
<script>document.querySelectorAll('[data-prehydrate-id*=":b3qlvSiBeH:"]').forEach(el=>{console.log(el.outerHTML)})</script>
```

当回调接收一个 `el` 参数时，组件的根元素会被标记上一个 `data-prehydrate-id` 属性，以便内联脚本可以找到它。

还可以在插件中调用 `onPrehydrate`（不带 `el` 参数，因为没有组件根元素）：

```ts [app/plugins/prehydrate.ts]
export default defineNuxtPlugin(() => {
  onPrehydrate(() => {
    console.log(window)
  })
})
```

::read-more{to="/docs/api/composables/use-hydration"}
进一步了解如何使用 `useHydration` 在水合周期中传递状态。
::

::read-more{to="/docs/guide/best-practices/hydration"}
进一步了解水合不匹配的原因及解决方法。
::

::read-more{to="/docs/guide/concepts/nuxt-lifecycle"}
进一步了解 Nuxt 的服务端和客户端生命周期。
::
