> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# minday：第一条记录、备份与恢复

## 先用上

按[项目部署说明](https://github.com/rockbenben/minday#快速开始)运行 Docker Compose，设置 APP_PASSWORD；登录后在设置里配置模型。未配置 AI 时记录仍可入库等待处理。写一条简单待办，核对模型生成任务卡、提醒和时区。定时简报依赖服务进程，容器停止不会发送。

## 备份演练

1. 确认是命名卷还是宿主机挂载目录，在测试实例记一条易找到的笔记。
2. 停止容器并确认已停。用命名卷时可运行：

```bash
docker compose stop minday
docker compose cp minday:/app/data ./minday-backup
docker compose start minday
```

备份路径应尚不存在。宿主机挂载则复制完整目录；如有 app.db-wal 与 app.db 一并保留。运行中不能直接拷贝数据库文件作为一致备份。

3. 将备份的副本放入独立测试卷，使用不同端口、先隔离外网及通知，核对测试笔记和已有记录。
4. 确认恢复后再考虑生产恢复，不要让两个实例同时写入同一 SQLite 数据库。

备份可能含密钥、令牌与个人记录，不上传问题帖。
