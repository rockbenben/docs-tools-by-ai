> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# JSON 字段值映射

[JSON 字段值映射](https://tools.newzone.top/zh/json-value-transformer) 把 JSON 中某个字段的值复制到**同一条记录**的目标字段，支持 JSONPath 批量定位。目标字段必须已存在，工具不会创建新字段。

![JSON 字段值映射界面](/img/json-value-transformer-zh.webp "JSON 字段值映射使用界面")

## 适用场景

- **多语言模板**：把 `en.prompt` 复制到各语言字段，再交给翻译补全
- **数组批量填充**：`items[*].en` → `items[*].ja`，逐条记录对应复制
- **结构重组**：把值迁移到另一套已有字段名下

## 使用步骤

### 1. 输入 JSON

粘贴 JSON 内容，或把 `.json` / `.txt` 文件拖入上传区。顶层需要是对象或数组。

### 2. 选择模式

- **自定义映射**：逐行填写原字段、目标字段，可 `添加映射` / `删除映射`
- **预设模板 · AIShort**：一键把 `en.prompt` 复制到 11 个语言字段（下表）；选中后配置区会列出目标字段名，目标字段必须已存在

### 3. 填写映射

- 字段用 JSONPath 表达，如 `en.prompt`、`items[*].en`
- 原字段可写裸字段名（递归匹配）或以 `$` 开头的绝对路径
- 输入时会提示当前 JSON 的字段路径，点选填入

### 4. 开始处理

点「开始处理」，结果区可 `复制` / `复制节点` / `导出`（JSON 文件）。

## 配对规则

- **按同一条记录配对**：同一父对象内的原字段与目标字段逐条对应；数组按 `[*]` 的记录身份配对，不会跨记录错配
- 对象/数组值会被深拷贝后再写入，避免多条映射相互影响
- 输入、输出节点数量无法一一对应时，按可对应的部分处理，并提示「部分输入与输出节点数量不一致」

## 预设模板明细

预设模式自动配置以下映射关系：

- `en.prompt` → `ar.prompt`（阿拉伯语）
- `en.prompt` → `bn.prompt`（孟加拉语）
- `en.prompt` → `de.prompt`（德语）
- `en.prompt` → `es.prompt`（西班牙语）
- `en.prompt` → `fr.prompt`（法语）
- `en.prompt` → `hi.prompt`（印地语）
- `en.prompt` → `it.prompt`（意大利语）
- `en.prompt` → `ja.prompt`（日语）
- `en.prompt` → `ko.prompt`（韩语）
- `en.prompt` → `pt.prompt`（葡萄牙语）
- `en.prompt` → `ru.prompt`（俄语）

## 注意事项

:::warning 目标字段必须已存在
本工具不会创建字段。目标路径匹配不到时提示「目标字段无效（目标字段必须已存在）」；需要新增字段请先用 [JSON 节点批量插入](/guide/json/json-node-inserter.md)。
:::

- **原字段/目标字段为空**：提示「原字段和目标字段不能为空」
- **路径语法错误**：提示「路径或键名无效」
- **顶层类型不对**：顶层既不是对象也不是数组时提示「JSON 格式错误」
- **数字精度**：JSON 数字按浮点数解析，超过安全整数范围的整数（如雪花 ID）在输出时可能失真，处理前会给出提醒
- **性能**：大文件优先用上传区拖入，避免把超长文本粘进文本框；所有处理都在浏览器本地完成
