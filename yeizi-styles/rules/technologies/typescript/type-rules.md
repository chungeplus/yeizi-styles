# TypeScript 类型规则

## 枚举类型规则

### 枚举值用 `const` 对象和联合类型

> 对象键用于代码里的成员名，对象值用于真实取值，不使用 `enum`。

推荐写法
```typescript
const ItemStatus = {
  IDLE: "idle",
  UPLOADING: "uploading",
} as const

type ItemStatus = typeof ItemStatus[keyof typeof ItemStatus]
```

不推荐写法
```typescript
enum ItemStatus {
  IDLE = "idle",
  UPLOADING = "uploading",
}
```

## 类型定义规则

### 对象类型使用 `interface`

> 表示对象有哪些字段，或这组字段后面还会继续扩展时，使用 `interface`。

推荐写法
```typescript
interface Config {
  value: string
}

interface RequestOptions {
  timeoutMs: number
}
```

不推荐写法
```typescript
type Config = {
  value: string
}

type RequestOptions = {
  timeoutMs: number
}
```

### 组合和派生类型使用 `type`

> 表达联合类型、字面量类型、元组、函数类型、映射类型、条件类型和已有类型组合后的结果时，使用 `type`。

推荐写法
```typescript
type RequestMode = "sync" | "async"

type RequestHandler = (requestUrl: string) => Promise<string>

type ConfigSummary = Pick<Config, "value">
```

不推荐写法
```typescript
interface RequestMode {
  value: "sync" | "async"
}

interface RequestHandler {
  (requestUrl: string): Promise<string>
}
```

## 类型使用规则

### 不使用 `any` 和 `unknown` 兜底

> 参数、返回值、字段和类型断言写清类型。不使用 `any` 和 `unknown` 兜底。

推荐写法
```typescript
function getName(config: Config): string {
  return config.value
}

const retryCount = 0
```

不推荐写法
```typescript
function getName(config: any): string {
  return config.value
}

const retryCount: any = 0
const cachedValue: unknown = 0
```

### 类型明确时禁止额外使用泛型

> 当字段、类、函数参数或返回值已经可以直接写成明确类型时，禁止为了形式统一、预留扩展额外引入泛型。泛型只在需要表达多个位置之间的类型关联、根据输入推导输出类型，或复用同一套类型约束时使用。

推荐写法
```typescript
class WrappedError extends Error {
  public readonly code: ErrorCode

  public constructor(code: ErrorCode) {
    super(code)
    this.code = code
  }
}
```

不推荐写法
```typescript
class WrappedError<TCode extends string = string> extends Error {
  public readonly code: TCode

  public constructor(code: TCode) {
    super(code)
    this.code = code
  }
}
```

### 禁止使用 `as` 类型断言，只有 `as const` 例外

> 禁止使用 `as SomeType` 类型断言。只有 `as const` 可以使用，用于标注字面量的精确类型。

推荐写法
```typescript
const platformList = ["web", "cli"] as const

const config = {
  timeoutMs: 3000,
  retries: 3,
} as const
```

不推荐写法
```typescript
function parseConfig(rawInput: string): Config {
  return rawInput as unknown as Config
}

const button = document.getElementById("submit") as HTMLButtonElement
```
