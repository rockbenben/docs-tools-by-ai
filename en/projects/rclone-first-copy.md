> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Rclone Deck: preview before copying

Use this when copying a local folder to cloud storage for the first time or reviewing differences between existing folders.

## Verify connection and direction

1. Install rclone and configure the remote with rclone config. The dashboard does not create new remote credentials. If the backend fails, set rclone's absolute executable path and restart.
2. Create two test folders with source-only files, destination-only files, and files with the same name but different contents.
3. Create a location pair, choose Copy (keep extra destination files), verify direction and scope, then preview differences.
4. Verify additions and differences before running. Inspect results and logs. Destination-only files should remain; same-name files can be overwritten, so back up old versions.

## When to sync

One-way synchronization deletes extra destination files; it is not copy. Generate a deletion list first and review scope and direction. Comparison ordinarily uses filenames, sizes and modification times. For stricter content verification, configure check_by_hash as documented; expect slower checks. Restart after configuration changes. See the [project quick start](https://github.com/rockbenben/rclone-deck).
