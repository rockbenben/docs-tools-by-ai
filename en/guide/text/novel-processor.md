> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Chinese Novel Formatter

[Chinese Novel Formatter](https://tools.newzone.top/en/novel-processor) is a one-stop cleanup tool built for web novels, e-books, and other long-form text. It auto-repairs formatting issues, strips ads, normalizes chapter titles, reorders by chapter index, and optionally does Trad/Simp conversion — turning chaotic novel text into something clean and readable.

![Chinese Novel Formatter interface](/img/novel-processor-en.webp "Chinese Novel Formatter interface")

## What problems does it solve?

Typical pain points with downloaded novels:

- **Messy layout**: paragraphs not separated, chapters running together, scattered blank lines
- **Ad watermarks**: downloader stamps, group-promotion lines, "split-volume reading" markers
- **Inconsistent format**: mixed Trad/Simp, full-width vs half-width chaos
- **Broken line wrapping**: sentences split mid-line, paragraphs broken at the wrong spots
- **Chapter ordering**: scrambled tables of contents, chapter titles without line breaks

## Page layout

Two columns (roughly 14 : 10 on wide screens):

- **Left**: input area (upload + text box), the **Start processing** button, Chapter split / Chapter reorder shortcuts, batch progress and the result card
- **Right**: a **Configuration** card (Paragraph layout / Chapter handling / Advanced settings collapsible sections, with Reset defaults at the top right) and a **Custom replacements** card (Trad/Simp conversion plus rule management)

## Left column: input & actions

### File upload

- Drag-and-drop or click; supports TXT, MD, and other text formats; batch mode accepts an entire novel collection
- Each file can pick its own encoding: Auto-detect / UTF-8 / GBK (GB18030) / Big5 / UTF-16LE / UTF-16BE / Shift_JIS / EUC-KR. If you have edited the text in single-file mode, switching encoding asks for confirmation first
- Pre-check tags appear under the input after upload: chapters detected / no chapter headings detected; "Chapters appear out of order" when the chapter order is inconsistent; "Garbled characters detected — try switching file encoding" when replacement characters appear
- In Single-File Mode, uploading a new file replaces the current one

### Three primary action buttons

| Button               | Behavior                                                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Start processing** | Run the full pipeline: applies every checked option from the right-side config in order                                   |
| **Chapter split**    | Just one thing — split inline-concatenated chapter titles onto their own lines, nothing else                              |
| **Chapter reorder**  | Extract chapter index from each title (第十二章, Chapter 5, 第三卷 第四章, …) and re-sort the whole book. Untitled chapters go last |

Chapter split and Chapter reorder work on a single text only (disabled in batch mode or with an empty input) and act on the source text. In single-file mode the result is auto-copied to the clipboard and shown in the result card; batch mode exports each file and shows a per-file report.

## Right column: three configuration sections

### 1. Paragraph layout (expanded by default)

- **Smart line break** (on): detect paragraph boundaries via Chinese punctuation, pure-numeric lines, and special starters; re-merge broken sentences
  - Sub-toggle **First-line indent** (visible only when Smart line break is on, default on): add `\t` to each paragraph head — gives book-style typography
- **Split long paragraphs** (off by default): split overly long paragraphs into shorter ones using Chinese punctuation and paragraph rules — better for mobile reading
- **Trim leading and trailing spaces** (on): strip surrounding whitespace per line

### 2. Chapter handling (collapsed by default)

- **Put chapter titles on their own line** (on): recognize "Chapter X" / "第X章" patterns and normalize them, moving a heading stuck on the body-text line onto its own line
- **Merge duplicate chapter titles** (on): when the same chapter title appears more than once (including back-to-back repeats and near-duplicates differing only in full/half-width punctuation), collapse them into one, keeping the more complete title
- **Remove duplicate lines** (on): drop only **consecutive** duplicate lines (not full-text dedup — preserves common short dialogue like "嗯" / "好")

### 3. Advanced settings (collapsed by default; its header shows how many options are active)

- **Remove trailing numbers** (off): remove stray page numbers or digits only on lines ≥ 10 chars (avoids stripping years from short titles)
- **Prefix to keep a line separate**: enter the novel title or a recurring header word. With smart line breaks on, a line starting with this text stays in its own paragraph (prevents incorrect merging)
- **Content filter** + **Protect long lines**:
  - Content filter: comma-separated keywords (`channel,downloader`) — every matching line gets dropped, with built-in exemptions for author notes and banter to avoid false deletions
  - Protect long lines: lines longer than N characters are kept even if they match — protects body paragraphs. 0 disables the exemption.
- **Single-file mode**: one file at a time
- **Auto export** (visible only in single-file mode): skip preview and download directly

**Reset defaults** at the top right of the Configuration card restores all of the above in one click.

## Custom replacements (shared with Chinese Converter)

The **Custom replacements** card at the bottom right:

- **Simplified/Traditional** segmented control: **None / Traditional ➔ Simplified / Simplified ➔ Traditional** (the first uses `tw → cn`, the second `cn → tw`)
- **Master toggle**: enable / disable all rules, next to the current s2t / t2s rule counts
- **Manage rules** button: opens the drawer to add/edit/delete rules, plus batch import/export
- **Inactive hint**: when Trad/Simp conversion is set to None, the card shows that the rules are currently inactive

The dictionary is shared with Chinese Converter (same localStorage key) — edit in one place, applies in both. Trad/Simp conversion runs before the layout pipeline.

## Full pipeline (Start processing button)

The complete pipeline triggered by the main button:

1. **Trad/Simp conversion** (if enabled): applies the matching protected rules first
2. **Normalize newlines + strip novel artifacts**: unify `\r\n` → `\n`, remove common downloader watermarks / `分卷阅读` markers / horizontal-rule lines
3. **Full-width → half-width**: normalize Latin letters, digits, and punctuation
4. **Chapter title handling**: split inline chapter headings (when enabled) and normalize the colon in `第X章：` to a space
5. **Content filter** (if filled): drop lines matching keywords (subject to the Protect long lines exemption)
6. **Trailing digit removal** (if enabled): strip end-of-line digits on long lines
7. **Long-paragraph split** (if enabled): break long paragraphs into shorter ones
8. **Chapter merge and dedupe**: merge duplicate chapter titles, remove adjacent duplicate lines
9. **Smart line break / first-line indent**: re-merge broken sentences, re-paragraph, indent, and collapse extra blank lines

HTML-formatted long texts are processed section by section, and section boundaries are never merged away — cleanup only touches layout, never welds body paragraphs into one line.

## Result card

Batch processing saves successful, nonempty results. One output saves directly; two or three can be packed as ZIP, and four or more are packed automatically. If ZIP saving fails, retry it or save separately without processing the novels again.

The result card appears below after processing:

- A **processing summary** line: processed X → Y lines · X → Y chars
- In single-file mode the result is **auto-copied** to the clipboard
- **Copy / Export / Result ➔ Source**: same as Chinese Converter; the result box is editable before copying or exporting

With **Auto export** enabled, the preview is skipped and the file downloads immediately. In batch mode a per-file report ("Batch complete. N of M files output.") is shown instead.

## Tips

### First-time use

- Test on a small slice (1-2 chapters) first; tune the config before processing the full book
- Start the Content filter with 1-2 obvious watermark terms; expand the list after verifying

### Power moves

- **Protect long lines is the key trick**: set it to \~50 (or the average paragraph length) to surgically delete short watermark lines while keeping long body paragraphs
- **Run Chapter reorder standalone**: when you only want to fix chapter order, click Chapter reorder directly — don't run the full Start processing pipeline
- **Pre-edit custom replacements**: for novels with rare Trad/Simp-mixed proper names, add them to the dictionary first, then run Start processing
- **Get the encoding right first**: when the pre-check flags garbled characters, switch the file's encoding to re-decode before processing

### When it shines

- Format-broken text from pirated novel sites
- Novel collections harvested by scrapers / auto-downloaders
- Long-form text from OCR / PDF copying
- Pre-processing before importing into Kindle / Moon+ Reader / WeChat Read

## Technical note

For deeply-obfuscated watermarks (scrambled-character promotional content), combine **Content filter** with **Protect long lines** as a first pass. Extremely obfuscated patterns are best handled by the [Multi-Function Text Processor](/en/guide/text/text-toolbox.md) with a custom regex, then fed back here for layout.

Runs entirely in your browser — **no data is uploaded**.
