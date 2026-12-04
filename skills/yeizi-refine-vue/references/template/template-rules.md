# Vue 模板规则

按 Vue 模板语义处理，不能当作普通 HTML 批量改写。

- `@事件`、`v-on` 和事件监听对象中绑定的回调函数统一使用 `handle` 加事件名称，例如 `click-left` 对应 `handleClickLeft`。内联调用也使用该前缀；匿名箭头函数或内联业务语句提取为命名事件入口，保留事件参数、循环或插槽变量、修饰符与执行顺序。普通业务函数由事件入口调用，例如 `@click-left="handleClickLeft"` 对应 `handleClickLeft()` 调用 `goBack()`。
- 按现有格式规范整理缩进与换行；保留文本节点、行内元素间空白、pre/textarea 等空白敏感内容。
- 局部脚本变量改名时，同步插值、指令、事件、动态属性和插槽表达式；辨别 v-for 和插槽的局部作用域，避免同名遮蔽误改。
- 保留实际渲染的节点结构、组件边界、key/ref、指令修饰符、事件参数和插槽契约。不互换 v-if/v-show，不调整 v-bind 对象与显式属性的覆盖顺序；条件分支按下方规则使用 `<template>`。
- 复杂表达式只有在能证明响应性、求值次数与时序等价时才抽取；不为了缩短模板机械增加 computed 或方法。
- 不将 uni-app 等平台标签替换成浏览器 HTML 标签；保留平台条件编译和编译器约束。

## 条件分支统一由 template 承载

- `v-if`、`v-else-if`、`v-else` 统一放在 `<template>` 上，即使分支只有一个元素或组件也使用此写法。已有条件 `<template>` 直接保留，不重复包裹。
- 普通节点上的条件指令移到包裹它的 `<template>`，原元素、组件及其余属性保留；整条条件链一起处理，保持分支相邻与判断顺序，不拆成多个独立的 `v-if`。
- `v-show` 保留在实际元素或组件上，不移到 `<template>`。条件包裹不改变文本空白、节点生命周期或事件行为。
- 含 `key`、`v-for`、`v-slot`、Transition 或 KeepAlive 的分支先核对编译语义；保持分支身份、组件 key、循环和插槽作用域及特殊组件的子节点约束，不机械移动或删除 key，不把条件提升到变量不可见的位置。按目标平台编译验证；无法证明等价时保留原实现并说明。

推荐写法（单节点也包裹）

```vue
<template v-if="isLoadFailed">
  <yj-empty tip="加载失败" />
</template>
<template v-else-if="isLoaded">
  <view class="agreement__article">{{ content }}</view>
</template>
<template v-else>
  <yj-skeleton />
</template>
```
