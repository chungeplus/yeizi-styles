# TypeScript 类型规则

## 输入与边界规则

### 不擅自放宽参数输入

> 必填参数不改成可选参数，不为兜底或假设的兼容需求放宽输入类型。

### 外部输入先检查后处理
> 来自接口、文件、存储、用户提交或第三方系统的内容，先检查格式、内容和必填项是否符合要求，符合后再继续处理。

> 整理已有代码时，发现缺失校验应报告，不擅自新增校验或改变输入接受范围；已有校验与收窄保持行为等价。


## 枚举类型规则

### 枚举值用 `const` 对象和联合类型

> 对象键用于代码里的成员名，对象值用于真实取值，不使用 `enum`。

推荐写法
```typescript
const Status = {
  IDLE: "idle",
  BUSY: "busy",
} as const

type Status = typeof Status[keyof typeof Status]
```

## 领域值类型规则

### 状态字段的类型声明为值码联合

> 状态、类型、枚举这类字段的类型声明用值码联合，不用展示文案联合。值码联合比 `string` 强：拿它跟中文比较会直接报类型错，漏改的地方编译器会指出来。

推荐写法
```typescript
import type { TaskState } from "./codes"

interface Task {
  state: TaskState
}
```

不推荐写法
```typescript
interface Task {
  state: "待执行" | "进行中" | "已完成"
}
```

### 值码常量与联合类型放同一个文件

> 值码常量对象（`as const`）与由它派生的联合类型放在同一个文件，值码定义只有一处。数字值码（`"50"`）不自解释，给命名常量再引用；英文值码（`pending`）本身可读，直接写字面量。

推荐写法
```typescript
const TASK_STATE = {
  PENDING: "10",
  RUNNING: "20",
  DONE: "40",
} as const

type TaskState = (typeof TASK_STATE)[keyof typeof TASK_STATE]

export { TASK_STATE }
export type { TaskState }
```

### 映射表的键用值码

> 拿状态当键的映射表（标签色、状态色、状态文案）键用值码。键用中文的话，改文案就要同时改键和所有取值处。

推荐写法
```typescript
const STATE_TAG_TYPE: Record<TaskState, TagType> = {
  [TASK_STATE.PENDING]: "default",
  [TASK_STATE.DONE]: "success",
}
```

不推荐写法
```typescript
const STATE_TAG_TYPE: Record<string, TagType> = {
  待执行: "default",
  已完成: "success",
}
```

## 类型定义规则

### 对象类型使用 `interface`

> 表示对象有哪些字段，或这组字段后面还会继续扩展时，使用 `interface`。

### 组合和派生类型使用 `type`

> 表达联合类型、字面量类型、元组、函数类型、映射类型、条件类型和已有类型组合后的结果时，使用 `type`。

## 类型使用规则

### 不使用 `any` 和 `unknown` 兜底

> 参数、返回值、字段和类型断言写清类型。不使用 `any` 和 `unknown` 兜底。

### 禁止使用 `as` 类型断言，只有 `as const` 例外

> 禁止使用 `as SomeType` 类型断言。只有 `as const` 可以使用，用于标注字面量的精确类型。

推荐写法
```typescript
const MODE_LIST = ["a", "b"] as const
```
