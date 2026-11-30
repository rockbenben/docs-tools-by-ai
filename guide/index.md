> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# Tools By AI

:::tip 一句话介绍
[Tools By AI](https://tools.newzone.top/zh) 是一套**完全免费、浏览器本地运行**的在线工具集，覆盖翻译、文本处理、JSON 处理与数据转换。所有数据在你的浏览器里完成处理——敏感内容不会上传到服务器。
:::

## 工具一览

### 🌍 翻译工具

字幕、Markdown、JSON i18n 三种格式专用翻译，共享同一套翻译接口池（经典机器翻译 API 加大语言模型），覆盖 130+ 语言。

- [**Subtitle Translator**](/guide/translation/subtitle-translator.md) — SRT / ASS / VTT / LRC 字幕，时间轴对齐、双语输出
- [**MD Translator**](/guide/translation/md-translator.md) — Markdown 翻译，保留代码块、LaTeX、Front Matter
- [**JSON Translate**](/guide/translation/json-translate.md) — i18n JSON，按 key 选择翻译范围、key 映射

[→ 进入翻译工具集](/guide/translation.md)

### 📝 文本工具

八款互补的纯文本处理工具，覆盖**格式转换 → 内容清洗 → 分段切片 → 合并拼接 → 差异核对 → 通用文本操作 → 表格批处理**。

- [**中文转换**](/guide/text/chinese-conversion.md) — 简繁体、台湾 / 香港地区词
- [**小说排版整理**](/guide/text/novel-processor.md) — 网文 TXT 排版、去广告、章节修复
- [**文本分割**](/guide/text/text-splitter.md) — 按符号 / 字数 / 段落切分
- [**文本拼接**](/guide/text/text-joiner.md) — 多列按模板合并成 CSV / SQL / JSON
- [**格式批量生成**](/guide/text/brace-expander.md) — 一行模板展开成完整清单，语法照抄 bash
- [**文本对照**](/guide/text/text-diff.md) — 双栏 diff，定位首处差异，导出 .patch
- [**多功能文本处理**](/guide/text/text-toolbox.md) — 正则匹配、去重、批量加前后缀、行操作
- [**数据批处理**](https://tools.newzone.top/zh/data-batch) — 表格实时去重、按列提取、表格预览（暂无独立指南）

[→ 进入文本工具集](/guide/text.md)

### 🔧 JSON 工具

七款互补的 JSON 处理工具，覆盖**读取 → 改值 → 加字段 → 跨数据集**，全部采用实时工作台：粘贴 JSON 自动发现字段，边配置边预览。

- [**JSON Value Extractor**](/guide/json/json-value-extractor.md) — 读取：自动发现字段并提取，内置多种输出格式
- [**JSON Node Edit**](/guide/json/json-node-edit.md) — 改值：批量加前后缀、替换、覆盖
- [**JSON Node Inserter**](/guide/json/json-node-inserter.md) — 加字段：在对象前后 / 首尾批量插入新字段
- [**JSON Match & Update**](/guide/json/json-match-update.md) — 跨集同步：按 ID 字段合并两份数据

[→ 进入 JSON 工具集（共 7 款）](/guide/json.md)

## 界面速览

2026 年 11 月改版后，全站换成统一的 Craft Studio 界面，几个跨工具通用的入口值得先认识：

- **首页仪表盘**：工具按翻译 / 文本处理 / JSON 处理 / 数据转换分组展示，可搜索、收藏常用工具，并显示最近使用记录
- **顶部导航与快速跳转**：导航栏按分组收纳全部工具；按 `/` 或点搜索框可打开命令面板，直接搜工具名或格式（如 SRT、Markdown、JSON）
- **统一工具页**：每个工具都是同一套结构——面包屑 + 标题与一句话说明 + 「使用说明」（回到本文档）+ 工作台 + 常见问题 + 相关工具
- **整卡拖放上传**：把文件拖到上传区整张卡片上即可，支持多文件批量处理
- **翻译工具的统一工作台**：三个翻译工具共用同一套「翻译服务设置」、本地翻译历史与耗时明细；切换工具不用重新配置引擎

## 三步上手

1. **不需要注册**：所有工具都是免费 + 纯前端，打开就能用
2. **不需要 API Key**（翻译工具）：默认走免费的 GTX 接口，想要高质量可在工具页的「翻译服务设置」中切到 DeepSeek / Claude / GPT 等接口并填入密钥
3. **数据不出本机**：API Key 和翻译缓存都只存在浏览器 localStorage / IndexedDB

***

## 设计理念

> AI 时代已经来临，每个人都能定制属于自己的专属工具。

我非常喜欢用 AI 来编写工具或脚本，但老实说，我对目前 AI 的能力仍持保留态度。它确实能够协助我们完成一些基础、重复性的任务，但要达到理想效果，往往还差一截。

因此，我更倾向于将 AI 作为**构建工具的辅助角色**，而不是完全交由它独立完成任务。如今流行的"AI 智能体"概念，本质上也是将多个 AI 工具组织成一个工作流，其核心仍然是人为设定明确的流程。

我更喜欢的方式是：将具体任务"工具化"。借助 AI 的能力，开发出一个个可控、可用的独立工具，确保每一步流程都符合预期。

[Tools By AI](https://tools.newzone.top/zh) 正是基于这一理念而构建的。它利用 AI 辅助编程的方式，把灵感变成可以落地的实用工具。而本文档，正是对这些工具的使用方法与实现逻辑的详细说明。
