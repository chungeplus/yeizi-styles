# TypeScript 实现规则

## 函数实现规则

### 函数内不直接修改参数，允许只读参数类型

> 函数内不直接修改参数本身，也不原地修改参数承载的数据。需要变更时，先复制需要修改的部分再处理。允许使用 `readonly` 表达只读输入，不为统一风格机械添加或删除只读约束；保留已有参数契约。已有逻辑明确依赖原地修改时，不在整理中擅自改成复制后修改，应保留并说明。

推荐写法

```typescript
function sortList(list: readonly Item[]): Item[] {
  let nextList = [...list]

  nextList.sort((left, right) => left.order - right.order)

  return nextList
}
```

## class 和 function 使用规则

### 单次处理用 function

> 一次调用做完就结束的逻辑，使用 function。需要把数据、配置或依赖和多个方法放在一起时，使用 class。

### class 自身职责步骤封装在 class 内

> 从 class 方法里拆分逻辑时，拆出的逻辑仍属于当前 class 自身职责时，继续封装在当前 class 内，不为缩短方法体把这段职责步骤拆成 class 之外的文件内 function。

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

## 日志与错误处理规则

### 日志和错误信息使用中文
> 面向人阅读的日志说明文字和错误信息使用中文。命令名、路径、字段名、错误码和协议名等固定标识保留原文。


### 抛错只用 `Error` 或其子类实例

> 需要抛错时，只使用 `Error` 或继承 `Error` 的错误实例，不抛字符串，也不抛临时对象。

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
