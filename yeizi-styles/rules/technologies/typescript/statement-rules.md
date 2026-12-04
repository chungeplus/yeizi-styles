# TypeScript 语句规则

## 声明与赋值语句规则

### 变量定义按是否重赋值区分 `const` 和 `let`

> 不使用 `var`。不会被重新赋值的绑定使用 `const`，会被重新赋值的变量使用 `let`。

推荐写法
```typescript
const name = "Alice"

let count = 0
count += 1
```

不推荐写法
```typescript
let name = "Alice"

var count = 0
```

## 模块规则

### 模块导出统一写在文件底部

> 模块里需要对外导出的类型、常量、配置、函数、类和错误定义，先写声明或定义，再在文件底部统一导出。不在声明时直接写 `export`。

> 解析源码的检查脚本不能写死 `export` 关键字 —— 声明处已经没有这个关键字了，正则要认两种写法（`(?:export\s+)?const`）。把源码风格改动变成检查脚本报错，是自己给自己使绊子。

推荐写法
```typescript
const Status = {
  IDLE: "idle",
  BUSY: "busy",
} as const

type Status = typeof Status[keyof typeof Status]

interface Item {
  value: string
}

function buildItem(content: string): Item {
  return { value: content }
}

export { Status, buildItem }
export type { Status, Item }
```

不推荐写法
```typescript
export const Status = {
  IDLE: "idle",
  BUSY: "busy",
} as const

export type Status = typeof Status[keyof typeof Status]

export interface Item {
  value: string
}

export function buildItem(content: string): Item {
  return { value: content }
}
```

### 导入导出使用具名形式

> 导入和导出使用具名形式，按名字写 `import { ... }` / `import type { ... }` / `export { ... }` / `export type { ... }` 语句。

推荐写法
```typescript
import { buildItem } from "./builder"
import type { Item } from "./types"

export { buildItem } from "./builder"
export type { Item } from "./types"
```

不推荐写法
```typescript
import buildItem from "./builder"
import * as builder from "./builder"
```

### 禁止使用 `{ default as xxx }` 导入默认导出

> 导入默认导出时，直接使用 `import xxx from "..."` 形式，不写成 `import { default as xxx } from "..."`。

推荐写法
```typescript
import item from "./item"
import value from "./value"
import mode from "./mode"
```

不推荐写法
```typescript
import { default as item } from "./item"
import { default as value } from "./value"
import { default as mode } from "./mode"
```

不推荐写法
```typescript
import * as item from "./item"
export * from "./item"
```

### 类型导入导出使用 `type` 形式

> 只用作类型的导入和导出，使用 `import type` / `export type` 形式。同一条语句里同时有类型和值时，拆成 `import type` 与普通 `import`、`export type` 与普通 `export` 分别书写，不把类型和值混在一条普通 `import` / `export` 里。

推荐写法
```typescript
import { buildItem } from "./builder"
import type { Item, Mode } from "./types"
```

不推荐写法
```typescript
import { buildItem, Item, Mode } from "./builder"
```

### 目录桶文件职责

> 目录的桶文件严格限定为"桶导出"角色，且使用具名再导出，逐个列出对外暴露的符号：值用 `export { ... } from "..."`，类型用 `export type { ... } from "..."`。不使用 `export *` 通配再导出，让桶文件本身就能看清对外导出了哪些名字。

推荐写法
```typescript
export { Builder } from "./builder"
export type { Source } from "./source"
```

不推荐写法
```typescript
export * from "./builder"
export * from "./source"
```

## 条件语句规则

### 单行语句也加大括号

> 单行语句体同样写大括号：`if (x) return;` 写成 `if (x) { return; }`。`else` 另起一行，不写 `} else {` 挤在一行（stroustrup）。
> 理由：风格统一；大括号让后续补语句不用改结构，也不让读者判断「这一行到底属于 if 还是下一句」。

### 判断不写 `=== true/false`

> 条件判断直接使用已有的布尔值，不重复写成 `=== true` 或 `=== false`。

推荐写法
```typescript
if (isReady) {
  runTask()
}

if (!isEnabled) {
  return
}
```

不推荐写法
```typescript
if (isReady === true) {
  runTask()
}

if (isEnabled === false) {
  return
}
```

### 禁止使用三目运算符

> 条件分支统一使用 `if` 处理，避免三目运算符带来的长行、嵌套和可读性下降问题。

推荐写法
```typescript
if (isEnabled) {
  return "enabled"
}

return "disabled"
```

不推荐写法
```typescript
return isEnabled ? "enabled" : "disabled"
```

### 禁用 `switch`

> 多分支判断统一不使用 `switch`。

推荐写法
```typescript
if (mode === "a") {
  return "a"
}

if (mode === "b") {
  return "b"
}

return "c"
```

不推荐写法
```typescript
switch (mode) {
  case "a":
    return "a"
  case "b":
    return "b"
  default:
    return "c"
}
```

## 循环语句规则

### 禁用关键字循环

> 同步遍历、筛选、查找、转换和聚合统一使用数组循环方法，不使用 `for...in`、`for`、`while`、`do...while`。只有串行异步循环例外，使用 `for...of` 配合 `await`。这是项目代码风格约束，不因局部场景顺手改回关键字循环。

推荐写法
```typescript
const enabledList = list.filter((item) => item.isEnabled)

const nameList = list.map((item) => item.name)

const hasTag = list.some((item) => item.tag === "a")
```

不推荐写法
```typescript
for (const item of list) {
  console.log(item.name)
}

for (let index = 0; index < list.length; index += 1) {
  console.log(list[index].name)
}
```

### 其他可遍历内容先转数组再处理

> 普通对象和其他可遍历内容先转成数组，再按数组循环方法处理。普通对象使用 `Object.keys()`、`Object.values()`、`Object.entries()` 取出数组结果。`Map`、`Set`、`String` 等其他可遍历内容使用 `Array.from()` 转成数组。

推荐写法
```typescript
const enabledList = Object.values(itemMap)
  .filter((item) => item.isEnabled)
  .map((item) => item.name)

const enabledEntryList = Object.entries(valueMap)
  .filter(([, value]) => value.length > 0)

const valueList = Array.from(valueSet)
  .map((value) => value.trim())
  .filter((value) => value.length > 0)

const letterList = Array.from(text)
  .filter((letter) => letter !== " ")
```

不推荐写法
```typescript
for (const itemId in itemMap) {
  if (itemMap[itemId].isEnabled) {
    console.log(itemMap[itemId].name)
  }
}

for (const value of valueSet) {
  console.log(value)
}
```

## 异步循环规则

### 串行异步循环使用 `for...of` 配合 `await`

> 需要逐项等待上一项异步完成再处理下一项时，使用 `for...of` 配合 `await`。这是"禁用关键字循环"规则的唯一例外。

推荐写法
```typescript
for (const item of list) {
  await process(item)
}
```

不推荐写法
```typescript
list.forEach(async (item) => {
  await process(item)
})
```

### 并发异步使用 `Promise.all` 配合数组方法

> 多项异步之间互不依赖、可以同时开始时，使用 `Promise.all` 配合数组方法并发处理。各项异步在数组方法回调里创建，由 `Promise.all` 统一等待结果。

推荐写法
```typescript
const resultList = await Promise.all(
  idList.map((id) => loadItem(id)),
)
```

不推荐写法
```typescript
const resultList = []
for (const id of idList) {
  resultList.push(await loadItem(id))
}
```