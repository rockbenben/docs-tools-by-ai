> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# ReflowPDF: mobile reading, column splitting and offline HTML

[Open the tool](https://pdf.newzone.top/en/) · [Project documentation](https://github.com/rockbenben/reflowpdf).

## Choose by goal

| Goal                             | Tool                                     | Limit                                                 |
| -------------------------------- | ---------------------------------------- | ----------------------------------------------------- |
| Read papers or reports on mobile | Auto adapt; start with magnified reading | Text reflow may change layout; scans are not OCR      |
| Trifold or multi-column layout   | Column split                             | Cross-column titles or images may be cut              |
| Read offline in a browser        | PDF to HTML                              | Image-based body text is not searchable or selectable |

The first auto-adapt run downloads an approximately 36 MB engine. The other two tools do not require it.

## Example: split a two-page trifold into six pages

1. Download the trifold example from the [quick start](https://github.com/rockbenben/reflowpdf#quick-start) and drop it into the tool.
2. Choose Column split → 3 columns, separate odd and even pages, and set C → A → B for odd pages and A → B → C for even pages. Adjust cut lines.
3. Confirm the cover comes first and numbers 01–06 are in order before downloading.
4. For mixed layouts, use specified pages or keep whole pages. Priority: keep whole page > specified pages > odd/even > default. Recheck cut lines and page rules after changing files.

## Batch and offline reading

Choose multiple PDFs with shared settings, preview representative files and check ranges and failures. After conversion or splitting, export to HTML as a standalone file or ZIP as needed. The offline reader supports page navigation, contents, fit width/original size and display modes. Dark mode does not make scans searchable. Processing is local; open the actual offline artifact to verify order, images, navigation and readability.
