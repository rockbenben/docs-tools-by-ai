> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Subtitle Translator | Batch AI Translation for SRT, ASS/SSA, VTT, LRC, SBV

:::tip Quick summary
Subtitle Translator is a free online batch subtitle translator supporting SRT, ASS, SSA, VTT, LRC, and SBV formats across 130+ languages. Block-compression plus parallel translation finishes a full TV episode in \~1 second. It also offers context-aware translation, a live line-by-line result stream, local cache reuse, and both free and commercial translation APIs plus AI LLM endpoints (including local Ollama / LM Studio / koboldcpp and the translation-specialized TranslateGemma / MiLMMT). The redesigned workbench splits input, configuration and results into distinct areas and adds a local translation history, result comparisons, and per-file / per-language timings.
:::

:::tip 30-second quickstart

1. **Drag** or **paste** your subtitle file (`.srt` / `.ass` / `.ssa` / `.vtt` / `.lrc` / `.sbv`)
2. Pick the **target language** (source defaults to Auto-detect) and the **output mode** (Translated / Bilingual / Both)
3. Click **Translate** — exported in seconds; for multi-language output the filename auto-appends the language code (e.g. `movie.zh.srt`, `movie.fr.srt`)

No API key required — runs on free **GTX** by default. For higher quality, open **Translation service settings** on the right and switch to **DeepSeek** (best value) / DeepL / Claude; see the [API guide](/en/guide/translation/api.md).
:::

In recent years, with the rise of online video, translations of popular foreign films and series are mostly handled by video platforms, while the once-active fansub groups have gradually faded from public view. However, the demand for subtitles for niche and self-made videos has not been effectively met, leading to a continuous increase in the number of videos without subtitles. To solve this problem, the Whisper tool can be used to automatically generate subtitles for these "raw" videos, which can then be translated into other languages using a translation API. For specific steps, you can refer to the article: [Can't find subtitles? Whisper lets you understand Japanese dramas even if you don't know the language](https://newzone.top/posts/2022-11-18-whisper_ai_subtitles.html).

To address issues in the market such as slow translation speeds, lack of batch processing, and the need for manual intervention, I developed a free and comprehensive subtitle translation tool—[Subtitle Translator](https://tools.newzone.top/en/subtitle-translator). The tool supports multiple subtitle formats, including `.srt`, `.ass`, `.ssa`, `.vtt`, `.lrc`, and `.sbv`, and features second-level translation speeds to significantly improve efficiency. I have successfully transcribed over 500 videos, and the translated subtitle files can be viewed at [whisper-subtitles](https://github.com/rockbenben/whisper-subtitles).

## Special Features

!["Batch Translation"](/img/subtitle-translator-en.webp "Batch Translation")

- **Second-level Translation**: Utilizes chunk compression and parallel processing of subtitle text to finish an episode in seconds (the GTX interface is slightly slower).
- **Batch Translation**: Process hundreds of subtitle files at once. When the run finishes you get an aggregated success/failure summary (e.g. "Exported (3/5)") — no need to check each file individually.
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

## Context-Aware Translation

_Context-Aware Translation_ (exclusive to AI models) sends subtitles to the Large Language Model in batches, accompanied by a small amount of preceding and succeeding context, ensuring more coherent character dialogue and a more natural tone.

Two parameters under Translation service settings → Service config → Call parameters fine-tune this process:

- **Concurrent lines**: Determines the number of main content lines to be translated in each batch.
- **Context lines**: Controls the number of preceding and succeeding lines included as context.

### Tuning Strategy

- **Increase Values**: Faster throughput and richer context, but heavier requests. More likely to hit API rate limits, token limits, or context caps. Requires high-performance API/LLMs.
- **Decrease Values**: Lighter individual requests and higher fault tolerance, but the immediate context available for the model to reference will be reduced.
- **Error Handling**: If you encounter errors such as 429, empty responses, or "context length exceeded," try lowering these parameters or increasing the request interval.

⚠️ **Small local model tip**: Local models under 14B are prone to misaligned output or dropped lines in context mode (dropped lines fall back to the original text). Two solutions:

- **Simple fix**: Turn off the "Context-Aware Translation" toggle to switch to line-by-line concurrent mode (default 10 concurrent). Fast and reliable, at the cost of slightly reduced consistency between adjacent lines.
- **Keep context**: Lower "Context lines" to 20-30, and use a 14B+ instruction-tuned model (Qwen3-14B/32B, Gemma 3 27B-it, etc.).

For pure translation needs, also consider the standalone **TranslateGemma** or **MiLMMT** services in the service list (not by entering a model name under "Custom OpenAI-compatible") — they are seq2seq line-by-line services with no marker structure, the most reliable option for local deployment. Which one depends on the languages you need — see [FAQ: which model for local translation](/en/guide/translation/faq.md#which-model-should-i-pick-for-local-translation).

## Frequently Asked Questions

### Which subtitle formats are supported? Can it translate SRT, ASS, VTT, and LRC?

Six formats supported: SRT, ASS, SSA, VTT, LRC, and SBV. SRT/VTT fit YouTube, HTML5 players, and creator dashboards (export YouTube captions with yt-dlp); ASS/SSA fit Aegisub and anime fansubs, with line-leading position tags (e.g. `\an8`) auto-restored after translation; LRC fits music lyrics; SBV is what YouTube's caption editor exports. File encoding (UTF-8 / UTF-16 / GBK / Shift-JIS) is auto-detected via jschardet. Complex inline ASS effect tags (colors, animation, karaoke) are simplified during translation.

### Should I use machine translation or an AI/LLM for subtitles? Which is best quality, which is cheapest?

For subtitle dialogue, AI/LLM clearly wins on naturalness. **DeepSeek** is the value pick for larger batches; **Claude** or **GPT** give natural dialogue; **Gemini**'s long context handles book-length subtitles. For zero-cost quick previews use **Google**, for European languages **DeepL**. Full engine comparison and signup links in the [API guide](/en/guide/translation/api.md); configs are shared across all three translation tools.

### How do I preserve names, brands, and proper nouns so they aren't mistranslated?

Use the Glossary instead of the system prompt: click the glossary chip next to Translation service settings and add source word → required translation pairs. Only terms that actually appear in a request are injected, and all LLM services plus Qwen-MT honor them. Especially recommended for TV series — every episode shares the same term base, so names stay consistent; multiple presets and TSV import/export are supported. Plain machine translation (Google, DeepL, etc.) has no in-model glossary channel and needs manual post-processing. See [Feature Guide → Glossary](/en/guide/translation/info.md#glossary).

### Do I need to add "preserve line count / numbering / timecodes" instructions to my system prompt?

No. The tool extracts structural metadata (timecodes, cue numbers, ASS headers, VTT cue IDs) locally and sends only the dialogue text to the translation engine, then re-inserts the result at the original indices — the model never sees the timecodes, so it cannot disrupt them. Keep your system prompt focused on translation style and character tone (terms belong in the Glossary, see previous question); adding format-preservation directives wastes tokens and can prompt the model to inject stray line numbers or timestamps into the output. Unlike tools that dump the entire SRT/VTT into the LLM, this tool uses a structural separation architecture — timecodes are 100% controlled by local code.

### How do I create bilingual subtitles for YouTube or language learning?

Set Translation output → Output mode to Bilingual, then use Bilingual order to put the translation above (recommended for language learning) or below (recommended for watching foreign shows). For SRT/VTT sources, Bilingual format lets you choose ASS (separate font/color styling) or SRT. Upload the result to Bilibili's subtitle system or YouTube community captions, or embed ASS in Premiere/DaVinci Resolve. Choose Both to keep a translated-only copy as well.

### How do I proofread and revise the translation after translating? Can I edit it line by line?

In single-file Translated mode with no failed lines, a side-by-side Bilingual review panel appears below after translation: original on the left, translation on the right, one row per cue. Edit any line directly in the translation column. The top bar searches the source or translation, Edited only filters to changed rows, and Reset line reverts a bad edit; more than 30 rows paginate automatically. Unapplied edits are not lost: Copy and export use the current draft, and Apply & download writes it back to the result and downloads the revised subtitle with timecodes preserved. Subtitle source shows the whole translated file. Alternatively, Extract text exports the original dialogue for an external AI to revise against your translation.

### How many subtitle files can I batch translate at once? What about a whole season of episodes?

Batch upload an entire season's subtitles for simultaneous translation with no hard file limit (actual limit depends on your translation engine's concurrency and API quota). Each file translates and caches independently (IndexedDB), so refreshing the page doesn't lose translated files. Per-run timings appear under Translation timings, and the output plus run metadata are written to the local translation history so you can compare models. For shared terminology across episodes, keep a Glossary — all files use the same term base.

### How do I convert SRT to ASS? Do I need a separate subtitle format converter?

The tool is not a general format converter: single-language exports keep the source format (SRT stays SRT, VTT stays VTT, ASS/SSA stays ASS/SSA, LRC stays LRC). For ASS bilingual subtitles, set Output mode to Bilingual and Bilingual format to ASS — SRT / VTT sources are converted to ASS with `\an8` position tags kept and the selected styles applied; native ASS can also be restyled via Native ASS style. For plain SRT ↔ VTT conversion use Subtitle Edit / ffmpeg, or normalize the timecodes with the main site's text tools. Note: identical source and target language are blocked, so a real translation pass is required.

### Can I convert subtitles to plain-text scripts? Or export only specific lines?

The 'Extract text' button extracts the dialogue text without timecodes or cue numbers (auto-copied to clipboard) — useful for language learning materials, podcast scripts, AI training data, or voice-actor handoffs. For more granular line-level editing (filter by keyword, batch-replace terms, add prefix/suffix, sort/dedupe), pair with the [Multi-Function Text Processor](https://tools.newzone.top/en/text-toolbox) — its regex matching and line operations cover most subtitle cleanup tasks. For splitting very long subtitles by time or character count, use [Text Splitter](https://tools.newzone.top/en/text-splitter).

### How do I fix subtitle timing mismatch or encoding (□□□) issues after translation?

The tool only translates text and never modifies timecodes. Timing mismatches after translation usually stem from framerate inconsistencies (23.976 vs 25 fps) in the source — fix with Aegisub or Subtitle Edit. For encoding, the tool tries strict UTF-8 first, then BOM-marked Unicode (UTF-16/32), then samples the file with jschardet; when it cannot decide it says so explicitly instead of decoding garbled UTF-8, so re-save source as UTF-8 via Notepad++ or VS Code before uploading.

### What is the local translation history for? Can I compare translations from different models?

Every translation tool keeps its own local history (browser IndexedDB). Multiple runs of the same file + target language are recorded per service / model / timestamp. Use Translation history at the top-right of the page to inspect and compare them with View, Compare, and Diff views — Diff supports Changes only and Swap entries — and to export the history as JSON, import it, or clear it. Everything stays on your machine and is never uploaded.

### Are subtitle files uploaded to your server? Is it private and secure?

Fully client-side: file reading, parsing, and translation requests all happen in your browser — original content never touches our servers. LLM engine requests normally go directly from your browser to your configured API endpoint (OpenAI, DeepSeek, etc.); DeepL / Nvidia NIM go through the built-in proxy by default, and YandexGPT, OpenCode, TokenHub and friends enable **API relay** by default — those channels only forward requests and never record content. API keys and settings live only in local browser storage (localStorage) and travel with requests to the selected service or relay. Translation cache and local translation history both use browser IndexedDB and persist across sessions.

:::tip Two kinds of settings export
**Export shareable settings** strips API keys, API URLs and other credentials, so it is safe to share; **Back up with credentials** carries keys in plain text and is meant for private backups only.
:::

Source code is open on GitHub at [rockbenben/subtitle-translator](https://github.com/rockbenben/subtitle-translator) for self-hosting or auditing.

## Configuration

The translation tools share a rich set of options. For details, see:

- [Feature Guide](/en/guide/translation/info.md) — caching, multilingual translation, translation service settings, local history and comparison, timings, subtitle output and other tunables
- [Translation API Guide](/en/guide/translation/api.md) — supported translation APIs and large language models, plus relay / proxy and local model setup
- [FAQ](/en/guide/translation/faq.md) — API keys and privacy, local model connection, relay / CORS, translation speed, Docker deployment, and common issues
