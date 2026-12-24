> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Data batch processor

[Open the tool](https://tools.newzone.top/en/data-batch). Deduplicate spreadsheet text, extract columns and generate prefixed links; this is not a full Excel editor.

## Example: deduplicate by ID and extract tasks

Paste the CSV below (CSV, TSV and TXT import also supported):

```csv
ID,Status,Task
1001,Pending,Plan draft
1001,Pending,Old draft
1002,Approved,Publish
1002,Approved,Review
```

1. Choose comma delimiter, skip the header and select column 3. Switch between comma and tab if detection is wrong; quote CSV cells containing commas.
2. Deduplicate by first column. The first row for each ID remains: Plan draft and Publish. Full-row deduplication keeps all four because they differ.
3. Inspect kept, duplicate and skipped counts. Preview displays limited rows and columns; export uses the processing result.
4. Set text or URL prefixes. URL generation uses column one, not the target column; generated strings are not verified links.

## Rules

- First column: first occurrence of each ID.
- First two columns: first occurrence of their combination.
- Full row: duplicates only when all columns match.
- Approval status: if column two is exactly Approved, the key includes the first two columns and the extraction column; otherwise it uses the first two. This is not an automatic approval decision.

Missing or empty extraction values are skipped. Verify delimiter, header, selected column, deduplication mode and counts before copying or exporting.
