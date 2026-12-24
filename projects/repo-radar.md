> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# Repo Radar：用看板整理多仓库工作

[项目说明与源码](https://github.com/rockbenben/repo-radar)

## 从扫描开始

1. 下载[发行版](https://github.com/rockbenben/repo-radar/releases)，添加多个仓库所在的上级目录。
2. 查看告警：未提交、未推送、落后远端、遗留 stash 与游离 HEAD 不等价。先选「未提交」或「未推送」保存为视图。
3. 点仓库卡片看当前分支、工作区和差异；打开编辑器处理自己的改动，避免一键丢弃。
4. 需要远端 PR/Issue/CI 时配置本机 gh 并按需刷新。缓存结果可能过时。
5. 批量 fetch/pull/push 前核实每个选中仓库与分支；尤其确认 push 目标和范围。工作记录可按时间和作者导出为 Markdown。

清单导出用于重建看板，不备份仓库文件。配置和缓存详见[配置参考](https://github.com/rockbenben/repo-radar/blob/main/docs/configuration.md)。
