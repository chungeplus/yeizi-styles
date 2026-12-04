# TypeScript 注释规则

## TSDoc 注释

### 文档注释使用 TSDoc 规范

> TypeScript 函数、方法及 class 的定义说明使用多行 TSDoc；复杂逻辑说明使用多行块注释，其他普通说明使用 `//`。文档注释结构和 `@param`、`@returns`、`@throws`、`@example` 等标签写法遵守 TSDoc，再按本文件补充项目约束。

### TSDoc 标签块内部不要空行，块之间要空行

> `@param`、`@returns`、`@throws` 这些普通标签属于「同一块内容」，它们之间不要空行。
> 描述正文 → 第一个标签之间，空一行。
> 所有普通标签 → `@example` 之间，空一行。

推荐写法

````typescript
/**
 * 拆分输入值。
 *
 * @param value - 输入文本。
 * @returns 拆分结果。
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

### `@example` 内容使用 Markdown 代码块

> `@example` 的代码示例使用 Markdown 的 ` ```typescript ` 和 ` ``` ` 包裹。

## 注释形式与覆盖

### 按说明对象选择形式

> 函数定义（含箭头函数、函数表达式和方法）及 class 定义前的说明统一用多行 `/** */`，即使正文只有一句话；复杂逻辑说明集中用一个多行块注释。起止符各自独占一行，正文以 ` *` 开头。其他普通说明使用 `//`，不写单行 `/** 内容 */` 或 `/* 内容 */`。不为凑行数拆句，也不机械补写无价值说明。

```typescript
/**
 * 取可补卡日期：失败时显示错误态，允许重新加载。
 */
async function loadCandidates(want: string, wantKind: "" | "上班" | "下班") {
  // 保留当前选择，供重新加载后恢复。
  let selectedDay = want;
}
```

### 覆盖与工具契约

按项目约定保留必要说明；函数与 class 用多行文档，类型、变量、常量和配置等普通说明用 `//`。复杂逻辑即使在函数体内部也用一个多行块说明；复杂与否依据业务约束、执行顺序或边界条件，不按代码行数判断。保留许可证、工具指令及有工具语义的标签。转换为 `//` 前检查同一行是否还有代码。
