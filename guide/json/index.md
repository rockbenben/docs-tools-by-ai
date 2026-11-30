> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# JSON 工具集

七款互补的 JSON 处理工具，覆盖**读取 → 改值 → 加字段 → 跨数据集**的全流程，可在一个页面里接力使用。七款工具都已改为**实时工作台**：粘贴 JSON 后自动发现可操作的字段，左侧配置、右侧预览，改任何选项结果都会立即刷新；定位方式按工具而异——提取、编辑、映射用 JSONPath，插入、互换、匹配按字段名操作。

## 如何选择

| 我要做…                   | 用这个                                                                   |
| ---------------------- | --------------------------------------------------------------------- |
| 从复杂 JSON 自动发现并提取字段     | [**JSON Field Value Extractor**](/guide/json/json-value-extractor.md) |
| 批量加前后缀 / 查找替换 / 整值覆盖   | [**JSON Node Bulk Edit**](/guide/json/json-node-edit.md)              |
| 批量插入新字段（前 / 后 / 首 / 尾） | [**JSON Node Bulk Insert**](/guide/json/json-node-inserter.md)        |
| 排序 JSON 数组（可按字段分组）     | [**JSON Sort & Group**](/guide/json/json-sort-classify.md)            |
| 互换两个字段的值（含缺键策略）        | [**JSON Value Swapper**](/guide/json/json-value-swapper.md)           |
| 跨 JSON 字段复制 / 键映射重构    | [**JSON Field Value Mapper**](/guide/json/json-value-transformer.md)  |
| 按 ID 字段同步两份 JSON 数据集   | [**JSON Match Update**](/guide/json/json-match-update.md)             |
| 把 i18n JSON 翻译成多语言     | [JSON Translate](/guide/translation/json-translate/index.md)（在翻译工具集里） |

## 共同能力

- **浏览器本地处理**：JSON 解析、字段定位、所有编辑操作都在本地完成，原文不上传服务器
- **统一的实时工作台**：输入区支持粘贴或整卡拖入 `.json` / `.txt` 文件；粘贴后自动发现字段 / 数组 / 对象并以芯片列出，点选即建立规则。结果区实时预览，提供 `复制`、`导出`，部分工具还支持 `复制节点`（去掉最外层 `{}` / `[]`）与结果视图切换
- **宽松解析**：兼容 JSON5 写法（注释、尾逗号、单引号、未加引号的键名）；缺少外层 `{}` / `[]` 的片段也会自动尝试包裹
- **路径与字段校验**：路径写错、字段不存在会给出具体提示；部分命中时照常输出有效结果并列出无效路径
- **数字精度提醒**：超过 JavaScript 安全整数范围的整数（如雪花 ID）解析后可能失真，字符串形式的 ID 不受影响；部分工具会在处理前给出提示
- **链式使用**：先用 Extractor 取出关心的字段，再用 Node Bulk Edit 批量改，最后用 Sort & Group 重排——一条流水线下来无需写脚本

:::tip 七款工具都是实时工作台
没有「开始处理」按钮：粘贴 JSON 后自动发现字段并列出芯片，点选即可配置；右侧结果随输入与选项即时刷新，并可切换预览视图、复制或导出。输入区可以整卡拖放文件。
:::

## 典型组合

- **i18n 字典清洗**：Value Extractor 抽出所有 `title` 字段 → 翻译/审校 → Node Bulk Edit 覆盖回去
- **产品库重排**：Sort & Group 按品类分组 + 价格降序 → Node Bulk Edit 批量加促销前缀
- **数据集同步**：从主数据库导出 JSON A、从 CRM 导出 JSON B → Match Update 按 ID 把 B 的最新字段同步到 A
