> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# 数据批处理

[打开工具](https://tools.newzone.top/zh/data-batch)。用于从电子表格文本中去重、抽取列、生成一批带前缀的链接，不是整套 Excel 编辑器。

## 示例：按 ID 去重，提取任务

将以下 CSV 粘贴到输入区（也可导入 CSV、TSV、TXT）：

```csv
ID,Status,Task
1001,Pending,Plan draft
1001,Pending,Old draft
1002,Approved,Publish
1002,Approved,Review
```

1. 选择逗号分隔，开启跳过表头，目标列选第 3 列。表格检测错误时手动切换 Tab 或逗号；带逗号的 CSV 单元格用双引号包裹。
2. 选第一列去重，保留每个 ID 首次出现的行，结果为 Plan draft 和 Publish。如果改为完整行去重，这四行都不同。
3. 查看保留、重复和跳过数量；预览仅展示有限的行与列，导出依据实际处理结果。
4. 设置文本前缀或链接前缀，核对生成的链接使用第一列而不是目标列。不要把前缀生成的字符串直接当成已验证链接。

## 去重规则

- 第一列：相同 ID 只保留首行。
- 前两列：第一、二列组合相同只保留首行。
- 完整行：所有列相同才去重。
- 审核状态：第 2 列恰好为 Approved 时，以前两列及目标列组合去重；其余按前两列去重。不是自动判断审核结果。

提取会跳过不存在或为空的目标列值。复制或导出前核对分隔符、表头、目标列、规则和输出数量。
