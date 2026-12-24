> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# Json2Card：从 JSON 生成可分享卡片

[项目说明与源码](https://github.com/rockbenben/json2card)

适合对话、语录、更新日志或 FAQ。

## 先生成一个样例

安装 Docker 后运行：

```bash
docker run -d -p 3000:3000 ghcr.io/rockbenben/json2card:latest
```

打开 [http://localhost:3000，导入记录：](http://localhost:3000，导入记录：)

```json
[["问","如何开始？"],["答","先做一个小样例。"]]
```

选择比例和预设，确认文字完整，再下载多张 PNG 或拼接长图。普通对象数组可用字段映射选择标签和文本。

## 自动化和限制

POST /api/generate 接受 data 和 config，输出 ZIP；POST /api/generate-long 输出单张 PNG。请求格式及示例见项目 README。只渲染文本，图像和文件附件会跳过，并非完整 Markdown 网页渲染。自托管时数据发往你运行的服务；公开前配置限流及访问控制。如果渲染失败，检查 Chromium 和字体。
