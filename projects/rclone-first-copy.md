> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# Rclone Deck：先预览，再复制

适合首次把本地目录复制到云端，或两端都有文件时核对会改动什么。

## 验证连通和方向

1. 安装 rclone，用 rclone config 配置远端；面板不能创建新的远端凭据。后台启动失败时在设置里填写 rclone 的绝对路径并重开。
2. 在两个测试目录准备源端独有、目标端独有、同名内容不同的文件。
3. 添加位置配对，选择「复制（保留目标多余文件）」，检查方向与范围，点「看差异」。
4. 核对新增项和同名差异后执行。查看运行结果和日志，验证目标独有文件仍保留；同名文件可能被覆盖，先备份旧版。

## 何时同步

单向同步会删除目标多余文件，不是复制。选择后先生成删除清单并核对范围和方向。预览默认按名称、大小、修改时间比较；如需更严格内容检查，按项目说明配置 check_by_hash，速度可能下降。改变配置需重开。详见[仓库快速开始](https://github.com/rockbenben/rclone-deck#快速开始)。
