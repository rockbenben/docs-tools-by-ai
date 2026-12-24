> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# launchbay：自托管书签与安全备份

[项目说明与源码](https://github.com/rockbenben/launchbay)

## 初始化档案

1. 按仓库 Docker Compose 指南准备数据目录，启动前设置自己的 LAUNCHBAY_ADMIN_TOKEN，Linux/NAS 按说明设目录属主。
2. 打开面板，建立个人档案和 PIN，添加两个非敏感链接，检查分组、图标与打开方式。
3. 为其他人单独建档；管理员令牌、个人 PIN 与 API 令牌权限不同。
4. 从「备份与历史」导出档案，单独保管，先用空白测试档案验证恢复流程。

## 自动化和限制

启用脚本令牌后再用 POST /api/v1/batch，带 expectedRev 防止旧版本写回。名称修复先用 --dry-run。书签为磁盘明文 JSON；HTTP 仅适合可信局域网，公网需要 TLS 与恰当访问控制。档案损坏时先按 rebuild 说明处理，不随意覆盖文件。
