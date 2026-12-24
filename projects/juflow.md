> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# JuFlow：聚合订阅与通知

[项目说明与源码](https://github.com/rockbenben/juflow)

适合集中跟踪多个内容平台。

## 从一条订阅开始

1. 按仓库说明准备 Docker Compose、生成配置并启动服务；不要暴露开发环境数据库端口。
2. 登录，点击侧栏「添加订阅」，粘贴博主主页链接（微信公众号可输入名称）。
3. 先订一个来源，选适当抓取频率，确认出现正确作者与内容，再添加其他订阅或导入 OPML。
4. 在「设置 → 通知」配置企业微信、Telegram 或邮件；先验证一个来源，再设置免打扰。

## 失败与账号安全

需要 Cookie 的平台应在自己的浏览器正常登录后配置。Cookie 是敏感凭据，只使用可信服务器。单来源失败先查链接、登录、平台限制和抓取频率；多个来源同时停止再查 worker 与调度服务。管理员安装社区插件需核查代码；后台抓取按说明重启 worker。OPML 是订阅清单，不等于全文或凭据备份。
