> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Subtitle Translator | Batch AI Translation for SRT, ASS/SSA, VTT, LRC, SBV

:::tip Quick summary
Subtitle Translator is a free online batch subtitle translator supporting SRT, ASS, SSA, VTT, LRC, and SBV. The language picker offers 130+ target languages; actual availability varies by service. Batching and parallel translation reduce request overhead, while speed depends on file length, the chosen service and its rate limits. The workbench supports context-aware translation, live results, local cache and history, result comparisons, and per-file / per-language timings.
:::

:::tip 30-second quickstart

1. **Drag** or **paste** your subtitle file (`.srt` / `.ass` / `.ssa` / `.vtt` / `.lrc` / `.sbv`)
2. Pick the **target language** (source defaults to Auto-detect) and the **output mode** (Translated / Bilingual / Both)
3. Click **Translate** and export when finished; for multi-language output the filename auto-appends the language code (e.g. movie.zh.srt, movie.fr.srt).

The default GTX service does not require an API key. Choose another service in **Translation service settings** based on language coverage and sample quality; see the [API guide](/en/guide/translation/api.md).
:::

In recent years, with the rise of online video, translations of popular foreign films and series are mostly handled by video platforms, while the once-active fansub groups have gradually faded from public view. However, the demand for subtitles for niche and self-made videos has not been effectively met, leading to a continuous increase in the number of videos without subtitles. To solve this problem, the Whisper tool can be used to automatically generate subtitles for these "raw" videos, which can then be translated into other languages using a translation API. For specific steps, you can refer to the article: [Can't find subtitles? Whisper lets you understand Japanese dramas even if you don't know the language](https://newzone.top/posts/2022-11-18-whisper_ai_subtitles.html).

[Subtitle Translator](https://tools.newzone.top/en/subtitle-translator) processes several subtitle formats and supports batch translation. Examples of translated subtitles are available in [whisper-subtitles](https://github.com/rockbenben/whisper-subtitles).

## Special Features

!["Batch Translation"](/img/subtitle-translator-en.webp "Batch Translation")

- **Parallel translation**: Batching and concurrency reduce request overhead; speed varies by service, file size and rate limits.
- **Batch translation**: Select multiple subtitle files and review the aggregated success/failure summary after the run.
- **Translation Cache**: Automatically caches translation results locally to avoid redundant calls, saving time and API costs.
- **Context-Aware Translation** (AI models only): The AI translates based on context, improving the coherence and accuracy of dialogue.
- **Format Compatibility**: Automatically matches major subtitle formats (.srt / .ass / .ssa / .vtt / .lrc / .sbv). Exports preserve the original filename; when translating into multiple languages, the language code is automatically appended as a suffix (e.g. `movie.zh.srt`, `movie.fr.srt`).
- **Output modes**: Choose Translated (default), Bilingual, or Both. Bilingual output supports translation above / below the original and ASS / SRT formats; native ASS sources can keep their own styles or be restyled with a preset.
- **Live line-by-line results**: while translating, a Live results panel is embedded in the progress dock and every translated line appears immediately (original on top, translation below, tagged with the real source line number). Collapse or expand it; scrolling up freezes auto-follow and Jump to latest resumes it. Failed lines are flagged amber as "Not translated", with details in the failure panel below.
- **Bilingual review**: in single-file Translated mode with no failed lines, the result area opens in a side-by-side review view — search the source or translation, use Edited only, reset a line with Reset line. Unapplied edits are not lost: Copy and export use the current draft, and Apply & download writes it back to the result and downloads it.
- **Translation history & comparisons**: each translation tool keeps its own local history. The same file + target language can be recorded across different models / runs, with View, Compare, and Diff views (changes only, Swap entries), plus history import/export and a clear-all action.
- **Timings**: after every run, expand Translation timings for a per-file, per-language breakdown of service, model, elapsed time, and status — handy for checking where an interrupted run stopped.
- **Subtitle Extraction**: One click extracts the original dialogue with timecodes and cue numbers stripped (auto-copied to clipboard) — for AI summarization, derivative works, or pairing with the translation to have an AI proofread/revise it.
- **Multiple API Options**: Built-in free and commercial translation APIs plus AI LLM endpoints (including local Ollama / LM Studio / llama.cpp / koboldcpp, and the translation-specialized TranslateGemma / MiLMMT) — pick by budget and privacy needs. Unlisted OpenAI-compatible third-party platforms can also be connected via **Custom (OpenAI-compatible)**; see [Custom Third-Party APIs](/en/guide/translation/api.md#custom-third-party-apis).
- **Multi-language Support & Internationalization**: Supports 130+ major languages (English, Chinese, Japanese, Korean, French, German, Spanish, etc.) and can translate the same subtitle file into multiple languages simultaneously to meet internationalization needs.

## Subtitle Format Support

Subtitle Translator supports multiple subtitle formats — `.srt`, `.ass`, `.ssa`, `.vtt`, `.lrc`, `.sbv` — and provides an automatic format matching feature:

- **Output modes**: Translated exports the translation only; Bilingual stacks the translation into the original — SRT / VTT / SBV get two lines in the same cue, native ASS / SSA gets a second Dialogue line; SRT / VTT sources choose ASS (separate Default / Secondary styles) or SRT under Bilingual format, native ASS uses Native ASS style to keep or restyle, and LRC keeps bilingual text in the same lyric line. Both exports a translated-only file plus a bilingual file in one run.
- **Bilingual order**: Translation above / Translation below controls which language comes first in the bilingual track.
- **Inspect on load**: once a subtitle is loaded, the area under the input shows the format (e.g. `SRT`), the cue count (e.g. "1200 cues") and the total duration, with a one-click Extract text action.
- **Timeline Compatibility**: Supports time formats that omit the default hour, exceed 100 hours, and display 1-3 millisecond digits to ensure compatibility.
- **Automatic Encoding Detection**: No need to manually select the encoding format; the tool automatically detects the subtitle file's encoding to prevent garbled text issues.

## ASS Style Settings

When exporting bilingual ASS, click the **ASS style** button to open the settings drawer: a live preview at the top (sample sentences per source/target script), presets and tunables below. The generated ASS header is written against a 1920×1080 baseline (`PlayResX/PlayResY`), so players scale it proportionally to any resolution.

### Presets

| Preset         | Translation / original size | Character                                                                                                |
| -------------- | --------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Default**    | 64 / 48 pt                  | White text, outline 3, shadow 1 — general purpose                                                        |
| **Dual-tone**  | 64 / 48 pt                  | White translation over warm-yellow original (`#FFE066`) — clear separation                               |
| **Large**      | 80 / 60 pt                  | White text, outline 4 — for TVs and casting at a distance                                                |
| **Cinematic**  | 64 / 48 pt                  | Gold translation (`#FFD700`) over soft white original, film-like                                         |
| **Anime blue** | 64 / 46 pt                  | White text with deep-blue outline (`#1B4F9C`) — fansub favorite                                          |
| **Streaming**  | 60 / 44 pt                  | Thin outline, soft shadow, light-gray original — Netflix / Apple TV feel                                 |
| **Boxed**      | 64 / 48 pt                  | White text on a semi-transparent black box (`BorderStyle=3`, \~62% opaque), readable over bright footage |

Picking a preset applies it wholesale; changing any parameter switches to **Custom**, which persists — switching to a preset and back to Custom restores your last customization.

### Adjustable parameters

- **Global**: font (leave blank to auto-pick per target language, or click "Read system fonts" to choose from installed ones), alignment (bottom center / top center), margin (0–500), and **Auto-fit line wrapping** (at export, overlong lines are wrapped by play width and font size: prefer breaking after sentence-ending punctuation, never start a line with punctuation, keep manually inserted breaks; the drawer shows the approximate characters per line for the current sizes)
- **Translation style / Original style** (independent sets): size (10–200), text color, outline color, outline (0–10), shadow (0–10)
- **Box color**: shown for boxed styles only — both color and opacity adjustable (written as ASS `BorderStyle=3`, with the outline value acting as box padding)

Auto-fit wrapping is export behavior rather than a style, so switching presets does not change it.

### Two layouts for native ASS bilingual

When the source is already ASS / SSA, the output section adds a **Native ASS style** choice:

- **Keep source style** (default): preserve the source's `[V4+ Styles]` and inline tags, only inserting the translated lines. Right for releases that already carry fansub styling and effects
- **Restyle**: discard the source styles, rebuild the header from your ASS style config, and strip every inline override tag (`{\an8}`, `{\i1}`, `{\pos(...)}`, …). Suitable for dialogue-only subtitles — effects and karaoke get flattened

Whether the source is `.ass` or `.ssa`, restyled output is always written as `.ass`. SRT / VTT sources set to ASS bilingual format use the same styling.

## Progress and live results while translating

After you click Translate, a unified run dock appears in the left column (progress + live results):

- **Phase states**: the status line distinguishes Translating / Checking connection… / Rate limited, pausing… — rate limits pause briefly and retry automatically instead of abandoning the run
- **Context pills**: current file (n of N) in batch mode, current target language (n of N) in multi-language mode, plus lines done / total and a live timer
- **Cancel and resume**: the Cancel button settles within a second; the stopped dock stays as the resume affordance. With cache on the button reads Resume translation; with cache off it reads Translate again. Everything already translated is cached, so the next click picks up from the checkpoint without billing twice
- **Live results panel** (single-file mode only): embedded in the dock, every line appears the moment it is translated — original on top, translation below, prefixed with the **real line number in the source file** (the same coordinate the failure panel reports). Collapse / Expand at the top-right; scrolling up freezes auto-follow and Jump to latest resumes it. Lines that didn't come back are flagged amber as "Not translated" and show only the original; if nothing has succeeded yet the panel says "No lines translated yet this run — see the failure details below"
- **Done state**: collapses into a compact status strip. Without failures it shows "Translation complete" plus 100%, line count and elapsed time (and `{count} files exported` for multi-file batches); with failures only the headline "Failed lines kept their original text" or "Some items were not completed" remains. Dismiss it with ✕

**Settings and inputs are locked while running** (languages, provider, prompts, export format, upload area, source textarea): the whole run executes against the snapshot taken when you clicked Translate. Cancel first — settings unlock immediately and you can resume from the checkpoint. Copy and exports of finished output are unaffected; Extract text is locked while a run is in progress. See [Feature Guide → Cancel and the run-time settings lock](/en/guide/translation/info.md#cancel-and-the-run-time-settings-lock).

## Failures and timings

If any lines fail during a run, a failure panel appears above the results:

- Its title reads "N line(s) failed" and explains that those lines kept their original text, so the file structure is intact
- Retry failed lines re-sends only the failed lines; everything else comes from cache. View failed lines opens a modal sorted by file / language / line number with Copy all for the originals
- In multi-language runs, a whole target language can fail (rate limiting, model refusal, etc.). That gets its own language-level panel listing the failed language codes with Copy language codes, so the next run can target only them
- The panel also shows the raw API error excerpt to help identify the cause

After each run, expand **Translation timings** under the progress dock for a per-file, per-language breakdown of elapsed time (e.g. "12.34 s") and status (completed / incomplete / failed / stopped). A run that hits local cache entirely adds no timing entries.

## Local translation history and comparisons

Click **Translation history** at the top-right of the page to open the history drawer. History is stored per tool (subtitle, Markdown, and JSON each have their own) in this browser (IndexedDB) and never uploaded:

- The left side groups by file + target language, with one record per run inside a group (service / model / elapsed time / timestamp). Search files, languages, or models at the top, and switch between All and Comparable (a file + language with at least two runs)
- The right side offers View, Compare, and Diff (the switcher appears once a group has at least two runs): Compare puts two translations side by side; Diff highlights added / deleted / changed lines, with Changes only, Swap entries, and jump-to-change navigation. Identical outputs are called out explicitly
- Each record can be copied, exported, or deleted; the whole history supports Export history / Import history (a tool-specific JSON; duplicates are skipped on import) and Clear all
- If saving fails, a small dot appears on the button with a "Not saved" tooltip, and the drawer offers Retry save

## Translation service settings

Pick the language and service in the Configuration panel, then open **Translation service settings**:

- The left side is a searchable provider list with All / Configured filters; free services carry a `Free` badge. The right side has two tabs: Service config and LLM prompts (global)
- Service config is grouped into Credentials and Call parameters: endpoint chips switch the API URL in one click and link to the provider's API Docs; the API key field notes "Saved in this browser and sent with requests to the selected service. If a built-in proxy or custom relay is used, it also receives the key and text"; Test API and Reset defaults live in the top bar, and Clear cache sits at the bottom
- The export button on the configuration card splits into two actions: Export shareable settings (no credentials — safe to share) and Back up with credentials (contains API keys in plain text, with a confirmation warning). The import button next to it restores a configuration file
- For the full settings and cache reference, see the [Feature Guide](/en/guide/translation/info.md) and [API guide](/en/guide/translation/api.md).

Beside Use translation cache in Advanced settings, **Clear cache** opens a confirmation showing the estimated cache size. Clearing deletes cached translations, not translation history or settings, and cannot be undone.

## Context-Aware Translation

_Context-Aware Translation_ (exclusive to AI models) sends subtitles to the Large Language Model in batches, accompanied by a small amount of preceding and succeeding context, ensuring more coherent character dialogue and a more natural tone.

Under Translation service settings → Service config → Call parameters:

- **Concurrent lines**: concurrent requests when context mode is off (usually 20).
- **Context mode concurrency**: concurrent context batches (usually 3).
- **Context lines**: target lines per batch (usually 50); surrounding context is added automatically. Defaults vary by provider.

### Tuning strategy

Lower concurrency when rate-limited, and reduce context lines if the model returns incomplete output or exceeds its context limit. If output still misses or misaligns rows, try disabling context mode or another model.

For pure translation needs, also consider the standalone **TranslateGemma** or **MiLMMT** services in the service list (not by entering a model name under "Custom OpenAI-compatible") — they are seq2seq line-by-line services with no marker structure, the most reliable option for local deployment. Which one depends on the languages you need — see [FAQ: which model for local translation](/en/guide/translation/faq.md#which-model-should-i-pick-for-local-translation).

## Batch export and recovery

Translation batches save files separately by default. Turn on **Download as ZIP** to package multiple outputs. A single output saves directly. Large batches can span multiple ZIP files, and oversized outputs save separately. The export folder only controls where files are saved.

If a batch ZIP fails to save, use **Retry export** to save the pending output without translating again. Use **Resume translation** for unfinished translation work; use **Retry export** when the translations are ready and only saving failed.

Bilingual and translated-only versions count as separate outputs when both are selected. Review edits are reflected in the exported subtitles.

## Frequently Asked Questions

### Which subtitle formats are supported? Can it translate SRT, ASS, VTT, and LRC?

Six formats supported: SRT, ASS, SSA, VTT, LRC, and SBV. ASS/SSA line-leading position tags (e.g. \an8) are restored after translation; complex inline effects may be simplified. The tool tries to detect encoding, but if uncertain, save the source as UTF-8 before uploading.

### Should I use machine translation or an AI/LLM for subtitles? Which is best quality, which is cheapest?

Machine translation can be suitable for straightforward subtitles, while LLMs can use context for dialogue and terminology. Compare sample output, language coverage, cost and latency before choosing. See the [API guide](/en/guide/translation/api.md).

### How do I preserve names, brands, and proper nouns so they aren't mistranslated?

Use the Glossary instead of the system prompt: click the glossary chip next to Translation service settings and add source word → required translation pairs. Only terms that actually appear in a request are injected, and all LLM services plus Qwen-MT honor them. Especially recommended for TV series — every episode shares the same term base, so names stay consistent; multiple presets and TSV import/export are supported. Plain machine translation (Google, DeepL, etc.) has no in-model glossary channel and needs manual post-processing. See [Feature Guide → Glossary](/en/guide/translation/info.md#glossary).

### Do I need to add "preserve line count / numbering / timecodes" instructions to my system prompt?

No. The tool extracts structural metadata (timecodes, cue numbers, ASS headers, VTT cue IDs) locally and sends only the dialogue text to the translation engine, then re-inserts the result at the original indices — the model never sees the timecodes, so it cannot disrupt them. Keep your system prompt focused on translation style and character tone (terms belong in the Glossary, see previous question); adding format-preservation directives wastes tokens and can prompt the model to inject stray line numbers or timestamps into the output. Unlike tools that dump the entire SRT/VTT into the LLM, this tool uses a structural separation architecture — timecodes are 100% controlled by local code.

### How do I create bilingual subtitles for YouTube or language learning?

Set Output mode to Bilingual and choose the bilingual order. For SRT/VTT sources, Bilingual format offers ASS (separate font/color styling) or SRT. For YouTube, export UTF-8 SRT and upload it in YouTube Studio; SRT does not retain ASS styling. For other editors or platforms, check accepted subtitle formats. Choose Both to keep a translated-only copy as well.

### How do I proofread and revise the translation after translating? Can I edit it line by line?

In single-file Translated mode with no failed lines, a side-by-side Bilingual review panel appears below after translation: original on the left, translation on the right, one row per cue. Edit any line directly in the translation column. The top bar searches the source or translation, Edited only filters to changed rows, and Reset line reverts a bad edit; more than 30 rows paginate automatically. Unapplied edits are not lost: Copy and export use the current draft, and Apply & download writes it back to the result and downloads the revised subtitle with timecodes preserved. Subtitle source shows the whole translated file. Alternatively, Extract text exports the original dialogue for an external AI to revise against your translation.

### How many subtitle files can I batch translate at once? What about a whole season of episodes?

Select multiple subtitle files. Each file is processed independently; matching translations can be reused from the local cache. Files export separately by default, with optional ZIP packaging. Actual capacity and speed depend on browser storage and resources, file sizes, API quotas and service limits. Per-file and per-language timings and local history help review results. Use a glossary to maintain terminology.

### How do I convert SRT to ASS? Do I need a separate subtitle format converter?

The tool is not a general format converter: single-language exports keep the source format (SRT stays SRT, VTT stays VTT, ASS/SSA stays ASS/SSA, LRC stays LRC). For ASS bilingual subtitles, set Output mode to Bilingual and Bilingual format to ASS — SRT / VTT sources are converted to ASS with `\an8` position tags kept and the selected styles applied; native ASS can also be restyled via Native ASS style. For plain SRT ↔ VTT conversion use Subtitle Edit / ffmpeg, or normalize the timecodes with the main site's text tools. Note: identical source and target language are blocked, so a real translation pass is required.

### Can I convert subtitles to plain-text scripts? Or export only specific lines?

The 'Extract text' button extracts the dialogue text without timecodes or cue numbers (auto-copied to clipboard) — useful for language learning materials, podcast scripts, AI training data, or voice-actor handoffs. For more granular line-level editing (filter by keyword, batch-replace terms, add prefix/suffix, sort/dedupe), pair with the [Multi-Function Text Processor](https://tools.newzone.top/en/text-toolbox) — its regex matching and line operations cover most subtitle cleanup tasks. For splitting very long subtitles by time or character count, use [Text Splitter](https://tools.newzone.top/en/text-splitter).

### How do I fix subtitle timing mismatch or encoding (□□□) issues after translation?

The tool only translates text and never modifies timecodes. Timing mismatches after translation usually stem from framerate inconsistencies (23.976 vs 25 fps) in the source — fix with Aegisub or Subtitle Edit. For encoding, the tool tries strict UTF-8 first, then BOM-marked Unicode (UTF-16/32), then samples the file with jschardet; when it cannot decide it says so explicitly instead of decoding garbled UTF-8, so re-save source as UTF-8 via Notepad++ or VS Code before uploading.

### What is the local translation history for? Can I compare translations from different models?

Every translation tool keeps its own local history (browser IndexedDB). Multiple runs of the same file + target language are recorded per service / model / timestamp. Use Translation history at the top-right of the page to inspect and compare them with View, Compare, and Diff views — Diff supports Changes only and Swap entries — and to export the history as JSON, import it, or clear it. Everything stays on your machine and is never uploaded.

### Are subtitle files uploaded to your server? Is it private and secure?

File reading, parsing, output generation, settings, cache and history run locally in the browser. Translation requires sending the selected text and any required API credentials to the configured service, directly or via an enabled relay. Some providers use the built-in proxy or API relay by default, so the relay also receives request contents. Review the provider and relay privacy policies for sensitive text. API keys and settings are stored in browser localStorage; the translation cache and history use IndexedDB. They remain available after closing the page, subject to browser storage settings.

:::tip Two kinds of settings export
**Export shareable settings** strips API keys, API URLs and other credentials, so it is safe to share; **Back up with credentials** carries keys in plain text and is meant for private backups only.
:::

Source code is open on GitHub at [rockbenben/subtitle-translator](https://github.com/rockbenben/subtitle-translator) for self-hosting or auditing.

## Configuration

The translation tools share a rich set of options. For details, see:

- [Feature Guide](/en/guide/translation/info.md) — caching, multilingual translation, translation service settings, local history and comparison, timings, subtitle output and other tunables
- [Translation API Guide](/en/guide/translation/api.md) — supported translation APIs and large language models, plus relay / proxy and local model setup
- [FAQ](/en/guide/translation/faq.md) — API keys and privacy, local model connection, relay / CORS, translation speed, Docker deployment, and common issues
