> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# StashBay：文件中转与安全写回

[项目说明与源码](https://github.com/rockbenben/stashbay)

## 普通文件中转

1. 启动 Windows 程序，Win+Alt+S 唤出搁架。
2. 在资源管理器选择文件，再按同一快捷键或拖入搁架。暂存是内容快照，不是源路径的符号链接。
3. 拖到目标窗口或在工作台选择目标目录。检查目录结构是否保持、仅文件名或拍平。

## Git 分支写回

1. 暂存需带走的改动文件，记录原分支和源目录；切换分支前检查未提交改动。
2. 在目标分支预览写回路径与冲突；先询问而非直接覆盖。
3. 执行后查操作历史；部分失败只重试失败项，需撤回覆盖时用历史备份恢复。
4. 通过 Git status 检查最终改动，确认再提交。文件快照不能替代 Git 历史和完整仓库备份。

被占用的目标文件先保存并关闭相应应用，然后重试。
