# TypeScript 实现规则

## 函数实现规则

### 参数类型写实际输入

> 参数类型直接写这个函数实际会接收什么输入。参数本来必须传入时，不写成可选参数；调用方本来不该传入的值，也不为了兼容旧写法随意放宽类型。

推荐写法

```typescript
function trimValue(value: string): string {
  return value.trim()
}
```

不推荐写法

```typescript
function trimValue(value?: string): string {
  if (value === undefined) {
    return ""
  }
  return value.trim()
}
```

### 参数签名不写 `readonly`，函数内不直接修改参数

> 项目内函数参数签名不写 `readonly`。同时，函数内不直接修改参数本身，也不原地修改参数承载的数据。需要变更时，先复制到局部变量或新数据再处理。

推荐写法

```typescript
function sortList(list: Item[]): Item[] {
  const nextList = [...list]

  nextList.sort((left, right) => left.order - right.order)

  return nextList
}
```

不推荐写法

```typescript
function buildNameList(list: readonly Item[]): string[] {
  return list.map((item) => item.name)
}

function sortList(list: Item[]): Item[] {
  list.sort((left, right) => left.order - right.order)

  return list
}
```

## class 和 function 使用规则

### 单次处理用 function

> 一次调用做完就结束的逻辑，使用 function。需要把数据、配置或依赖和多个方法放在一起时，使用 class。

推荐写法

```typescript
function print(title: string, content: string): void {
  console.error(`[${title}] ${content}`)
}
```

不推荐写法

```typescript
class Printer {
  public print(title: string, content: string): void {
    console.error(`[${title}] ${content}`)
  }
}
```

### class 自身职责步骤封装在 class 内

> 从 class 方法里拆分逻辑时，拆出的逻辑仍属于当前 class 自身职责时，继续封装在当前 class 内，不为缩短方法体把这段职责步骤拆成 class 之外的文件内 function。

推荐写法
```typescript
class Runner {
  public run(idList: string[]): string[] {
    return this.buildMessageList(idList)
  }

  private buildMessageList(idList: string[]): string[] {
    return idList.map((id) => `处理"${id}"完成。`)
  }
}
```

不推荐写法
```typescript
class Runner {
  public run(idList: string[]): string[] {
    return buildMessageList(idList)
  }
}

function buildMessageList(idList: string[]): string[] {
  return idList.map((id) => `处理"${id}"完成。`)
}
```

## 类实现规则

### 构造函数参数不直接声明属性

> 类属性单独在类中声明，不在 `constructor` 参数中通过 `public`、`private`、`protected` 直接声明。构造函数只负责接收参数和显式赋值，保持类结构清晰。

推荐写法

```typescript
class InputData {
  public value: string

  public constructor(value: string) {
    this.value = value
  }
}
```

不推荐写法

```typescript
class InputData {
  public constructor(public value: string) {}
}
```

## 错误实现规则

### 抛错只用 `Error` 或其子类实例

> 需要抛错时，只使用 `Error` 或继承 `Error` 的错误实例，不抛字符串，也不抛临时对象。

推荐写法

```typescript
throw new InputError("输入不能为空")
```

不推荐写法

```typescript
throw "输入不能为空"
```

### `catch` 里先用类型守卫收窄

> `catch (error)` 先用 `instanceof` 把它收窄到 `Error` 或自定义错误类。不把它直接断成具体类型。类型收窄从上到下扩大：先检查更具体的子类，再检查更通用的父类。

推荐写法

```typescript
} catch (error) {
  if (error instanceof CustomError) {
    throw new AppError(ErrorCode.SPECIFIC, { cause: error })
  }
  if (error instanceof Error) {
    throw new AppError(ErrorCode.BASE, { cause: error })
  }
  throw new AppError(ErrorCode.UNKNOWN)
}
```

不推荐写法

```typescript
} catch (error) {
  return (error as CustomError).code
}
```