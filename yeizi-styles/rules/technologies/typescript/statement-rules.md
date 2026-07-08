# TypeScript 语句规则

## 声明与赋值语句规则

### 变量定义按是否重赋值区分 `const` 和 `let`

> 不使用 `var`。不会被重新赋值的绑定使用 `const`，会被重新赋值的变量使用 `let`。

推荐写法
```typescript
const userName = "Alice"

let retryCount = 0
retryCount += 1
```

不推荐写法
```typescript
let userName = "Alice"

var retryCount = 0
```

## 模块规则

### 模块导出统一写在文件底部

> 模块里需要对外导出的类型、常量、配置、函数、类和错误定义，先写声明或定义，再在文件底部统一导出。不在声明时直接写 `export`。

推荐写法
```typescript
const ErrorCode = {
  CONFIG_MISSING: "CONFIG_MISSING",
  UNKNOWN: "UNKNOWN",
} as const

type ErrorCode = typeof ErrorCode[keyof typeof ErrorCode]

interface Config {
  value: string
}

function parseConfig(content: string): Config {
  return { value: content }
}

export { ErrorCode, parseConfig }
export type { ErrorCode, Config }
```

不推荐写法
```typescript
export const ErrorCode = {
  CONFIG_MISSING: "CONFIG_MISSING",
  UNKNOWN: "UNKNOWN",
} as const

export type ErrorCode = typeof ErrorCode[keyof typeof ErrorCode]

export interface Config {
  value: string
}

export function parseConfig(content: string): Config {
  return { value: content }
}
```

### 导入导出使用具名形式

> 导入和导出使用具名形式，按名字写 `import { ... }` / `import type { ... }` / `export { ... }` / `export type { ... }` 语句。

推荐写法
```typescript
import { parseConfig } from "./parser"
import type { Config } from "./types"

export { parseConfig } from "./parser"
export type { Config } from "./types"
```

### 禁止使用 `{ default as xxx }` 导入默认导出

> 导入默认导出时，直接使用 `import xxx from "..."` 形式，不写成 `import { default as xxx } from "..."`。

推荐写法
```typescript
import process from "node:process"
import boxen from "boxen"
import chalk from "chalk"
```

不推荐写法
```typescript
import { default as process } from "node:process"
import { default as boxen } from "boxen"
import { default as chalk } from "chalk"
```

不推荐写法
```typescript
import * as parser from "./parser"
export * from "./parser"
```

### 类型导入导出使用 `type` 形式

> 只用作类型的导入和导出，使用 `import type` / `export type` 形式。同一条语句里同时有类型和值时，拆成 `import type` 与普通 `import`、`export type` 与普通 `export` 分别书写，不把类型和值混在一条普通 `import` / `export` 里。

推荐写法
```typescript
import { parseConfig } from "./parser"
import type { Config, RequestOptions } from "./types"
```

不推荐写法
```typescript
import { parseConfig, Config, RequestOptions } from "./parser"
```

### 目录桶文件职责

> 目录的桶文件严格限定为"桶导出"角色，且使用具名再导出，逐个列出对外暴露的符号：值用 `export { ... } from "..."`，类型用 `export type { ... } from "..."`。不使用 `export *` 通配再导出，让桶文件本身就能看清对外导出了哪些名字。

推荐写法
```typescript
export { SkillInstaller } from "./skill-installer"
export type { SkillSource } from "./skill-source"
```

不推荐写法
```typescript
export * from "./skill-installer"
export * from "./skill-source"
```

## 条件语句规则

### 判断不写 `=== true/false`

> 条件判断直接使用已有的布尔值，不重复写成 `=== true` 或 `=== false`。

推荐写法
```typescript
if (isReady) {
  startTask()
}

if (!isEnabled) {
  return
}
```

不推荐写法
```typescript
if (isReady === true) {
  startTask()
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
if (status === "ready") {
  return "ready"
}

if (status === "uploading") {
  return "uploading"
}

return "finished"
```

不推荐写法
```typescript
switch (status) {
  case "ready":
    return "ready"
  case "uploading":
    return "uploading"
  default:
    return "finished"
}
```

## 循环语句规则

### 禁用关键字循环

> 同步遍历、筛选、查找、转换和聚合统一使用数组循环方法，不使用 `for...in`、`for`、`while`、`do...while`。只有串行异步循环例外，使用 `for...of` 配合 `await`。这是项目代码风格约束，不因局部场景顺手改回关键字循环。

推荐写法
```typescript
const enabledUserList = userList.filter((userItem) => userItem.isEnabled)

const userNameList = userList.map((userItem) => userItem.name)

const hasAdminRole = userList.some((userItem) => userItem.role === "admin")
```

不推荐写法
```typescript
for (const user of userList) {
  console.log(user.name)
}

for (let index = 0; index < userList.length; index += 1) {
  console.log(userList[index].name)
}
```

### 其他可遍历内容先转数组再处理

> 普通对象和其他可遍历内容先转成数组，再按数组循环方法处理。普通对象使用 `Object.keys()`、`Object.values()`、`Object.entries()` 取出数组结果。`Map`、`Set`、`String` 等其他可遍历内容使用 `Array.from()` 转成数组。

推荐写法
```typescript
const enabledNameList = Object.values(userMap)
  .filter((userItem) => userItem.isEnabled)
  .map((userItem) => userItem.name)

const enabledRoleEntryList = Object.entries(roleMap)
  .filter(([, roleName]) => roleName.length > 0)

const roleNameList = Array.from(roleSet)
  .map((roleName) => roleName.trim())
  .filter((roleName) => roleName.length > 0)

const letterList = Array.from(nameText)
  .filter((letter) => letter !== " ")
```

不推荐写法
```typescript
for (const itemId in itemMap) {
  if (itemMap[itemId].isEnabled) {
    console.log(itemMap[itemId].name)
  }
}

for (const roleName of roleSet) {
  console.log(roleName)
}
```

## 异步循环规则

### 串行异步循环使用 `for...of` 配合 `await`

> 需要逐项等待上一项异步完成再处理下一项时，使用 `for...of` 配合 `await`。这是"禁用关键字循环"规则的唯一例外。

推荐写法
```typescript
for (const task of taskList) {
  await runTask(task)
}
```

不推荐写法
```typescript
taskList.forEach(async (task) => {
  await runTask(task)
})
```

### 并发异步使用 `Promise.all` 配合数组方法

> 多项异步之间互不依赖、可以同时开始时，使用 `Promise.all` 配合数组方法并发处理。各项异步在数组方法回调里创建，由 `Promise.all` 统一等待结果。

推荐写法
```typescript
const profileList = await Promise.all(
  userIdList.map((userId) => loadProfile(userId)),
)
```

不推荐写法
```typescript
const profileList = []
for (const userId of userIdList) {
  profileList.push(await loadProfile(userId))
}
```

