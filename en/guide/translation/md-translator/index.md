> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Markdown Translator | Preserve Code, LaTeX & Front Matter for Batch AI Translation

:::tip Quick summary
md-translator is a free online tool purpose-built for translating technical docs while preserving Markdown structure — code blocks, LaTeX formulas, and structured metadata stay intact. It supports 130+ languages, simultaneous multi-language output, and an "Ignore formatting" mode for arbitrary text, making it the go-to choice for translating open-source docs and blogs. The redesigned workbench lists Front Matter, code blocks, formulas, and links as structure chips under the input — click a chip to toggle protection — and shows a result card with Preview / Compare / Source views for reviewing, editing, and exporting the translation.

:::tip 30-second quickstart

1. Click **Load sample**, or drag / paste a Markdown file (multiple files at once are supported for batch translation)
2. Check the structure chips under the input — format badge, N segments, and Front Matter / code blocks / formulas / links marked Protected or Translate; click a chip to toggle
3. In Translation options, pick Preserve Markdown or Ignore formatting, and turn on the four translation toggles as needed (only link text is on by default)
4. Pick source/target language(s), then click **Translate**
5. Review the result card with **Preview / Compare / Source**; edits get an Edited badge and Reset edits restores the model output

> Need to translate plain text? Switch Translation options to Ignore formatting to skip Markdown parsing.

:::

Markdown has become the mainstream markup language across technical documentation, open-source projects, blogging, and more. However, most translation tools struggle to preserve Markdown’s original structure—especially when handling code blocks, LaTeX formulas, or structured metadata—often leading to broken formatting or lost semantics.

[md-translator](https://tools.newzone.top/en/md-translator) is designed to solve this problem by delivering high-quality translations **while accurately preserving Markdown formatting**. Its "Ignore formatting" option in Translation options further allows it to handle virtually any type of text document, enabling flexible language conversion with structural retention. Currently supporting 130+ languages, it can output multilingual results simultaneously—empowering content globalization.

![MD Translator Interface](/img/md-translator-en.webp "MD Translator Interface")

## Key Features

### Native Support for Markdown Structures

md-translator is deeply adapted for Markdown and can recognize and restore the following common syntax elements:

- FrontMatter metadata (`---`)
- Headings (`#`)
- Blockquotes (`> quote`)
- Links (`[text](URL)`)
- Unordered lists (`-` / `*` / `+`)
- Ordered lists (`1. 2. 3.`)
- Emphasis (`**bold**`, `_italic_`)
- Code blocks (` ``` `)
- Inline code (`` `code` ``)
- Inline LaTeX formulas (`$formula$`)
- Block-level LaTeX formulas (`$$formula$$`)
- HTML / JSX tags and HTML comments (protected as opaque blocks)

Translation of FrontMatter, code blocks, and LaTeX formulas is optional and can be flexibly configured based on user needs.

### Placeholder protection

Anything not meant to be translated is replaced with a placeholder before it reaches the engine. The placeholder families are `FRONTMATTER`, `MULTILINE_CODE`, `CODE`, `LATEX_BLOCK`, `LATEX_INLINE`, `LINK` (with prefix/suffix parts), `HEADING`, `LIST`, `BLOCKQUOTE`, and `HTML`.

- **Nested code blocks**: fences are paired by CommonMark rules — fences inside lists or blockquotes, and 4+ backtick outer fences wrapping 3-backtick fences, close correctly so inner code is never sent for translation
- **HTML comments**: multi-line comments are protected in a whole-document pass; an unclosed comment is kept literal and won't swallow the following prose
- **Block vs inline**: Front Matter, code blocks, LaTeX blocks, and HTML comments each collapse to one placeholder; inline code, inline formulas, tags, and link parts are protected inside the line
- Placeholder restore is exact matching, so even if the model rearranges placeholder spacing the source stays intact; failed lines keep their original text

### Context-Aware Translation

Markdown documents also support **Context-Aware Translation** mode (AI models only). It splits the document into lines and sends preceding and succeeding context to the large model, significantly improving coherence between paragraphs and consistency of terminology.

:::warning Note
Context-aware translation requires **plain-text translation**: turning it on switches Translation options to Ignore formatting, so Markdown parsing and placeholder protection no longer apply — code blocks, formulas, and links are sent as ordinary text. Leave it off when you need the formatting preserved.
:::

### "Ignore formatting" mode for any plain text

Beyond structured Markdown support, the "Preserve Markdown / Ignore formatting" segmented control at the top of Translation options also offers **Ignore formatting**: it skips Markdown parsing and translates the input line by line as plain text, which suits TXT, HTML, log files, or unpolished technical notes.

With Ignore formatting on, the four translation toggles hide and the control explains "Skip Markdown parsing; output doesn't need to strictly preserve original formatting". Switch back to Preserve Markdown when you need the structure protected. You can also enhance consistency in terminology, context coherence, and translation style by customizing AI prompts — tailoring the output to your actual writing needs.

### RTL Language Support

Automatically detects and adjusts text direction for RTL languages like Arabic, Hebrew, Urdu, and Persian.

### Additional Feature: Extract Clean Plain Text

The **Extract text** button at the right of the structure inspector removes placeholders and bold markers within the current structure-inspector protection scope, hides technical content like code blocks and links, and outputs plain text ideal for summarization, search indexing, or NLP tasks — copying it to the clipboard automatically.

The extracted text appears in the result area's **Extracted text** view, which offers two copy actions: Copy gives the clean plain text, while "Original text (with placeholders)" keeps the placeholder forms so you can verify what was protected or debug structure. After translating, if you want to polish or proofread the translation, pair it with the translation (copied from the result card) and send both to any AI, using your own prompt to have it revise against the source.

### Local translation history and timings

Click **Translation history** at the top-right of the page. History is stored per tool (subtitle, Markdown, and JSON each have their own) in this browser (IndexedDB) and never uploaded. The left side groups by file + target language with one record per run (service / model / elapsed time / timestamp); search files, languages, or models at the top, and switch between All and Comparable. The right side offers View, Compare, and Diff (the switcher appears once a group has at least two runs), with Changes only and swap A/B in Diff view; histories can be exported, imported, or cleared.

While translating, the run dock on the left shows the current phase (checking connection / translating / rate-limited cooldown), file, language, line count, and timer; after cancelling you can Resume translation from the checkpoint (or Translate again when cache is off). Failed lines land in the failure panel with Retry failed lines.

After every run, expand **Translation timings** under the run dock for a per-file, per-language breakdown of elapsed time and status.

### Translation service settings

Pick the language and service in the Configuration panel, then open **Translation service settings**: the left side is a searchable provider list with All / Configured filters, and the right side has Service config and LLM prompts (global) tabs. In Service config, endpoint chips switch the API URL in one click and link to the provider's API Docs; the API key field notes "Saved in this browser and sent with requests to the selected service. If a built-in proxy or custom relay is used, it also receives the key and text". The export button splits into Export shareable settings (no credentials) and Back up with credentials (plain-text API keys, with a confirmation warning). See the [Feature Guide](/en/guide/translation/info.md) for the full reference.

## Workbench: structure inspector, translation options, and result views

The redesigned workbench keeps "confirm the structure → translate → review the result" on one page: the input area and configuration sit side by side on top, and the result area appears below the input once a single-file translation finishes.

### Input area and structure inspector

After you upload or paste content, a structure inspector appears under the input (when the content is non-empty):

- **Format badge**: shows `MD`, followed by the workload — "N segments" in structured mode, or "N lines" after switching to Ignore formatting
- **Structure chips**: each detected element gets a chip — Front Matter, Code ×N, LaTeX ×N, Links ×N — marked **Protected** or **Translate**. **Click a chip to toggle it**; this is the same state as the four toggles in Translation options, so either place stays in sync
- Chips only list elements that actually exist in the document. By default Front Matter, code blocks, and formulas are Protected, while links are Translate
- Switch to Ignore formatting and the chips are replaced by the note "Plain-text line mode (formatting protection skipped)"
- The **Extract text** button on the right (disabled while a run is in progress)

With an empty input, **Load sample** appears at the top right: one click fills in the built-in sample (Front Matter, headings, bold, inline code, links, a TypeScript code block, inline and block formulas, blockquote, list) so you can try the chips and result views.

### Translation options

The **Translation options** panel on the right, top to bottom:

- **"Preserve Markdown / Ignore formatting" segmented control**: defaults to Preserve. With Ignore formatting on, the four toggles hide and the control explains "Skip Markdown parsing; output doesn't need to strictly preserve original formatting"; switch back and they return.
- **Four translation toggles** (only link text is on by default):

| Toggle                            | Default | Description                                                                        |
| --------------------------------- | ------- | ---------------------------------------------------------------------------------- |
| Translate Front Matter (metadata) | Off     | Translate the YAML metadata at the top (title, description, etc.)                  |
| Translate code blocks             | Off     | Translate fenced code block content — usually not recommended                      |
| Translate LaTeX formulas          | Off     | Translate formula content; keep it off if currency symbols are misread as formulas |
| Translate text in links           | On      | Translate the visible text of `[text](URL)`; URLs are always preserved             |

Below the toggles: **Headings, lists, quotes, inline code, and HTML tags are preserved automatically.** In multi-language mode, a **Download as one ZIP** toggle appears here too — it packs this file's translations into one ZIP to avoid browsers blocking a run of downloads (one ZIP per source file).

The collapsible **Advanced settings** at the bottom holds single-file mode, translation cache, retry count, timeout, remove chars after translation, and the export filename pattern.

With context-aware translation on, the workbench locks to Ignore formatting and both the segmented control and the four toggles are hidden (see Context-Aware Translation above).

### Run dock and live results

After you click Translate, a unified run dock (progress + live results) appears in the left column:

- **State and numbers**: distinguishes Checking connection… / Translating / Rate limited, pausing…; on the right are the percentage, segments done / total (e.g. `11 / 11`), and a timer
- **Live results** (single-file mode): each segment lands the moment it is translated, with its source line number, original, and translation; Collapse / Expand at the top-right, scrolling up freezes auto-follow and Jump to latest resumes it. Segments that didn't come back are flagged amber as "Not translated"; if nothing has succeeded yet the panel says "No lines translated yet this run — see the failure details below"
- **Done state**: collapses into a compact status strip such as "Translation complete · 100% · 11 / 11 · 00:03", dismissable with ✕. With failures it reads "Failed lines kept their original text" or "Some items were not completed", with details in the failure panel
- **Translation timings**: after a run finishes or stops, expand Translation timings under the status strip for a per-file, per-target-language breakdown of service / model, elapsed time, and status
- **Cancel and resume**: Cancel while running; once stopped, the button becomes Resume translation (cache on) or Translate again (cache off), and failed lines have Retry failed lines

For the full reference on progress, live results, failures, and the run-time lock, see [Feature Guide → Cancel and the run-time settings lock](/en/guide/translation/info.md#cancel-and-the-run-time-settings-lock).

### Result area: Preview / Compare / Source

When a single-file translation finishes, the result area appears below the input area (batch runs show no result card — translated files download automatically). A segmented control at the top switches between three views; on the right are Copy and Export (plus Export all when multi-language mode produced several results):

- **Preview**: renders the translated Markdown. Front Matter becomes a "Front Matter" key-value table; fenced code blocks carry their language label (e.g. `ts`); inline formulas show as `$...$`, block formulas render as source; headings, lists, quotes, tables, and task lists render normally
- **Compare**: original and translation side by side with synchronized scrolling; the toolbar switches between Rendered and Markdown compare — Rendered renders both panes, Markdown shows the raw source on both sides. The original pane uses the source snapshot taken at translation time
- **Source**: edit the translated Markdown directly; changes propagate to Preview, copy, and export. Edited languages show an Edited badge at the top of the result card (a dot on the language tab in multi-language mode), and Reset edits restores the model output
- **Extracted text**: after you click Extract text in the input area, this view joins the segmented control with Copy and "Original text (with placeholders)" actions

In multi-language mode there is still a single result card, with a language tab strip above it: one tab per target language that produced a translation, click to switch, and edited languages carry a dot. Each language downloads automatically as soon as it finishes (or lands in one ZIP when Download as one ZIP is on); when more than one target language is selected, an Exported banner above the card lists the exported languages.

### Keeping results aligned with the source

Each result card stores the source snapshot from the moment it was translated, so new source text never pairs with old translations:

- **Compare always uses the snapshot**: the original pane shows the snapshot taken at translation time, not the text currently being edited; retranslating re-runs the whole document from the current source and replaces the result
- **Retries never mix versions**: if the stored snapshot no longer matches the current source, Retry failed lines re-translates the whole document from the current source instead of reusing the old result
- **Re-run after editing the source or options**: the result card keeps the previous translation and its source snapshot, so exporting gets the old result; to get output for the new text or protection scope, click Translate again to re-run the whole document and replace the result
- **Language changes clean up**: changing the source language clears existing translations, edits, and export marks; changing targets keeps results for languages still selected and drops the removed ones
- **Source-derived output resets**: changing the source clears Extracted text immediately — extract again when needed

## Batch translation and export

- **Batch upload**: drop multiple Markdown files at once; they translate one after another and failures are summarized. Batch runs don't show a single result card — translated files download automatically
- **Multi-language**: translate one document into several languages in a single pass; a language tab strip above the result card switches between translations. Translations download automatically per language when the run finishes, or as one archive when **Download as one ZIP** is on (avoiding a run of browser downloads); an Exported banner lists the languages
- **Export**: click Export on the result card for single-file runs (plus Export all when several results exist, re-exporting the current translations including Source edits); the shared Export folder feature lets Chrome / Edge save silently into a chosen directory
- **Extract and copy**: Extract text in the input area feeds the result area's Extracted text view, where you can copy plain text or the placeholder-bearing original; the result card copies the active language translation; failed lines keep their original text and appear in the failure panel with Retry failed lines

## Use Cases

- Bulk translation of multilingual technical documents
- Internationalization of open-source project documentation
- Bilingual synchronization of Markdown blog content
- Format-preserving translation of mixed content (code, formulas, etc.)
- Semantic translation and extraction for any structured/unstructured text

## Compared to Similar Tools

Before building md-translator, I tested these alternatives — both fell short:

- **[GT4T](https://www.gt4t.cn/)**: Lets you drag a folder for batch Markdown translation, but only commercial licenses are available — even with your own API key, payment is required. Not a fit for individual users.
- **[Markdown Docs Translator](https://github.com/ilyachch/md_docs-trans-app)**: Open-source and free, using web-based translation interfaces. Translation is slow and tends to break on long texts.

md-translator differentiates on two fronts: fully free + everything runs in your browser (data never leaves your machine), with deep preservation of Markdown structure (code blocks, LaTeX, FrontMatter).

## Frequently Asked Questions

### Which free Markdown translation tool works best?

MDTranslator is a free, open-source, browser-side Markdown translator: source never leaves your machine, and the API key is saved in this browser and sent with requests to the selected service. Supports Google free translate plus DeepSeek, Claude, GPT, Gemini, DeepL — every translation endpoint is available, covering 130+ target languages. Auto-skips code blocks, LaTeX formulas, link URLs, and Front Matter, so you can publish straight to Hugo, Jekyll, Hexo, VitePress, or Docusaurus with no manual format repair.

### How do I preserve code blocks and formulas when translating Markdown?

The tool uses a placeholder-protection strategy: fenced code blocks (including nested fences inside lists and blockquotes, and 4-backtick outer fences wrapping 3-backtick fences), inline code, LaTeX formulas, link URLs / image paths, HTML/JSX tags, and HTML comments are replaced with `<<<MULTILINE_CODE_x>>>`, `<<<HTML_x>>>` and friends before being sent to the translator, then restored verbatim. Front Matter, code blocks, and LaTeX are skipped by default with separate toggles in Translation options — or click the structure chips under the input. Link text is translated by default (and can be turned off). Note: enabling context-aware translation or switching Translation options to Ignore formatting runs plain-text mode, where none of these protections apply.

### Should I use machine translation or AI/LLM for technical documentation? Which is best?

AI/LLM strongly recommended — models recognize library names, function names, and variables in context without mistranslating them. **Claude** leads on API doc terminology accuracy, **DeepSeek** delivers excellent value, **Gemini** fits book-length documentation with its long context. Machine translation only suits quick previews — long Markdown docs get truncated. Full engine comparison in the [API guide](/en/guide/translation/api.md); configs are shared across all three translation tools.

### How do I translate a GitHub README or an entire VitePress / Docusaurus doc site?

Batch upload your `docs/` directory. With Translate Front Matter turned on, the whole front matter block is translated, including title and description values; the tool has no field whitelist for slug / permalink / date, so review those fields or restore them manually afterwards. Code blocks (including comments inside them) are skipped as a whole by default, leaving only prose outside the blocks. Drop translated files back into the original directory and your framework will pick them up via its `i18n.locales` config. VitePress uses `zh/`, `en/` subfolders; Docusaurus uses the `i18n/{locale}/` structure.

### Does it support GFM, MDX, or Astro Markdown dialects?

Full support for standard CommonMark and GFM (GitHub Flavored Markdown) including tables, task lists, strikethrough, and fenced code blocks. For MDX (Markdown with JSX components) and Astro Components, component tags (e.g. `<Alert>`, `</Alert>`, `<Alert title={var}>`) are treated as opaque blocks and protected, while the text between tags is translated normally (`<Alert>this gets translated</Alert>`). Uploads accept .md / .markdown / .txt and related extensions — rename .mdx files or paste the content instead. For complex MDX where you want to skip Markdown parsing entirely, switch Translation options to Ignore formatting.

### How do I review and edit a translation after it finishes?

The result card below the input area has three views: Preview renders the translated Markdown (Front Matter appears as a metadata table), Compare shows original and translated side by side with Rendered / Markdown compare modes, and Source lets you edit the translated Markdown directly. Edited output is marked Edited and can be restored with Reset edits; copy and export always use the current edits. The compare pane uses the source snapshot taken at translation time, so editing the input afterwards never misaligns the comparison.

### What tool can batch-translate technical blog posts?

MDTranslator supports batch uploading multiple Markdown files for one-click translation. It preserves Front Matter metadata so translated posts deploy directly to Hugo, Jekyll, Hexo, and other blog frameworks; per-file and per-language timings are listed under Translation timings, and the history drawer can compare translations across models or runs.

### What if I need to translate subtitles or JSON config files instead of Markdown?

For subtitle files (SRT/ASS/VTT/LRC), use [Subtitle Translator](/en/guide/translation/subtitle-translator/index.md) — it preserves timecodes and ASS style tags. For JSON i18n files (i18next, next-intl, vue-i18n key-value structure), use [JSON Translator](/en/guide/translation/json-translate/index.md) — selective translation by Key path, with placeholder protection for `{name}`, `{count}`, etc. All three translation tools share the same engine configurations and API keys, so switching between them needs no re-setup.

### Is the translated Markdown uploaded to your server? Is it open source?

Fully client-side: file reading, parsing, and translation requests all happen in your browser — original content never touches our servers. LLM engine requests normally go directly from your browser to your configured API endpoint (OpenAI, DeepSeek, etc.); DeepL / Nvidia NIM go through the built-in proxy by default, and YandexGPT, OpenCode, TokenHub and friends enable **API relay** by default — those channels only forward requests and never record content. API keys and settings live only in local browser storage (localStorage) and travel with requests to the selected service or relay. Translation cache and local translation history both use browser IndexedDB and persist across sessions.

:::tip Two kinds of settings export
**Export shareable settings** strips API keys, API URLs and other credentials, so it is safe to share; **Back up with credentials** carries keys in plain text and is meant for private backups only.
:::

Source code is open on GitHub at [rockbenben/md-translator](https://github.com/rockbenben/md-translator) for self-hosting or auditing.

## Configuration

The translation tools share a rich set of options. For details, see:

- [Feature Guide](/en/guide/translation/info.md) — caching, multilingual translation, translation service settings, local history and comparison, timings, subtitle output and other tunables
- [Translation API Guide](/en/guide/translation/api.md) — supported translation APIs and large language models, plus relay / proxy and local model setup
- [FAQ](/en/guide/translation/faq.md) — API keys and privacy, local model connection, relay / CORS, translation speed, Docker deployment, and common issues
