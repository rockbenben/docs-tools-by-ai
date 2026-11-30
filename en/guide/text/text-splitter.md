> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Text Splitter

The [Text Splitter](https://tools.newzone.top/en/text-splitter) chunks long text for preparing LLM context (ChatGPT, DeepSeek, Claude), threaded posting, per-sentence translation, and subtitle-script cleanup. It offers **four splitting modes** — symbol, length, Chinese, English — and the result area supports grid / list views, segment-length stats, and per-segment downloads, plus copying or exporting the merged text.

![Text Splitter interface](/img/text-splitter-en.webp "Text Splitter interface")

:::tip 30-second quickstart

1. Paste or upload your long text (upload non-UTF-8 files rather than pasting them)
2. Click a mode button at the top:
   - Break on punctuation, commas, pipes, … → **Symbol** (default)
   - Fixed-size chunks → **Length**
   - Chinese text by paragraph → **Chinese**
   - English sentences → **English**
3. Symbol mode: enter separators + set the granularity with "separators per segment". Length mode: set the character count (empty = 5000)
4. Click the main button, then choose **Copy merged text** / **Export merged text** / **Export segment files**

:::

## Layout

Three blocks, top to bottom:

1. **Input** (full width): upload, text box, clear and format hint
2. **Control area** (full width): the four mode buttons and the current mode description on the first row; parameters and the main button on the second row; merge separator, export filename, and Hide result preview on the third
3. **Result workbench** (full width): segment-count badge, segment-length stats, copy progress, view switch, and the three export actions, followed by the segment cards

## Four splitting modes

Modes are picked with the mode buttons at the top of the control area; the selected mode's description appears right below. Each mode only shows its own config, so the panels stay focused.

### 1. Symbol (default)

Splits on the separators you supply: every match cuts off one **unit** with the separator kept at its end, then "separators per segment" merges adjacent units into the final segments. The main button reads **Split by symbol**.

**Two parameters**

- **Separators**: where to cut. Separate multiple symbols with a **space**; any match triggers a split
- **Separators per segment**: defaults to 1, i.e. break at every separator. Set N to merge N units into one segment. A leftover shorter than N becomes its own segment

**Splitting on commas**

Take `apple,banana,orange,grape,melon,mango` with `,` as the separator:

| Separators per segment | Segments | Output                                                           |
| ---------------------- | -------- | ---------------------------------------------------------------- |
| `1`                    | 6        | `apple,` / `banana,` / `orange,` / `grape,` / `melon,` / `mango` |
| `2`                    | 3        | `apple,banana,` / `orange,grape,` / `melon,mango`                |
| `3`                    | 2        | `apple,banana,orange,` / `grape,melon,mango`                     |

Sentence punctuation follows the same rule: separators `. ? !` with separators-per-segment `3` gives you **three sentences per segment**.

**The default separators follow the UI language**

- Chinese / Traditional Chinese / Japanese UI: `。 ？ ！`
- Every other language: `. ? !`

The two sets are deliberately kept apart, because a bare ASCII period is frequently not a sentence marker in real text — merged, `3.5` would split into `3.` and `5`, `config.json` into `config.` and `json`, and `tools.newzone.top` into three pieces. The **CJK** and **English/Latin** preset buttons next to the field switch between them in one click.

**The separator field accepts**

- Any symbols, space-separated for multiple: `, ; |` or `。 ？ ！ . ? !` for mixed CJK/Latin text
- Multi-character separators such as `……` or `---`
- Escape sequences: `\n`, `\r`, `\t`, `\s`, `\\`
- Regex metacharacters taken literally — entering `.` splits on periods, not "any character"

**Edge behaviour**

- Repeated separators (`Hi.. there`) fold into the preceding segment rather than producing empty ones
- Leading separators accumulate as a prefix for the next segment
- So re-joining the result with the same separator reproduces the original characters

**When nothing matches**, the tool reports "None of the separators appear in the text" and skips the split. Arabic `؟`, the Hindi danda `।`, and Thai (no sentence punctuation) fall outside the default sets — enter that language's real punctuation, or switch to a paragraph mode.

### 2. Length

Chunks text into blocks of a given character count. **Leaving it empty falls back to 5000** (minimum 1), and the quick values 1000 / 2000 / 5000 / 10000 are one click away. The main button reads **Split text**.

5000 is the default because the remaining character-denominated hard limit comes from **machine-translation APIs** — Google Translate and DeepL both cap the free tier at 5000 characters per request and reject anything longer — whereas LLM context stopped being the bottleneck long ago (mainstream models already offer hundreds of thousands to a million tokens, where a 2000-character chunk accomplishes nothing).

This mode has its own **separate separator field**, used for something entirely different — it only **snaps the cut points**, and only when filled in:

- **Separators filled**: chunk by length, with each boundary pulled back to the nearest separator so sentences aren't cut mid-way
- **Empty**: hard chunk by length, ignoring sentence boundaries

:::warning The two separator fields are independent
Symbol mode's separators and Length mode's alignment separators are **stored separately**, because "empty" means the opposite in each: for the former, empty = nothing to split on (hence a default), while for the latter, empty = deliberately hard-cut (hence no default). Changing one never affects the other.
:::

This mode normalizes newlines to spaces before splitting.

### 3. Chinese

Detects boundaries using Chinese punctuation and paragraph rules, one segment per paragraph (a segment may contain several sentences). Good for articles, blog posts, and subtitle scripts. No extra config.

Use this one for mixed Chinese/English too — it recognizes both CJK (`。！？`) and Latin (`. ! ?`) sentence endings and won't cut inside a word.

### 4. English

Uses the browser's built-in **Intl.Segmenter** English sentence algorithm, one sentence per segment. Good for documents, emails, and papers. No extra config.

## Merge separator

The **merge separator** decides what joins the segments for _Copy merged text_ and _Export merged text_:

- Defaults to two newlines `\n\n` — a blank line between segments
- Escapes like `\n`, `\t`, `\s` are supported
- Leave it empty to fall back to the default two newlines
- The value is remembered for next time

Want a single CSV line? Use `,`. Want continuous text with no blank lines? Use `\n`.

:::tip Merged output isn't your original layout
Length and the Chinese / English paragraph modes normalize newlines to spaces and drop blank lines first, so merging gives you re-joined text rather than the original formatting. When you need an exact round-trip, use **Symbol** mode — it keeps the separators, so merging restores the source.
:::

## Output settings

- **Export filename**: base name for exported files. Defaults to the uploaded file's name, or `split_text` if nothing was uploaded; derived files always use the `.txt` suffix
- **Hide result preview**: render no segment cards to keep a big result responsive; copying and exporting still work, and "Show anyway" in the result area brings the preview back

## Results and export

The top of the result area is a summary bar:

- **Segment count badge**: how many segments were produced
- **Segment-length stats**: shortest, average, and longest, in characters
- **Copy progress**: "Copied N / M" while copying segment by segment
- **View switch**: grid / list layout (hidden when the preview is hidden)
- **Three actions**:

| Button                   | What it does                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------ |
| **Copy merged text**     | Joins every segment with the merge separator and copies the whole text               |
| **Export merged text**   | The same document, saved as a single `.txt`                                          |
| **Export segment files** | One file per segment; **over 3 segments** are zipped as `<filename>_split_files.zip` |

Each segment card shows `#index`, its character count, and a preview, with **Download segment** and **Copy** buttons in the header; copying flips the icon to a checkmark and counts toward the copy progress. Above 500 segments the preview hides automatically with a notice, and "Show anyway" forces a render.

## Recipes

### Splitting on symbols

| Goal                                   | Mode   | Separators    | Per segment |
| -------------------------------------- | ------ | ------------- | ----------- |
| Break a comma list into items          | Symbol | `,`           | `1`         |
| Group a comma list 3 items at a time   | Symbol | `,`           | `3`         |
| One sentence per segment (English)     | Symbol | `. ? !`       | `1`         |
| Three sentences per segment            | Symbol | `. ? !`       | `3`         |
| Mixed CJK/Latin, one sentence per line | Symbol | `。 ？ ！ . ? !` | `1`         |
| CSV / log files by field               | Symbol | `, ; \|`      | `1`         |
| By blank line (keeps original layout)  | Symbol | `\n\n`        | `1`         |
| Tab-separated table columns            | Symbol | `\t`          | `1`         |
| Ellipsis-separated dialogue            | Symbol | `……`          | `1`         |

### Splitting by length

- **Feeding a machine-translation API**: Length mode, character count left empty (= 5000, exactly the Google / DeepL free-tier cap), separators `。 ？ ！` or `. ? !` so boundaries snap to sentence ends
- **Feeding a small local model**: Length mode with the count lowered to the model's context (e.g. 2000), separators as above
- **Code / Markdown by block**: Length mode with alignment separator `\n\n`

### Splitting by sentence / paragraph

- **Threaded posting**: use Chinese mode for Chinese and English mode for English so nothing is cut mid-sentence, then "Export segment files" to post 1/N, 2/N in order. Platform caps for reference: Twitter 280, Threads 500, Weibo 140, Xiaohongshu 1000, Douban 140, LinkedIn 3000
- **Per-sentence translation / subtitle scripts**: English mode gives one sentence per line, while Chinese mode splits by paragraph for easy side-by-side review

### Pairing with other tools

- Chunks are i18n JSON fragments → [JSON Translate](/en/guide/translation/json-translate.md) translates in bulk while preserving key structure
- Chunks are Markdown sections → [MD Translator](/en/guide/translation/md-translator.md) preserves code blocks and front matter
- Need dedupe / regex extraction / URL pulling before feeding an AI → run it through [Multi-Function Text Processor](/en/guide/text/text-toolbox.md) first
- Want to reassemble the chunks by template (CSV, SQL) → use [Text Joiner](/en/guide/text/text-joiner.md)

## Encoding and files

For non-UTF-8 files (French GBK, Japanese Shift-JIS, Korean EUC-KR, …), **upload the file** rather than pasting its contents — the encoding is detected automatically, avoiding mojibake.

Everything runs in the browser — no uploads, no server round trips.
