# API 命名规则

- API 文件按业务主题使用完整单词和小写中划线，例如 `document.ts`、`employee-account.ts`；不以缩写 `doc` 代替 `document`。
- 接口函数使用「动作 + 完整业务名称 + Api」，例如 `getAgreementDocumentApi`、`getPrivacyDocumentApi`。查询接口允许使用 `get`，不因为发起网络请求而强制改成 `load`。
- 页面加载流程与接口函数区分：`loadAgreementDocument` 可以调用 `getAgreementDocumentApi`；只有接口函数添加 `Api` 后缀，不扩展到响应数据、类型或普通工具函数。
- 自有类型使用完整业务名称与大驼峰，例如 `AgreementDocument`、`PrivacyDocument`。若请求与响应类型需要区分，使用项目已约定的角色后缀，不能把不同契约合成一个类型来统一名称。
- 在项目整理授权范围内，内部导出改名同步所有导入、再导出和调用方；已发布给外部使用的名称按公共契约处理。
- 文件 `api/doc.ts` 改为 `api/document.ts` 不意味着接口路径 `/staff/doc/agreement` 或响应字段 `docType` 也改名。URL、HTTP 参数、序列化字段和值保持协议规定；仅修改自有代码名称。

推荐命名

```typescript
import { getAgreementDocumentApi } from "@/api/document";
import type { AgreementDocument } from "@/api/document";
```

## 领域值与展示文案

- 接口返回的状态、类型、枚举按后端约定的值码接（`pending` / `"50"` / `done`），不在接口层翻成中文。值码稳定、中文会改 —— 中文翻早了，改文案就要动类型联合、比较判断、映射表键和页面的条件分支。
- 值码到文案的映射集中在接口层的枚举文件里，页面从那里取文案；页面不另写一份中文对照表。
- 比较、判断分支、类型声明、映射表键一律用值码。中文只出现在人读得到的文案里（提示语、按钮文字、标签、空态说明）。
- 展示文案本身用中文是对的；业务数据本身是中文的（地名、部门名、批次名）按中文存，不强行改成值码 —— 那是数据不是状态。只有取值集合固定、会被拿来判断的才是领域值。
- 数字值码在代码里不自解释，给命名常量再引用；英文值码本身可读，直接写字面量。
- 整理时若发现类型声明里是文案联合、比较里是中文文案，报告出来并改成值码，不保留两套写法。
