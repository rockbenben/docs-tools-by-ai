> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# ReflowPDF：手机阅读、分栏裁切与离线 HTML

[打开工具](https://pdf.newzone.top/zh/) · [项目说明](https://github.com/rockbenben/reflowpdf)。

## 按需求选择

| 目标         | 工具          | 边界                   |
| ---------- | ----------- | -------------------- |
| 手机看论文、报告   | 自动适配，先试放大阅读 | 文字重排可能改变布局；扫描件并非 OCR |
| 三折页、多列版面   | 分栏裁切        | 跨栏标题、大图可能被切开         |
| 无网络时用浏览器阅读 | PDF 转 HTML  | 图片版正文不能搜索或复制         |

首次自动适配需下载约 36 MB 引擎；另外两种不用等待该引擎。

## 实例：把三折页拆成六页

1. 从[快速开始](https://github.com/rockbenben/reflowpdf#quick-start)下载两页三折页样例并拖入。
2. 选「分栏裁切 → 3 栏」，开启奇偶页分开设置。奇数页 C → A → B，偶数页 A → B → C；拖动裁切线。
3. 检查封面第一张、数字 01–06 连续，再下载 PDF。
4. 混排时可用「指定页码」覆盖默认栏数或保留整页；优先级为保留整页 > 指定页码 > 奇偶页 > 默认方案。换文件后核对裁切线与页码规则。

## 批量导出与离线阅读

批量选择 PDF 并使用同一设置，先预览典型文件，核对页码范围和失败记录。可在转换/裁切后选择「导出为 HTML…」，根据需要单文件 HTML 或 ZIP；离线阅读器支持跳页、目录、适合宽度/原始大小与显示模式。深色模式不会让扫描文字变成可搜索文本。输出全部本地处理；导出后请用实际离线文件检查页序、图片、跳转和可读性。
