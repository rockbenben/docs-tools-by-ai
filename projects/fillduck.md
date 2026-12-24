> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# FillDuck：批量填写扩展商店文案

[项目说明与源码](https://github.com/rockbenben/fillduck)

适合维护同一扩展的多语言商店文案；填表不等于提交审核。

## 配置第一个项目

1. 安装 Node.js，Windows 运行 start.bat，macOS/Linux 运行 ./start.sh，打开默认 [http://localhost:4599。](http://localhost:4599。)
2. 新建项目，填写 Chrome/Edge/Firefox 后台链接，准备描述 JSON；Edge 搜索词可另填 JSON，格式见仓库示例。
3. 点击「登录」，在弹出的浏览器正常登录。本地 .auth-profile/ 是敏感会话数据。
4. 先勾选一个商店的少量文案，开始填充。查看日志和实际后台，核对语言与字段后再扩展。
5. 最终逐个平台检查必填项并手动提交。

每个项目独立保存链接和文案，运行前确认当前项目。平台改版或语言未识别时保留日志，不要把其他语言文案写进错误字段。
