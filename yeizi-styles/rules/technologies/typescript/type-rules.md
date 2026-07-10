# TypeScript 类型规则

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

不推荐写法
```typescript
enum Status {
  IDLE = "idle",
  BUSY = "busy",
}
```

## 类型定义规则

### 对象类型使用 `interface`

> 表示对象有哪些字段，或这组字段后面还会继续扩展时，使用 `interface`。

推荐写法
```typescript
interface Item {
  value: string
}
```

不推荐写法
```typescript
type Item = {
  value: string
}
```

### 组合和派生类型使用 `type`

> 表达联合类型、字面量类型、元组、函数类型、映射类型、条件类型和已有类型组合后的结果时，使用 `type`。

推荐写法
```typescript
type Mode = "a" | "b"
```

不推荐写法
```typescript
interface Mode {
  value: "a" | "b"
}
```

## 类型使用规则

### 不使用 `any` 和 `unknown` 兜底

> 参数、返回值、字段和类型断言写清类型。不使用 `any` 和 `unknown` 兜底。

推荐写法
```typescript
function getValue(item: Item): string {
  return item.value
}

const value = ""
```

不推荐写法
```typescript
function getValue(item: any): string {
  return item.value
}

const value: unknown = ""
```


### 禁止使用 `as` 类型断言，只有 `as const` 例外

> 禁止使用 `as SomeType` 类型断言。只有 `as const` 可以使用，用于标注字面量的精确类型。

推荐写法
```typescript
const modeList = ["a", "b"] as const
```

不推荐写法
```typescript
const item = { value: "" } as Item
```