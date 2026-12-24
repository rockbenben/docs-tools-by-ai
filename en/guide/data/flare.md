> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Flare bookmark converter

[Open the bookmark converter](https://tools.newzone.top/en/data-parser/flare). Convert browser bookmark HTML into Flare YAML entries, or convert existing App/Bookmark entries.

## Export and convert

1. Export HTML from the browser's bookmark manager and retain the original. Import or paste a small file or a few bookmarks.
2. Select App or Bookmark. App generates desc; Bookmark generates category and requires the target category ID.
3. Preview the YAML and inspect names, links, icons and category. Nested folder structure is not reconstructed; process separate groups and assign categories manually.
4. Import a few records into a test Flare configuration before replacing production data. Verify links and YAML punctuation such as quotes and colons.

## Convert between formats

For example, an existing App entry:

```yaml
- name: Demo
  link: https://example.com
  icon: Demo
  desc: Test entry
```

Converting to Bookmark replaces desc with the chosen category. Converting back uses the name as desc. Original descriptions and categories are not preserved losslessly in both directions. Back up existing YAML and review destination configuration before replacing it.
