> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# OnePage：不用终端发布个人主页

[项目说明与源码](https://github.com/rockbenben/onepage)

## 发布第一版

1. 使用仓库模板创建自己的 GitHub 仓库。用户主页仓库名为用户名.github.io。
2. 编辑 src/data/projects.yaml，先只改名字、介绍和一个作品，保留 YAML 缩进。
3. 提交后等待 Actions 构建；首次在 Settings → Pages 选择 Deploy from a branch、gh-pages 和根目录。
4. 打开自己主页，核对姓名、项目链接与分享预览。英文页面若仍为示例内容，同时修改 src/data/projects.en.yaml。
5. 发布后可打开 /edit 填表生成配置，将结果替换至 YAML；不会自动提交仓库变更。

页面异常先查 Actions 日志和 YAML 缩进，不反复调整 Pages 设置。公开配置不应含私人联系方式或密钥。
