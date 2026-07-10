# TypeScript 命名规则

## 变量命名规则

### 普通变量命名使用小驼峰命名法

> 普通变量命名统一使用小驼峰命名法。

推荐写法
```typescript
const currentName = "Alice"
const isVisible = true
```

不推荐写法
```typescript
const CurrentName = "Alice"
const is_visible = true
```

### 布尔状态变量使用 `is` 前缀

> 表示是否处于某种状态的布尔变量，使用 `is` 作为前缀。

推荐写法
```typescript
const isVisible = true
const isLoading = false
const isDisabled = true
```

不推荐写法
```typescript
const visible = true
const loading = false
const disabledStatus = true
```

### 布尔包含变量使用 `has` 前缀

> 表示是否拥有、包含或存在某个内容的布尔变量，使用 `has` 作为前缀。

推荐写法
```typescript
const hasValue = false
const hasChild = true
const hasNext = false
```

不推荐写法
```typescript
const value = false
const childCount = 0
const nextPageExist = false
```

### 布尔能力变量使用 `can` 前缀

> 表示是否能够执行某个动作的布尔变量，使用 `can` 作为前缀。

推荐写法
```typescript
const canSubmit = true
const canEdit = false
const canDelete = true
```

不推荐写法
```typescript
const submitAble = true
const editAllowed = false
const deletable = true
```

### 集合命名使用 `List` 后缀

> 集合类型的变量、参数和字段统一使用 `List` 后缀（如 `itemList`、`nameList`、`valueList`），不写 `Xxxs` 形式的简单复数。
> 数组方法链中的中间变量也遵循相同的 List 后缀规则。

推荐写法
```typescript
const itemList: Item[] = []

function processItemList(itemList: Item[]): void {}

interface Container {
  itemList: Item[]
}

const enabledItemList = itemList.filter((item) => item.isEnabled)
```

不推荐写法
```typescript
const items: Item[] = []

function processItemList(items: Item[]): void {}

interface Container {
  items: Item[]
}
```

### 映射集合使用 `Map` 后缀

> `Map` 类型的变量、参数和字段统一使用 `Map` 后缀，和数组的 `List` 后缀保持一致的集合命名风格。
> 遍历 `Map` 时，键使用 `Key` 后缀，值使用 `Value` 后缀。

推荐写法
```typescript
const itemByNameMap = new Map(itemList.map((item) => [item.name, item]))
const itemByIdMap = new Map(itemList.map((item) => [item.id, item]))

itemByNameMap.forEach((itemValue, itemKey) => { ... })
```

不推荐写法
```typescript
const itemByName = new Map(itemList.map(item => [item.name, item]))

itemByNameMap.forEach((value, key) => { ... })
itemByNameMap.forEach((item, name) => { ... })
```

### 去重集合使用 `Set` 后缀

> `Set` 类型的变量、参数和字段统一使用 `Set` 后缀，和数组的 `List` 后缀保持一致的集合命名风格。

推荐写法
```typescript
const selectedNameSet = new Set(selectedNameList)
const uniqueTagSet = new Set(tagList)
```

不推荐写法
```typescript
const selectedNames = new Set(selectedNameList)
```

### 选中内容使用 `selected` 前缀

> 当同时存在完整列表和已选中的子集时，已选中的内容统一使用 `selected + 主体` 的命名结构。

推荐写法
```typescript
const selectedItemList = itemList.filter((item) => item.isSelected)
const selectedRow = rowList.find((row) => row.isSelected)
```

不推荐写法
```typescript
const itemList = itemList.filter((item) => item.isSelected)
const selected = categoryList.map((item) => item.name)
```

### 遍历单项命名按元素类型区分

> 对集合内容进行遍历或循环处理时，表示单个元素的变量名按元素类型区分：元素是字符串、数字或布尔时，变量名不写 `Item` 后缀，直接使用单数主题名；元素是对象时，变量名使用 `Item` 后缀。
> 相关规则：参见「映射集合使用 Map 后缀」「去重集合使用 Set 后缀」。

推荐写法
```typescript
itemList.forEach((item) => { ... })
nameList.map((name) => { ... })

itemByNameMap.forEach((itemValue, itemKey) => { ... })

selectedNameSet.forEach((name) => { ... })
```

不推荐写法
```typescript
itemList.forEach((row) => { ... })
nameList.map((nameItem) => { ... })

itemByNameMap.forEach((value, key) => { ... })
selectedNameSet.forEach((nameItem) => { ... })
```

### 遍历索引使用 `Index` 后缀

> 遍历过程中表示索引位置的变量使用 `Index` 后缀。

推荐写法
```typescript
itemList.forEach((item, itemIndex) => { ... })
```

不推荐写法
```typescript
itemList.forEach((item, idx) => { ... })
```

### 外部未处理文本输入使用 `raw` 前缀配合 `Text` 后缀

> 外部文本载体完成读取或字段提取后，还没完成当前模块入口要求的解析或校验时，变量名和参数名使用 `rawXxxText`。完成解析或校验后，同时去除 `raw` 前缀和 `Text` 后缀。

推荐写法
```typescript
const rawConfigText = await readText("./config.json", "utf8")
const config = parseConfig(rawConfigText)

function parseConfig(rawConfigText: string): Config { ... }
```

不推荐写法
```typescript
const configText = await readText("./config.json", "utf8")
const config = parseConfig(configText)

function parseConfig(rawConfig: string): Config { ... }
```

### 配置对象使用 `Config` 后缀

> 表示配置信息的对象或类型，使用 `Config` 后缀。

推荐写法
```typescript
const requestConfig = loadRequestConfig()
const clientConfig = getClientConfig()
```

不推荐写法
```typescript
const request = loadRequestConfig()
const clientSettings = getClientConfig()
```

### 单个选项使用 `Option` 后缀

> 表示单个命令行选项或配置选项的类型、对象、字段、参数和遍历单项，使用 `Option` 后缀。选项集合按「集合命名使用 `List` 后缀」规则命名为 `xxxOptionList`。

推荐写法
```typescript
function execute(option: ExecuteOption): void {}
const option = parseOption(rawOptionText)
optionList.forEach((option) => { ... })
```

不推荐写法
```typescript
function execute(settings: ExecuteSettings): void {}
const config = parseOption(rawOptionText)
optionList.forEach((optionItem) => { ... })
```

### 验证模式使用 `Schema` 后缀

> 表示数据验证模式（如 Zod schema）的变量，使用 `Schema` 后缀。

推荐写法
```typescript
const itemSchema = z.object({ ... })
const configSchema = z.object({ ... })
```

不推荐写法
```typescript
const item = z.object({ ... })
const configValidator = z.object({ ... })
```

## 常量命名规则

### 普通常量用大写下划线

> 不承担枚举值集合职责的固定常量统一使用大写下划线命名法。

推荐写法
```typescript
const MAX_LENGTH = 100
const DEFAULT_TIMEOUT_MS = 3000
```

不推荐写法
```typescript
const maxLength = 100
const defaultTimeoutMs = 3000
```

## 配置对象命名规则

### 固定配置对象用小驼峰

> 固定配置对象命名统一使用小驼峰命名法，不按普通常量使用大写下划线。

推荐写法
```typescript
const requestConfig = {
  timeoutMs: 3000,
}
```

不推荐写法
```typescript
const REQUEST_CONFIG = {
  timeoutMs: 3000,
}
```

## 函数命名规则

### 函数、方法名用小驼峰

> 函数名和方法名统一使用小驼峰命名法。

推荐写法
```typescript
function getName(): string {
  return ""
}

class Parser {
  public loadInfo(): void {}
}
```

不推荐写法
```typescript
function GetName(): string {
  return ""
}

class Parser {
  public LoadInfo(): void {}
}
```

### 函数、方法名写成动作加对象/结果

> 函数名先表达它做什么，再表达它处理的对象或得到的结果，不使用含义模糊的泛化动词。

推荐写法
```typescript
function getName(info: Config): string {
  return info.value
}

function buildParamList(info: Config): ParamList {
  return {
    value: "",
  }
}
```

不推荐写法
```typescript
function name(info: Config): string {
  return info.value
}

function paramList(info: Config): ParamList {
  return {
    value: "",
  }
}
```

### 流程入口使用 `run`

> 启动并串起整段流程的入口函数，使用 `runXxx` 命名。`runXxx` 只用于流程入口。

推荐写法
```typescript
async function runDataPipeline(): Promise<void> {}
async function runMigration(): Promise<void> {}
function runMainFlow(): void {}
```

不推荐写法
```typescript
async function startDataPipeline(): Promise<void> {}
async function startMigration(): Promise<void> {}
function startMainFlow(): void {}
```

### 已有值用 `get`

> 读取当前已经有的值、状态或同步算出来的结果时，使用 `getXxx`。从 Redis 等内存缓存读取也属于 `get` 的范围。只有真正触发外部网络请求的场景才用 `load`。

推荐写法
```typescript
function getName(): string {
  return ""
}
```

不推荐写法
```typescript
function loadName(): string {
  return ""
}
```

### 外部内容用 `load`

> 读取文件、请求接口或加载其他外部内容时，使用 `loadXxx`。只有真正触发外部网络请求的场景才用 `load`。从 Redis 等内存缓存读取属于 `get` 的范围。

推荐写法
```typescript
async function loadItem(): Promise<Item> {
  return await requestItem()
}

async function loadConfig(filePath: string): Promise<string> {
  return await readText(filePath)
}
```

不推荐写法
```typescript
async function getItem(): Promise<Item> {
  return await requestItem()
}

async function getConfig(filePath: string): Promise<string> {
  return await readText(filePath)
}
```

### 单个值用 `set`

> 直接设置单个值、状态或配置时，使用 `setXxx`。

推荐写法
```typescript
function setVisible(visible: boolean): void {}
```

不推荐写法
```typescript
function updateVisible(visible: boolean): void {}
```

### 已有内容用 `update`

> 修改已有对象、已有记录或已有状态时，使用 `updateXxx`。设置一个对象的多个属性属于 `update` 的范围。单个属性赋值用 `set`。

推荐写法
```typescript
function updateInfo(info: Config): void {}
```

不推荐写法
```typescript
function setInfo(info: Config): void {}
```

### 创建用 `create`

> 创建并返回新对象、新实例或新上下文时，使用 `createXxx`。偏向工厂模式创建领域对象或业务实体。向数据库插入新记录用 `add` 而非 `create`。

推荐写法
```typescript
function createContext(): Context {
  return {
    itemList: [],
  }
}
```

不推荐写法
```typescript
function buildContext(): Context {
  return {
    itemList: [],
  }
}
```

### 组装用 `build`

> 根据已有输入组装结果、参数、配置或结构时，使用 `buildXxx`。组装请求参数对象属于 `build` 的范围。创建领域对象或业务实体用 `create`。

推荐写法
```typescript
function buildParamList(config: Config): ParamList {
  return {
    value: "",
  }
}
```

不推荐写法
```typescript
function createParamList(config: Config): ParamList {
  return {
    value: "",
  }
}
```

### 解析用 `parse`

> 把原始内容变成能直接用的数据时，使用 `parseXxx`。解析和校验是两步，主目的决定用 `parse` 还是 `validate`。主目的是转换格式用 `parse`，主目的是检查正确性用 `validate`。`parse` 内部可以调用 `validate`。

推荐写法
```typescript
function parseInfo(content: string): Config {
  return validateInfo(JSON.parse(content))
}
```

不推荐写法
```typescript
function formatInfo(content: string): Config {
  return validateInfo(JSON.parse(content))
}
```

### 整理用 `format`

> 把已有数据整理成更适合输出的样子时，使用 `formatXxx`。

推荐写法
```typescript
function formatPrice(price: number): string {
  return `${price}`
}
```

不推荐写法
```typescript
function parsePrice(price: number): string {
  return `${price}`
}
```

### 生成展示内容使用 render

> 生成界面内容、展示片段或可直接用于渲染的输出时，使用 `renderXxx`。

推荐写法
```typescript
function renderFooter(): string {
  return ""
}
```

不推荐写法
```typescript
function buildFooter(): string {
  return ""
}
```

### 交互式用户选择使用 `prompt`

> 向用户呈现选择并接收输入的交互式函数，使用 `promptXxx` 命名。不使用含义模糊的 `select`、`choose`、`pick` 等泛化动词。

推荐写法
```typescript
async function promptItem(): Promise<string> {
  return ""
}
```

不推荐写法
```typescript
async function selectItem(): Promise<string> {
  return ""
}
```

### 新增用 `add`

> 向已有集合、列表、映射或关系中新增成员时，使用 `addXxx`。向数据库插入新记录也用 `add`。

推荐写法
```typescript
function addItem(name: string): void {}
```

不推荐写法
```typescript
function createItem(name: string): void {}
```

### 移除用 `remove`

> 从已有集合、列表、映射或关系中移除成员时，使用 `removeXxx`。

推荐写法
```typescript
function removeItem(name: string): void {}
```

不推荐写法
```typescript
function deleteItem(name: string): void {}
```

### 清空内容用 `clear`

> 清空已有内容时，使用 `clearXxx`。`clear` 是清空到空状态，`reset` 是重置到初始值。

推荐写法
```typescript
function clearHistory(): void {}
```

不推荐写法
```typescript
function resetHistory(): void {}
```

### 恢复初始值用 `reset`

> 恢复初始值、初始状态或默认配置时，使用 `resetXxx`。`reset` 是重置到初始值，`clear` 是清空到空状态。

推荐写法
```typescript
function resetForm(): void {}
```

不推荐写法
```typescript
function clearForm(): void {}
```

### 初始化已有实例用 `init`

> 初始化已经存在的实例、状态或上下文时，使用 `initXxx`，不用于新建并返回实例。

推荐写法
```typescript
function initConfig(config: Config): void {}
```

不推荐写法
```typescript
function createConfig(config: Config): void {}
```

### 绑定用 `bind`

> 用于绑定事件、注册监听或挂载交互行为时，使用 `bindXxx`。

推荐写法
```typescript
function bindEventList(): void {}
```

不推荐写法
```typescript
function registerEventList(): void {}
function attachEventList(): void {}
```

### 解绑用 `unbind`

> 用于解绑事件、移除监听或销毁交互行为时，使用 `unbindXxx`。

推荐写法
```typescript
function unbindEventList(): void {}
```

不推荐写法
```typescript
function detachEventList(): void {}
```

### 事件处理用 handle

> 用于事件触发后执行具体处理逻辑时，统一使用 `handleXxx`。

推荐写法
```typescript
function handleClick(): void {}
function handleSubmit(): void {}
function handleClose(): void {}
```

不推荐写法
```typescript
function clickItem(): void {}
function submitForm(): void {}
function dialogClose(): void {}
```

### 校验函数、方法使用 validate

> 用于按规则校验输入、数据、参数或条件时，使用 `validateXxx`。解析和校验是两步，主目的决定用 `parse` 还是 `validate`。主目的是检查正确性用 `validate`，主目的是转换格式用 `parse`。

推荐写法
```typescript
function validatePassword(value: string): boolean {
  return value.length >= 8
}

function validateFormData(formData: Record<string, unknown>): boolean {
  return "name" in formData && "value" in formData
}
```

不推荐写法
```typescript
function isPassword(value: string): boolean {
  return value.length >= 8
}

function checkFormData(formData: Record<string, unknown>): boolean {
  return "name" in formData && "value" in formData
}
```

## 类命名规则

### 类名用大驼峰

> 类名统一使用大驼峰命名法。

推荐写法
```typescript
class Parser {}
```

不推荐写法
```typescript
class parser {}
```

## 接口命名规则

### 接口名用大驼峰

> 接口名统一使用大驼峰命名法。

推荐写法
```typescript
interface Item {
  value: string
}

interface LoadOption {
  path: string
}

interface Handler {
  handle(): void
}

interface ItemLoader {
  load(): Item
}

interface EventHandler {
  handle(): void
}
```

不推荐写法
```typescript
interface item {
  value: string
}

interface loadOption {
  path: string
}

interface handler {
  handle(): void
}

interface itemLoader {
  load(): Item
}

interface eventHandler {
  handle(): void
}
```

## 类型命名规则

### 类型名用大驼峰

> 类型名统一使用大驼峰命名法。

推荐写法
```typescript
type Mode = "a" | "b"
```

不推荐写法
```typescript
type mode = "a" | "b"
```

## 枚举命名规则

### 对象式枚举命名

> 对象式枚举主体使用大驼峰命名法。
> 枚举成员使用大写下划线命名法。
> 对象式枚举主体名称和对应联合类型名称保持一致。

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