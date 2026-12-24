> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# StashBay: stage files and write back safely

[Project README and source](https://github.com/rockbenben/stashbay)

## Ordinary file staging

1. Start the Windows app and use Win+Alt+S to open the shelf.
2. Select files in Explorer and press the shortcut again or drag in. Staging creates content snapshots, not symlinks to original paths.
3. Drag to the target window or select a directory in the workbench. Check whether paths are preserved, filenames only, or flattened.

## Write to another Git branch

1. Stage the files you need, note the original branch and directory, and inspect uncommitted changes before switching.
2. Preview writeback paths and conflicts on the target branch. Ask before overwriting.
3. Check operation history. Retry failed items only; restore overwritten files from the saved backup if needed.
4. Check Git status and confirm changes before committing. Snapshots do not replace Git history or full repository backups.

If a target is locked, save and close the relevant application before retrying.
