> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# JSON Translator | i18n Batch Translation with JSONPath

:::tip Quick summary
JsonTranslate is a multilingual JSON translation tool built for i18n localization, supporting Google, Azure, DeepL(X), Qwen-MT and other translation APIs plus mainstream LLMs (DeepSeek, Claude, GPT, Gemini, and more). It offers five modes — All strings, Selected fields, Specific paths, i18n merge, and By entry — translating JSON files into multiple target languages while keeping the original JSON structure intact. The redesigned workbench adds a live inspector (matched strings, field preview, placeholder count, number warnings) and three result views — JSON, Key-value, Compare — and the default placeholder validation blocks any line where a translation drops or rewrites a placeholder.
:::

:::tip 30-second quickstart

1. Drag or paste your JSON file (or click Load sample); click Format JSON if indentation is messy
2. Check the input inspector: `X / Y strings matched` expands a preview of the fields to translate, while the placeholder badge and number warning chips flag risks
3. Pick a **mode** card:
   - Translate every string → **All strings**
   - Only fields like `title` / `description` → **Selected fields** (quick-pick or mapping)
   - Only JSONPath-matched nodes → **Specific paths**
   - i18n project (adds target-language fields to each object) → **i18n merge**
   - Entry lists (logs, error messages) → **By entry**
4. Keep Placeholder syntax on the default **Auto Detect**; pick source/target languages, click **Translate**
5. In the result area, switch between **JSON / Key-value / Compare** to verify — edit inline in Key-value, then copy or export

> JSON Translate is single-file only (no batch) — built for careful, targeted edits.

:::

[JsonTranslate](https://tools.newzone.top/en/json-translate) is a multilingual JSON translation tool designed specifically for developers and content creators. It supports translation APIs from Google, Azure, DeepL(X), Qwen-MT, and major LLMs (DeepSeek, Claude, GPT, Gemini, and more), helping streamline internationalization and localization processes. Whether you're building multilingual websites, applications, or working with multilingual datasets, JsonTranslate provides a simple and efficient solution to translate content in JSON files into multiple target languages.

![JSON Translate workflow animation: drag in a JSON file, pick source/target languages, batch translate in one click](/img/json-translate-en.webp "JsonTranslate usage demo")

## Translation Modes Overview

Translation modes are laid out as five cards in the Configuration panel — click a card to switch, and only the settings for that mode appear below it. The small number next to the section title counts the strings the current configuration matches.

| Card                | What it does                              |
| ------------------- | ----------------------------------------- |
| **All strings**     | Translate every string value in the JSON  |
| **Selected fields** | Pick keys, or map source to target fields |
| **Specific paths**  | Translate only JSONPath-matched nodes     |
| **i18n merge**      | Merge all target locales into each object |
| **By entry**        | Translate one field from a starting entry |

Numbers, booleans, and null are never translated because they are not string values — the All strings card also states that numbers, booleans, and null values are skipped automatically while keys and structure stay intact.

Below the cards sits the Placeholder syntax selector; in multi-language mode (except i18n merge) a Download as one ZIP switch appears too, followed by the collapsible Advanced settings. Switching mode or placeholder syntax clears the current results, so old translations cannot be paired with a new configuration.

### All strings (all keys)

Recursively traverses the entire JSON structure and translates all string-type values while preserving the original JSON hierarchy and structure. A root-level string value is translated too.

**Best for:**

- Translating all textual content in a full JSON file
- One-click translation without complex configurations

### Selected fields (quick-pick / mapping)

In this mode you specify particular field names to translate. The tool features **Field Quick-Pick Chips**: it scans the input JSON for valid string fields and shows them as clickable chips above the field input in the mode settings (click to add, click again to remove). When the JSON has many fields a filter box appears, with Select all / Clear actions.

Use the Original / Mapping segmented control under the mode card to pick one of two styles:

- **Original**: enter field names separated by commas (or click chips). These fields are translated and **overwrite their values** — right for "translate only X, keep everything else"
- **Mapping**: fill one row per pair, source field → target field (e.g. `en.prompt` → `ar.prompt`). Translations are written to the target field and the source field stays untouched; use Add mapping / Delete mapping to manage rows

Mapping-mode validation and messages:

- The target field must **already exist**: source fields with no structurally paired target node are skipped, and a `{count} items skipped because their target fields were missing` warning is shown afterwards
- The target field's current value must be a string or `null`, otherwise "Mapping targets must contain a string or null" aborts the run
- Multiple sources pointing at the same target raise "Multiple sources map to the same target" and abort the run
- At least one valid mapping is required before translation starts

**Best for:**

- Translating specific fields like `title` or `description`
- Keeping original data intact by outputting translations to separate keys

**Notes:**

- Fields are case-sensitive.
- Pure numeric keys can conflict with array indices — avoid numeric-only keys to reduce ambiguity.
- Keys containing dots (.) are interpreted as nested paths; avoid dots in key names or rename them to prevent misinterpretation.

### Specific paths (JSONPath)

Use JSONPath expressions to precisely locate one or more nodes and translate only the string values within them; strings inside a matched subtree are translated as well.

- Separate multiple paths with **commas** (`content,data.title`); commas inside brackets are preserved
- A path can point directly at a string leaf (e.g. `$.store.book[*].title`) or at an object / array
- You can also enter a node name; in that case only **first-level children** match
- Click a **Top-level nodes** chip under the mode card to add a first-level node path directly
- A path that matches nothing raises a clear "Invalid path or key" error instead of silently doing nothing

**Best for:**

- Translating only specific sections in a well-structured JSON dataset
- Improving efficiency by narrowing the translation scope in large files

### i18n merge (merge languages)

i18n mode is purpose-built for multilingual JSON structures. It aggregates translations inside the original JSON, making it ideal for building multilingual site/app files or managing a unified multilingual config.

#### How It Works

- The selected source language becomes the source field (e.g. `zh` means the source field is `zh`). If set to `auto`, the default source field is `en`. The mode card shows a **Source field** tag with the field used for this run.
- It walks every object containing the source field (array elements included) and adds a field for each target language at the same level.
- If a target-language field already exists, that object is skipped — so you can incrementally fill in languages on top of existing translations.
- With both i18n mode and Multi-Language Mode enabled, the tool produces one unified JSON containing the source language and all target languages, exported as a single file whose name carries an `.i18n` segment.
- If no source-language field is found at all, the tool reports an error with the expected shape instead of silently succeeding.

#### Example

```json
{
  "title": {
    "en": "Settings"
  }
}
```

With target languages `zh` and `fr`, the result is:

```json
{
  "title": {
    "en": "Settings",
    "zh": "设置",
    "fr": "Paramètres"
  }
}
```

### By entry

Treats the JSON as a list of entries: it pulls the same field out of every entry, translates it, and leaves the rest untouched. Supports field quick-pick chips in the mode settings.

**Structural requirement:** the JSON must be **two levels — entry → object**, i.e. each top-level key maps to an object holding the fields. For example:

```json
{
  "fetchError": { "message": "Request failed", "code": 500 },
  "authError": { "message": "Invalid token", "code": 401 }
}
```

Set **Field to translate** to `message` and only the two `message` values are translated; `code` is left alone.

**Configuration Options:**

- **Start entry** (optional): start from this entry; leave blank to start from the first. Useful when key order is meaningful and you only want the later part
- **Field to translate**: the field taken from inside each entry — **separate multiple fields with commas** (or click the quick-pick chips below). Note: if any listed field is missing from every entry (or isn't a string value), the whole run aborts with an error rather than skipping that field. Both inputs offer quick-pick suggestions; when the structure does not fit this mode the card shows a notice and suggests another mode (All strings / Selected fields / Specific paths).

**Best for:**

- Log or error-message files, translating only `message` while preserving `code`, `level`, and metadata
- Uniform configuration files where only specific fields need localization

## Workbench and result views

The workbench has three parts: the input area on the left (text box plus live inspector), the Configuration panel on the right (languages, provider, translation mode, placeholder syntax, advanced settings), and the result area below the input area once a run finishes.

### Input area and live inspector

The input card header holds Upload file / Clear, and the text box footer shows the character and line count. A row of inspector chips under the text box refreshes live as you type or change settings:

- **Format badge**: `JSON`; relaxed syntax such as comments or trailing commas shows `JSON5` (parsed as JSON5 before translating); a syntax error shows `Invalid JSON` and hides the match stats
- **`X / Y strings matched`**: X is how many strings the current mode will actually translate and Y is the total number of string values in the JSON. Click the count to expand **Matched strings preview** — one path and source text per row (Selected fields mapping mode shows `source path → target path`), up to 60 rows, with the rest collapsed into `N more not shown`. In i18n merge it only counts objects still missing a target locale, which makes incremental fills easy to verify
- **`N with placeholders`**: how many matched strings contain placeholders; hidden when Placeholder syntax is Off
- **Number warning chip**: either `Unsafe number precision` (red; hover to see the `line:column: number` location) or `High-precision decimal` (amber), whichever is detected
- **Configuration hints**: before fields are filled in it shows Select or enter fields to translate; when the configuration matches nothing it shows No strings match current settings, sometimes with a suggestion button such as Switch to i18n merge

When the input is empty, **Load sample** fills in a mode-specific example JSON — handy for learning each mode structure requirement. **Format JSON** appears while the input is not yet two-space indented (and has no unsafe numbers); clicking it clears old results first, then reformats.

:::tip
The inspector is a live preview only. For very large or deeply nested input it pauses with a notice, and translation still works.
:::

### Live results panel

While translating, the progress dock embeds a **Live results** panel: one row per translated value (`#index / original / translation`), failed items tagged **Not translated**, and the number next to the title counting items shown so far (the list keeps at most 200 rows, so it stops growing past that).

- Collapse / Expand the panel; a collapsed panel stops refreshing during the run
- Scrolling up pauses auto-follow and shows a Jump to latest button
- Before any item succeeds it shows Waiting for the first item… or No items translated yet this run — see the failure details below

### Three result views

When a run finishes, a result card appears below the input area with a view switch at the top:

| View          | Contents                                                           |
| ------------- | ------------------------------------------------------------------ |
| **JSON**      | The full translated JSON, editable                                 |
| **Key-value** | Field-by-field source and translation pairs; translations editable |
| **Compare**   | Source and translated JSON side by side, changed lines highlighted |

The result card header holds Copy / Copy node / Export; in multi-language mode a language tab strip appears above the card so you can switch between each target language translation (edited languages carry a dot), plus Export all. Once the result has been edited, an **Edited** tag and a **Reset edits** button appear.

#### JSON

Shows the full translated JSON and behaves like a regular text box, so you can edit it directly. If the text stops being valid JSON the view is tagged Invalid JSON format and Copy / Export still use the current text; Key-value needs valid JSON to list pairs.

#### Key-value

- **Search**: filter by path, source, or translation (case-insensitive)
- **Filter**: switch between `All (N)` and `Translated (N)`; a pair counts as translated when it differs from its source
- **Count**: the right side shows `X / Y` — loaded pairs / pairs matching the current filter
- **Rows**: Path / Original / Translated (editable); edits write back immediately and replace only that value, without reformatting the rest of the JSON text
- **Paging**: up to 100 pairs load at a time; click Load N more for the rest
- **Reset**: the Edited tag and Reset edits at the top of the card restore the original translations from this run in one click

The review preview is capped: past the cap a notice says The review preview reached its limit. Copy or export the full translation. A failed single write-back reports Could not update this field. Check the JSON and try again.

#### Compare

The left and right panes show the Original and Translated JSON with line numbers and synced scrolling; differing lines are highlighted, and the translated pane is tagged with its target language. Use it for a quick structural scan, then go back to Key-value for line-by-line fixes.

### Results stay aligned with the source

Every result remembers the source it was translated from:

- The Original column in Compare and Key-value always uses the source snapshot captured for that run, so later edits in the input area never mix new source with old translations
- Changing the source language, translation mode, or placeholder syntax clears results; changing target languages clears or hides results that no longer match the current language setup
- In the other modes, editing the input area does not clear the result card immediately (comparison still uses the snapshot); click Translate again when you want output for the new source
- The i18n merge (multi-language) output and a pending ZIP retry are stricter: editing the source invalidates them and requires a new run
- Retry failed lines only re-runs failed items; if the source changed after that failure the tool re-runs the whole round instead of mixing new source into old results

## Placeholder syntax

Placeholders inside JSON values — `{name}`, `{{count}}`, `{count, plural, ...}` — are the easiest thing to lose in translation. The **Placeholder syntax** selector sits under the mode cards (its tooltip: protects ICU plural and i18next variable placeholders during translation):

| Option          | Behavior                                                                                                           |
| --------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Auto Detect** | Default. Recognizes both ICU MessageFormat and i18next syntax (even mixed) and validates that placeholders survive |
| **i18next**     | Validates only i18next `{{variable}}` syntax — right for pure i18next projects                                     |
| **Off**         | No placeholder validation, fastest; not suitable for strings that contain placeholders                             |

- Auto Detect also handles target-language plural category differences (e.g. English one/other vs Chinese other only); a pure cardinal plural may collapse to `{count}`
- A line whose translation changes, drops, or adds placeholders is treated as failed: the original text is kept and the line is listed in the failure panel; if retries still fail validation, the original stays
- When the source's own ICU syntax is invalid, the tool does not force a translation and reports "The source contains invalid ICU plural or select syntax. The original text was kept."
- The input inspector `N with placeholders` badge flags placeholder-bearing strings before you run; switching syntax off hides it, and switching syntax clears the current results
- Cached entries are re-validated against the current placeholder rules: a cached translation that no longer passes is discarded and requested again, so switching syntax never silently reuses an unvalidated result

## Number precision protection

JSON numbers pass through JavaScript number handling when parsed and exported, so out-of-range values can change. The input inspector flags them up front (hover for the exact `line:column: number` location), and the tool scans the whole source again before translating:

- **Integers beyond the safe range**: the inspector shows Unsafe number precision (red); clicking Translate aborts with an error pointing at the location (`line:column: number`). Convert the value to a string (e.g. `"9223372036854775807"`) and translate again
- **High-precision decimals**: the inspector shows High-precision decimal (amber); the run warns that values may be rounded on export and continues, so verify those values afterwards
- Format JSON is not offered while unsafe numbers exist; once validated, the source is pretty-printed with two-space indentation before translation. Only string values are changed — numbers, booleans, null, and structure stay as they are

## Export and ZIP

- **Result card and language tabs**: in multi-language mode a language tab strip appears above the result card (edited languages carry a dot) to switch between target languages; i18n merge produces a single merged output. The card header holds Copy / Copy node / Export, plus Export all for multiple languages
- **Copy / Copy node**: Copy yields the full JSON; Copy node strips the outermost `{}` or `[]` and copies the inner content, ready to paste into a host object
- **Export / Export all**: export one language at a time or every language at once; filenames follow the custom template in Advanced settings
- **Auto export** (Advanced settings): downloads immediately after processing and skips the result preview — handy for multi-language runs
- **ZIP packaging** (multi-language, non-i18n merge): collects all translations of the same file into one archive so the browser does not block repeated downloads. If packaging fails during auto export the page shows ZIP export failed. Translations were kept. with a **Retry ZIP export** button; retry rebuilds the archive from the current reviewed translations, never reverting to old ones, and does not re-run the translation. Manual Export all packages with the same toggle, but a failure there has no retry button — click Export all again
- **i18n merged output**: a single file whose name carries the `.i18n` segment (e.g. `data.i18n.json`), so it never collides with the source

## Local translation history and timings

Click **Translation history** at the top-right of the page. History is stored per tool (subtitle, Markdown, and JSON each have their own) in this browser (IndexedDB) and never uploaded. The left side groups by file + target language with one record per run (service / model / elapsed time / timestamp); search files, languages, or models at the top, and switch between All and Comparable. The right side offers View, Compare, and Diff (the switcher appears once a group has at least two runs), with Changes only and swap A/B in Diff view; histories can be exported, imported, or cleared.

While translating, the progress dock on the left shows the current phase (checking connection / translating / rate-limited cooldown), language, line count, and timer; after cancelling you can Resume translation from the checkpoint (or Translate again when cache is off). Failed lines land in the failure panel with Retry failed lines.

After every run, expand **Translation timings** under the progress dock for a per-file, per-language breakdown of elapsed time and status.

## Translation service settings

Pick the language and service in the Configuration panel, then open **Translation service settings**: the left side is a searchable provider list with All / Configured filters, and the right side has Service config and LLM prompts (global) tabs. In Service config, endpoint chips switch the API URL in one click and link to the provider's API Docs; the API key field notes "Saved in this browser and sent with requests to the selected service. If a built-in proxy or custom relay is used, it also receives the key and text". The export button splits into Export shareable settings (no credentials) and Back up with credentials (plain-text API keys, with a confirmation warning). See the [Feature Guide](/en/guide/translation/info.md) for the full reference.

## Features Overview

### Field mapping

In Selected fields, Original mode makes input and output use the same node; Mapping mode writes translations to different nodes (A→B, C→D). Both are configured under the mode card: switch to Mapping and edit the rows.

### How JSON key names work

JSON stores data as key-value pairs, and the key uniquely identifies each item — JsonTranslate uses keys for precise targeting:

- `downvote.message`: a nested key name — `downvote` is the outer key, `message` lives inside it
- `提示词.message`: `提示词` is a key that holds an object, which in turn holds `message`
- `share.owner`: the key itself contains a dot (`.`), which JSONPath reads as one nesting level, so it cannot be matched literally. Rename such keys (e.g. `share_owner`) or use the field quick-pick in Selected fields

```json
{
  "downvote": {
    "message": "Downvote"
  },
  "提示词": {
    "message": "prompt"
  },
  "share.owner": {
    "name": "rabbit"
  },
  "data": {
    "title": {
      "id": "001",
      "name": "cabbages"
    }
  },
  "content": [
    {
      "id": "001",
      "value": "Hello, cabbage."
    },
    {
      "id": "002",
      "value": "Hello, Radish."
    }
  ]
}
```

## Frequently Asked Questions

### Which translation engines and file sizes does this JSON translator support?

Browser-side JSON i18n translator: source never leaves your machine, and the API key is saved in this browser and sent with requests to the selected service. Built-in services include Google free tier (zero config), DeepSeek, Claude, GPT, Gemini, DeepL, Azure, and Qwen-MT, plus any OpenAI-compatible endpoint (Ollama / LM Studio / vLLM self-hosted). Five modes: All strings, Selected fields, Specific paths (JSONPath), i18n merge, and By entry, with a live workbench inspector and three result views. IndexedDB cache gives incremental builds — only changed keys re-call the API.

### Should I use machine translation or AI/LLM for translating JSON? How do I choose?

Pick by JSON value length: short UI strings (button labels, menu items, error messages) — machine translation works (**Google free tier** costs nothing, 5000 chars/call limit); longer text (product descriptions, tutorials) — use AI/LLM (**DeepSeek** value pick; **Claude** for terminology consistency; add a glossary in the System prompt to lock brand names, SKUs, and API terms). Full engine comparison in the [API guide](/en/guide/translation/api.md); configs are shared across all three translation tools.

### Does it support next-intl, i18next, vue-i18n, and react-intl JSON formats?

Yes to all. next-intl and vue-i18n nested object structures, i18next flat-key namespaces, and react-intl ICU MessageFormat placeholders are all handled correctly. The default Auto Detect mode validates that ICU and i18next placeholders survive translation (mixed syntax and plural branches included); `{name}`, `{count, plural, ...}`, and `{0}` are never rewritten, and a line that fails validation keeps its original text and lands in the failure panel. The input inspector `N with placeholders` badge flags placeholder-bearing strings before you run. Use Selected fields to translate values without touching keys, or i18n merge to aggregate multiple languages directly into the source JSON (e.g. `{en: "Settings", zh: "设置"}` structure).

### How do I translate JSON into multiple languages at once?

Enable Multi-Language Mode to select multiple target languages. Outside i18n merge, a language tab strip appears above the result card so you can switch between each language translation; Export saves the current language and Export all saves every language at once. i18n merge combines all target languages into one JSON whose filename carries an `.i18n` segment (e.g. `data.i18n.json`) so it never collides with the source. Auto export downloads immediately, and multi-language runs can be packaged as a ZIP; if ZIP packaging fails the translations are kept and Retry ZIP export rebuilds the archive from the current reviewed translations.

### How do I use JSONPath to translate only specific nodes? For example, only product name fields.

Specific paths accepts standard JSONPath expressions: `$.products[*].name` translates every product name field and `$..title` recursively translates all title fields; multiple paths are comma-separated (commas inside brackets are left alone), and Top-level nodes chips add a first-level path directly. A path can point at a string leaf or at a subtree; paths that match nothing raise a clear error instead of being skipped silently. To write results to new fields (e.g. `name` → `name_zh`), use the mapping mode of Selected fields. Caveat: key names containing dots (.) are misread as nested paths — best avoided.

### Will JSON keys and nesting structure break after translation?

No. The tool only translates values — keys, nesting hierarchy, and array structures are fully preserved. Translated files work directly in React, Vue, and other frontend i18n frameworks. After a run you can review every field in Key-value or Compare; edits replace only the value and never reformat the rest of the JSON text. Note that integers beyond the safe range abort the run before translating (export would lose precision), while high-precision decimals trigger a rounding warning.

### What if I need to translate Markdown or subtitle files instead of i18n JSON?

For Markdown documents (.md, .mdx), use [Markdown Translator](/en/guide/translation/md-translator/index.md) — preserves code blocks, LaTeX formulas, and Front Matter metadata. For subtitle files (SRT/ASS/VTT/LRC), use [Subtitle Translator](/en/guide/translation/subtitle-translator/index.md) — preserves timecodes and ASS style tags. All three translation tools share the same engine configurations and translation cache, so switching between them requires no re-setup.

### Are JSON contents uploaded to your server? Is privacy safe for large files?

Fully client-side: file reading, parsing, and translation requests all happen in your browser — original content never touches our servers. LLM engine requests normally go directly from your browser to your configured API endpoint (OpenAI, DeepSeek, etc.); DeepL / Nvidia NIM go through the built-in proxy by default, and YandexGPT, OpenCode, TokenHub and friends enable **API relay** by default — those channels only forward requests and never record content. API keys and settings live only in local browser storage (localStorage) and travel with requests to the selected service or relay. Translation cache and local translation history both use browser IndexedDB and persist across sessions.

:::tip Two kinds of settings export
**Export shareable settings** strips API keys, API URLs and other credentials, so it is safe to share; **Back up with credentials** carries keys in plain text and is meant for private backups only.
:::

The IndexedDB cache also supports incremental updates across builds — only changed keys trigger new API calls, saving cost. Source code is open on GitHub at [rockbenben/json-translate](https://github.com/rockbenben/json-translate) for self-hosting or auditing.

## Configuration

The translation tools share a rich set of options. For details, see:

- [Feature Guide](/en/guide/translation/info.md) — caching, multilingual translation, translation service settings, local history and comparison, timings, subtitle output and other tunables
- [Translation API Guide](/en/guide/translation/api.md) — supported translation APIs and large language models, plus relay / proxy and local model setup
- [FAQ](/en/guide/translation/faq.md) — API keys and privacy, local model connection, relay / CORS, translation speed, Docker deployment, and common issues
