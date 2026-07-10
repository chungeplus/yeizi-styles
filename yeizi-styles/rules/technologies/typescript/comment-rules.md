# TypeScript 注释规则

## TSDoc 注释

### 注释使用 TSDoc 规范

> TypeScript 注释统一使用 TSDoc 规范。文档注释结构和 `@param`、`@returns`、`@throws`、`@example` 等标签写法遵守 TSDoc，再按本文件补充项目约束。

推荐写法

```typescript
/**
 * 描述 Xxx。
 */
function trimValue(value: string): string {
  return value.trim()
}
```

不推荐写法

```typescript
// 描述 Xxx
function trimValue(value: string): string {
  return value.trim()
}
```

### TSDoc 标签块内部不要空行，块之间要空行

> `@param`、`@returns`、`@throws` 这些普通标签属于「同一块内容」，它们之间不要空行。
> 描述正文 → 第一个标签之间，空一行。
> 所有普通标签 → `@example` 之间，空一行。

推荐写法

````typescript
/**
 * 拆分输入值。
 *
 * @param value 输入文本。
 * @returns 拆分结果。
 * @throws 输入格式错误时抛出错误。
 *
 * @example
 * ```typescript
 * splitValue("a") // ["a"]
 * splitValue("a,b") // ["a", "b"]
 * ```
 */
function splitValue(value: string): string[] {
  return value.split(",")
}
````

不推荐写法

````typescript
/**
 * 拆分输入值。
 *
 * @param value 输入文本。
 *
 * @returns 拆分结果。
 *
 * @throws 输入格式错误时抛出错误。
 *
 * @example
 * ```typescript
 * splitValue("a") // ["a"]
 *
 * splitValue("a,b") // ["a", "b"]
 * ```
 */
function splitValue(value: string): string[] {
  return value.split(",")
}
````

````typescript
/**
 * 拆分输入值。
 * @param value 输入文本。
 * @returns 拆分结果。
 * @throws 输入格式错误时抛出错误。
 * @example
 * ```typescript
 * splitValue("a") // ["a"]
 *
 * splitValue("a,b") // ["a", "b"]
 * ```
 */
function splitValue(value: string): string[] {
  return value.split(",")
}
````

### `@example` 内容使用 Markdown 代码块

> `@example` 的代码示例使用 Markdown 的 ` ```typescript ` 和 ` ``` ` 包裹。

推荐写法

````typescript
/**
 * 拆分输入值。
 *
 * @example
 * ```typescript
 * splitValue("a,b") // ["a", "b"]
 * ```
 */
function splitValue(value: string): string[] {
  return value.split(",")
}
````

不推荐写法

````typescript
/**
 * 拆分输入值。
 *
 * @example
 * splitValue("a,b") // ["a", "b"]
 * ```
 */
function splitValue(value: string): string[] {
  return value.split(",")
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
class Runner {
  /**
   * 执行流程。
   */
  public run(): void {}
}
```

不推荐写法

```typescript
function runMainFlow(): void {}

class Runner {
  public run(): void {}
}
```

## 单行注释

### 函数体和方法体内部说明使用单行注释

> 函数体、方法体和流程片段内部，需要补充原因、顺序、前提或影响时，使用单行注释。

推荐写法

```typescript
function processItemList(itemList: Item[]): void {
  // 保留原始顺序
  itemList.forEach((item) => {
    console.log(item.name)
  })
}
```

不推荐写法

```typescript
function processItemList(itemList: Item[]): void {
  /**
   * 保留原始顺序
   */
  itemList.forEach((item) => {
    console.log(item.name)
  })
}
```