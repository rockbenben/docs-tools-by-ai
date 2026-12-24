> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Feishu / Lark: verify batch exports and backups

## First export

1. Follow the [extension instructions](https://github.com/rockbenben/feishu-lark-batch-export) and select two authorized documents, one containing images. Do not start with the entire knowledge base.
2. Selecting a parent includes its children; Alt-click selects only that entry. A partial check means descendants are selected; the parent itself is not exported. Disabled types cannot be exported.
3. Export Markdown. Multiple documents are bundled into ZIP; one downloads directly. Extract and check text, then open the image document offline to confirm local assets load.
4. Inspect failed items and their source URLs before retrying. Stopping a run retains completed exports.

## Incremental backup

Select documents modified in the last 7/30/90 days. Keep original ZIPs and separate dated folders instead of overwriting previous exports. Verify actual references and content when titles or images change. The extension relies on the browser's login and document permissions, not a server-side full knowledge-base backup.
