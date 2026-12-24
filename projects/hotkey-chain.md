> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# Hotkey Chain：从单个动作到自动化流程

[项目说明与源码](https://github.com/rockbenben/hotkey-chain)

[安装扩展](https://chromewebstore.google.com/detail/hotkey-chain/kcinhmiihahdgckoonemglanjpggdldb)。

## 建立第一条链

1. 打开选项页，选简单模板（例如复制网页信息），或新增链。
2. 动作按执行顺序排列，先手动运行，核对当前页面、选中内容和输出。
3. 绑定默认链快捷键 Ctrl+Shift+H 或其他快捷键；升级后没反应，到 chrome://extensions/shortcuts 确认绑定的是「执行默认动作链」而非「激活扩展程序」。
4. 测通后才启用定时或网址自动运行，先限定具体网址。

## 变量和分支

前序输出可通过 `{output}` 或 `{prev.output}` 引用。条件可停止或转入备选链；成功后串联、失败回退及 passOutput 可构建多步流程。清理数据、修改网页等动作设置确认，先从小范围验证。浏览器权限对应可用动作；AI 请求按所选模型费用及隐私政策运行。
