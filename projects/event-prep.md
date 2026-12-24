> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# EventPrep：从议程到行前清单

[项目说明与源码](https://github.com/rockbenben/event-prep)

## 参加活动

1. 打开[在线站点](https://event.newzone.top/)，选择活动，核对日期、会场和时区。
2. 展开议程和推荐路线，找出必参加环节，处理同一时间段的冲突。
3. 勾选行前事项；门票、交通和临时变动以主办方公告为准。
4. 清单和阅读状态存当前浏览器，换设备不会自动同步。

## 维护活动

在本地项目安装依赖后执行：

```bash
npm run new -- 2026-11-example --title "Example Event"
npm run build
npm run preview
```

编辑生成的 `content/<slug>/event.md`，填入有来源的日期、会场和议程，保留结构。不把门票二维码、手机号或证件写入公开 content/。站点是静态快照，不提供主办方的实时变动通知。
