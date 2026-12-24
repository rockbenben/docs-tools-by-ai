> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# 飞书 / Lark：批量导出和备份验收

## 第一次导出

1. 按[扩展说明](https://github.com/rockbenben/feishu-lark-batch-export)选两篇有权限的文档，其中一篇带图。不从整个知识库起步。
2. 勾选父文档会连带子文档；按 Alt 点击只作用于该条。半选表示只选了后代，不代表父文档也会导出；禁用类型无法导出。
3. 选 Markdown 导出，多个文件自动 ZIP，单个文件单独下载。解压后检查正文，断网打开带图文档确认本地图片可加载。
4. 查日志中的失败项，核对权限和来源后重新导出。停止时已导出部分仍会打包。

## 增量备份

可按修改时间勾选近 7/30/90 天文档。保留原始 ZIP 并按日期分目录，避免直接覆盖前次解压结果。文档标题、图片变化时核对实际引用和内容。扩展依赖当前浏览器登录与文档权限，不是服务端完整知识库备份。
