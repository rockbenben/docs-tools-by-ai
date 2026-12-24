> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# QuickText：常用片段与复用模板

[项目说明与源码](https://github.com/rockbenben/QuickText)

## 第一次使用

1. 启动 Windows 托盘程序，在管理器新增分类和片段，设置名称、正文、便于记忆的缩写。
2. 回到测试用文本编辑器，光标放在输入处，呼出面板，搜索名称或拼音并回车。
3. 需要时按条目启用变量和缩写扩展。先试一个占位符，检查最终正文；不必对所有条目启用。
4. 在输出方式选择直接粘贴或仅复制，按需保留原剪贴板。如果目标应用不接收粘贴，尝试仅复制。

## 数据与恢复

默认目录为“我的文档 / QuickText”，可在设置中更改。备份整个目录（index.json、分类文件、trash.json、images/），不只备份正文。误删先查回收站；索引读取失败时不要继续写入。缩写冲突先在管理器检查，必要时暂停自动扩展。
