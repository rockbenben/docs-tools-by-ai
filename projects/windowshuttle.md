> For AI agents: the complete documentation index is available at /llms.txt, the full documentation bundle is available at /llms-full.txt.

# WindowShuttle：多屏换位与撤销

[项目说明与源码](https://github.com/rockbenben/WindowShuttle)

## 先核对屏幕

1. 打开程序的屏幕地图，点击「屏幕序号」，确认 Windows 检测的主屏与实际排列。
2. 在非关键测试窗口使用 Ctrl+右键划向目标屏，检查窗口大小和所在位置。
3. 用 Ctrl+Alt+2 撤销，确认能回到上一位置。
4. 再尝试 Ctrl+Alt+1 整屏互换：这会移动一组窗口，不只是当前窗口。仅想移动一个窗口时，别用整屏互换。

鼠标手势认按下瞬间光标指着的窗口；热键、托盘菜单和命令行认前台窗口。改快捷键前检查冲突；不同 DPI 下观察缩放与实际可用工作区。若窗口没移动或屏幕不对，先重新识别屏幕排列，而不是连续执行整屏互换。
