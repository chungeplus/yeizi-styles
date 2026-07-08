# TypeScript 注释规则

## TSDoc 注释

### 注释使用 TSDoc 规范

> TypeScript 注释统一使用 TSDoc 规范。文档注释结构和 `@param`、`@returns`、`@throws`、`@example` 等标签写法遵守 TSDoc，再按本文件补充项目约束。

推荐写法

```typescript
/**
 * 描述 Xxx。
 */
function parseValue(rawInput: string): string {
  return rawInput.trim()
}
```

不推荐写法

```typescript
// 描述 Xxx
function parseValue(rawInput: string): string {
  return rawInput.trim()
}
```

### 有参数时写 `@param`

> 函数和方法有参数时写 `@param`。

推荐写法

```typescript
/**
 * 描述 Xxx。
 *
 * @param rawInput 输入文本。
 */
function parseValue(rawInput: string): string {
  return rawInput.trim()
}
```

不推荐写法

```typescript
/**
 * 描述 Xxx。
 */
function parseValue(rawInput: string): string {
  return rawInput.trim()
}
```

### 有返回值时写 `@returns`

> 函数和方法有返回值时写 `@returns`。

推荐写法

```typescript
/**
 * 描述 Xxx。
 *
 * @returns 结果。
 */
function getValue(): string {
  return ""
}
```

不推荐写法

```typescript
/**
 * 描述 Xxx。
 */
function getValue(): string {
  return ""
}
```

### 会抛错时写 `@throws`

> 函数和方法会主动抛出错误时，写 `@throws`。调用方需要提前知道这里会抛错时，也写 `@throws`。

推荐写法

```typescript
/**
 * 描述 Xxx。
 *
 * @throws 输入为空时抛出错误。
 */
function loadValue(): string {
  throw new ParseError("输入为空")
}
```

不推荐写法

```typescript
/**
 * 描述 Xxx。
 */
function loadValue(): string {
  throw new ParseError("输入为空")
}
```

### 可复用函数和方法写 `@example`

> 不是所有函数和方法都写 `@example`。只有可复用函数和方法写 `@example`，并且至少写一个。逻辑复杂、参数多样性大或需要覆盖不同调用结果时，写多个 `@example`。没有返回值的流程函数不写 `@example`。

推荐写法

````typescript
/**
 * 描述 Xxx。
 *
 * @example
 * ```typescript
 * parseValue("a") // "a"
 * ```
 */
function parseValue(rawInput: string): string {
  return rawInput
}

/**
 * 串联主流程。
 */
function runMainFlow(): void {}
````

不推荐写法

````typescript
/**
 * 描述 Xxx。
 */
function parseValue(rawInput: string): string {
  return rawInput
}

/**
 * 串联主流程。
 *
 * @example
 * ```typescript
 * runMainFlow()
 * ```
 */
function runMainFlow(): void {}
````

### TSDoc 标签块内部不要空行，块之间要空行

> `@param`、`@returns`、`@throws` 这些普通标签属于「同一块内容」，它们之间不要空行。
> 描述正文 → 第一个标签之间，空一行。
> 所有普通标签 → `@example` 之间，空一行。

推荐写法

````typescript
/**
 * 解析输入值。
 *
 * @param rawInput 输入文本。
 * @returns 解析结果。
 * @throws 输入格式错误时抛出错误。
 *
 * @example
 * ```typescript
 * parseValue("a") // ["a"]
 * parseValue("a,b") // ["a", "b"]
 * ```
 */
function parseValue(rawInput: string): string[] {
  return rawInput.split(",")
}
````

不推荐写法

````typescript
/**
 * 解析输入值。
 *
 * @param rawInput 输入文本。
 *
 * @returns 解析结果。
 *
 * @throws 输入格式错误时抛出错误。
 *
 * @example
 * ```typescript
 * parseValue("a") // ["a"]
 *
 * parseValue("a,b") // ["a", "b"]
 * ```
 */
function parseValue(rawInput: string): string[] {
  return rawInput.split(",")
}
````

````typescript
/**
 * 解析输入值。
 * @param rawInput 输入文本。
 * @returns 解析结果。
 * @throws 输入格式错误时抛出错误。
 * @example
 * ```typescript
 * parseValue("a") // ["a"]
 *
 * parseValue("a,b") // ["a", "b"]
 * ```
 */
function parseValue(rawInput: string): string[] {
  return rawInput.split(",")
}
````

### `@example` 内容使用 Markdown 代码块

> `@example` 的代码示例使用 Markdown 的 ` ```typescript ` 和 ` ``` ` 包裹。

推荐写法

````typescript
/**
 * 解析输入值。
 *
 * @example
 * ```typescript
 * parseValue("a,b") // ["a", "b"]
 * ```
 */
function parseValue(rawInput: string): string[] {
  return rawInput.split(",")
}
````

不推荐写法

````typescript
/**
 * 解析输入值。
 *
 * @example
 * parseValue("a,b") // ["a", "b"]
 * ```
 */
function parseValue(rawInput: string): string[] {
  return rawInput.split(",")
}
````

### `@example` 内容写在 `@example` 标签下一行

> `@example` 的代码块写在 `@example` 标签下一行，不写在同一行尾。

推荐写法

````typescript
/**
 * 解析输入值。
 *
 * @example
 * ```typescript
 * parseValue("a,b") // ["a", "b"]
 * ```
 */
function parseValue(rawInput: string): string[] {
  return rawInput.split(",")
}
````

不推荐写法

````typescript
/**
 * 解析输入值。
 *
 * @example ```typescript
 * parseValue("a,b") // ["a", "b"]
 * ```
 */
function parseValue(rawInput: string): string[] {
  return rawInput.split(",")
}
````

## 多行注释

### 不使用单行 `/** 内容 */`

> 多行注释写成独立的 `/** */` 结构。

推荐写法

```typescript
/**
 * 描述 Xxx。
 */
function getValue(): string {
  return ""
}
```

不推荐写法

```typescript
/** 描述 Xxx。 */
function getValue(): string {
  return ""
}
```

### 类型、常量、配置、函数、类、方法使用 `/** */`

> 类型、常量、配置、函数、类、方法统一使用 `/** */`。

推荐写法

```typescript
/**
 * 描述 Xxx。
 */
function runMainFlow(): void {}

/**
 * 封装 Xxx 的入口。
 */
class TaskRunner {
  /**
   * 执行流程。
   */
  public run(): void {}
}
```

不推荐写法

```typescript
function runMainFlow(): void {}

class TaskRunner {
  public run(): void {}
}
```

## 单行注释

### 函数体和方法体内部说明使用单行注释

> 函数体、方法体和流程片段内部，需要补充原因、顺序、前提或影响时，使用单行注释。

推荐写法

```typescript
function processConfigList(configList: Config[]): void {
  // 保留原始顺序
  configList.forEach((configItem) => {
    console.log(configItem.name)
  })
}
```

不推荐写法

```typescript
function processConfigList(configList: Config[]): void {
  /**
   * 保留原始顺序
   */
  configList.forEach((config) => {
    console.log(config.name)
  })
}
```
