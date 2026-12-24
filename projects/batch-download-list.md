> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# 批量下载：从模板到链接清单

## 生成清单

用[格式批量生成](/guide/text/brace-expander.md)输入纯链接模板：

```text
https://example.com/report-{001..003}.pdf
```

示例仅核对清单，不需实际下载。检查第一/最后一条和数量。纯链接逐行粘贴进 [Native Batch Downloader](https://github.com/rockbenben/native-batch-downloader)。若输出是「编号,链接」，保存 CSV 再导入；编号不用于命名，链接含逗号或分号时整个链接单元格加双引号。

## 先验证再扩展

1. 使用自己有权访问的文件直链，先在浏览器登录目标网站。普通网页 URL 不等于文件直链。
2. 先导入两三条，观察下载目录、文件类型和批次面板。确认文件可打开，再增大批量。设置合理间隔，尊重站点限制。
3. 弹窗关闭后任务仍可继续，在批次面板暂停、看失败原因或重试失败项。登录过期、HTML 页面代替文件时先修正链接和登录状态，不盲目重试。浏览器安全提示需由用户确认。
