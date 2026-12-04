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
