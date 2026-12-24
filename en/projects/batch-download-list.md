> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Batch downloading: from template to a link list

## Generate a list

Enter a pure link template in [Brace Expander](/en/guide/text/brace-expander.md):

```text
https://example.com/report-{001..003}.pdf
```

This is only an example for checking the list. Verify the first/last links and count. Paste one direct link per line into [Native Batch Downloader](https://github.com/rockbenben/native-batch-downloader). For index,URL output, import CSV instead; the index is not a filename, and URL cells containing commas or semicolons need quoting.

## Validate before expanding

1. Use direct file links you are authorized to access, signing in normally where required. A web page URL is not a direct file link.
2. Import two or three links first. Verify download location, file type and batch status before increasing the workload. Use suitable intervals and respect site limits.
3. Downloads can continue with the popup closed. Use the batch dashboard to pause, inspect failures or retry failed items. Fix expired login or HTML returned instead of a file before retrying. Browser safety prompts require user confirmation.
