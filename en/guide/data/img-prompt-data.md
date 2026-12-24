> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# IMGPrompt tag-data builder

[Open the data builder](https://tools.newzone.top/en/data-parser/img-prompt). It prepares custom prompt-tag libraries, not generated images. For importing and using them in IMGPrompt, see its [separate official documentation](https://prompt.newzone.top/en/guide/data).

## Verify column order with a small sample

Import TXT, TSV, CSV or JSON, or paste grouped text:

```text
[Landscape / Weather]
misty mountains: Mist-covered mountains
clear sky: Clear sky
misty mountains: Foggy peaks
```

1. Confirm prompt-first column order, or switch it if your input begins with the display label.
2. A section header supplies object and attribute. Ungrouped entries use current defaults; pin a group before changing defaults for the next one.
3. Inspect tag preview and JSON view. Deduplication uses displayName; decide which translation to keep explicitly if labels differ. Review comma normalization and missing-category warnings.
4. Export JSON and import a small sample into IMGPrompt to verify tags, grouping and displayed labels.

## Output requirements

Each tag requires displayName, object and attribute; langName is the display label and description/preview are optional. Full-width commas and whitespace around ASCII commas trigger validation; inspect meaning after normalization. IMGPrompt's local tag library has a 2 MB file limit; divide larger libraries into groups. Verify remote preview URLs and use only images you have rights to use.
