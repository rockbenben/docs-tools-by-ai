> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# WindowShuttle: move windows across displays and undo

[Project README and source](https://github.com/rockbenben/WindowShuttle)

## Check your displays first

1. Open the display map and choose Identify screens. Confirm the desktop's primary screen and layout match the physical arrangement.
2. Try Ctrl+right-button drag toward another display on a disposable test window; inspect its size and position.
3. Use Ctrl+Alt+2 to undo and confirm the previous position is restored.
4. Then try Ctrl+Alt+1 to swap entire displays. This moves groups of windows, not just the active one. Do not use it to move a single window.

Mouse gestures target the window under the pointer when pressed; hotkeys, tray menus and CLI target the foreground window. Check shortcut conflicts and scaling on different DPI displays. If a window moves incorrectly, identify display positions again rather than repeatedly swapping.
