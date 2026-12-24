> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# 办事师爷：从随手记到可执行待办

[项目说明与源码](https://github.com/rockbenben/shiye)

## 第一次用

Windows 双击启动.cmd，macOS/Linux 使用对应启动脚本；环境要求和停止方法见项目说明。

1. 写一条明确任务，例如「明天上午给客户回邮件」。
2. 检查 AI 拆出的标题、时间与来源。群青表示 AI 推断或建议，不等于已确认，独立核对截止时间。
3. 在「今天」或「按来源」中找回任务，改期、提醒、完成；多选相关任务可批量操作。
4. 设置一个几分钟后的测试提醒，核实运行环境及其时区，再设重要提醒。

## 自托管和数据

Docker 的 SHIYE_ADMIN_TOKEN 与 SHIYE_DEVICE_TOKEN 分开设置，配置时区，确保同一 data/ 只有一个服务写入。局域网、配对设备按仓库部署指南操作。测试模型调用、记录保存、提醒送达是三个环节，先用非敏感任务验证。
