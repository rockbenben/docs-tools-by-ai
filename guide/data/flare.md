> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# Flare 书签转换

[打开书签转换器](https://tools.newzone.top/zh/data-parser/flare)。把浏览器导出的书签 HTML 转为 Flare 使用的 YAML 条目，也可转换已有的 App/Bookmark 条目。

## 先导出、再转换

1. 在浏览器书签管理器导出 HTML，先保留原始文件。将一个小文件或几条书签粘贴/导入。
2. 输出选择 App 或 Bookmark。App 生成 desc，Bookmark 生成 category；后者须填写目标分类 ID。
3. 预览 YAML，核对名称、链接、图标及分类。若输入含嵌套文件夹，工具不会按原层级重建分类，建议分批转换并手动分配。
4. 先在 Flare 测试配置中导入几个条目，再替换正式配置。确认链接可打开，名称中的引号、冒号等没有破坏 YAML。

## 两种格式之间转换

例如已有 App 记录：

```yaml
- name: Demo
  link: https://example.com
  icon: Demo
  desc: Test entry
```

转换 Bookmark 时将 desc 改为所选 category；反向转换时用名称作为 desc。原描述或分类信息不会双向无损保留。备份原 YAML，转换后核对实际目标配置，不直接覆盖。
