> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# IMGPrompt 数据生成

[打开数据生成器](https://tools.newzone.top/zh/data-parser/img-prompt)。用于整理自定义提示词标签库，不是生成图像工具。IMGPrompt 的使用和词库导入请参阅[独立官方文档](https://prompt.newzone.top/zh/guide/data)。

## 用小样例校验列顺序

可导入 TXT、TSV、CSV、JSON，也可以粘贴分组文本，例如：

```text
[风景 / 天气]
misty mountains: 雾中山峦
clear sky: 晴空
misty mountains: 雾山
```

1. 确认列顺序为提示词优先（自有数据若是译名优先，切换列顺序）。
2. 分组标题提供对象和属性；未分组的条目用当前设置，也可固定分组后再切换下一个分类。
3. 查看标签预览与 JSON 视图。按提示词 displayName 去重；若相同提示词的译名不同，先决定保留哪些。检查自动修逗号及缺失分类提示。
4. 导出 JSON，再在 IMGPrompt 导入少量样例确认标签、分类及展示语言。

## 输出要求

每个标签需有 displayName、object、attribute。langName 为显示译名；description、preview 可选。英文提示词中全角逗号和逗号周围空格会触发格式校验；自动规范化后也要核对含义。IMGPrompt 本地标签文件有 2 MB 限制，较大的库建议先分组拆分。含远程图片预览地址时注意链接可访问性；请勿上传无权使用的图片。
