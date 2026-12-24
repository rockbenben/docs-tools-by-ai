> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Chinese Converter

[Chinese Converter](https://tools.newzone.top/en/chinese-conversion) is a fully-local Chinese text converter supporting Simplified, Traditional (Taiwan / Hong Kong, each with a character-form-only and a regional-vocabulary variant / OpenCC mode), and Japanese Shinjitai — any direction. The workbench opens with side-by-side input and result panes, followed by the Traditional ➔ Simplified / Simplified ➔ Traditional buttons with an explicit **Traditional variant** selector, and finally the low-frequency options and custom-replacement strip.

![Chinese Converter interface](/img/chinese-conversion-en.webp "Chinese Converter interface")

## Supported language codes

The tool uses 7 internal codes:

| Code  | Meaning                                                               |
| ----- | --------------------------------------------------------------------- |
| `cn`  | Simplified Chinese                                                    |
| `tw`  | Traditional Chinese (Taiwan) — character form only                    |
| `twp` | Traditional Chinese (Taiwan) + regional vocabulary swaps (e.g. 视频↔影片) |
| `hk`  | Traditional Chinese (Hong Kong) — HK-specific forms                   |
| `hkp` | Traditional Chinese (Hong Kong) + regional vocabulary swaps           |
| `t`   | OpenCC-mode Traditional — standard form conversion                    |
| `jp`  | Japanese Shinjitai (modern kanji forms)                               |

## Page layout

Three tiers, top to bottom:

1. **Comparison workbench**: input area (upload + text box, Clear all) on the left, result area (empty hint, result card, batch progress and report) on the right
2. **Conversion bar**: Traditional ➔ Simplified / Simplified ➔ Traditional on the first row with the five **Traditional variant** options; Custom script (source / target dropdowns, swap, Custom conversion) on the second row
3. **Options and rules strip**: Smart line break, Single file mode, Auto export, plus the custom-replacement toggle, rule counts, and Manage rules

A single text is compared in side-by-side panes; when several files are queued the panes stack — input on top, batch report below.

## Quick conversion

The two main buttons convert to and from the variant selected under **Traditional variant**:

| Selected variant        | Traditional ➔ Simplified (t2s) | Simplified ➔ Traditional (s2t) |
| ----------------------- | ------------------------------ | ------------------------------ |
| OpenCC standard (t)     | `t → cn`                       | `cn → t`                       |
| Taiwan (tw)             | `tw → cn`                      | `cn → tw`                      |
| Taiwan + terms (twp)    | `twp → cn`                     | `cn → twp`                     |
| Hong Kong (hk)          | `hk → cn`                      | `cn → hk`                      |
| Hong Kong + terms (hkp) | `hkp → cn`                     | `cn → hkp`                     |

The two "+ terms" options show a vocabulary-conversion example on hover. Your choice is remembered next time.

## Custom script

For other combinations (tw↔hk, t↔jp, etc.):

1. Pick the source and target under **Custom source script** / **Custom target script** (all 7 codes are available)
2. Click the **swap** button between them to reverse the pair
3. Click **Custom conversion**

⚠️ Note: custom replacements only apply when one side is Simplified. When a custom pair doesn't touch Simplified (e.g. tw↔hk) and rules exist, that row shows "⚠ Custom replacement rules are inactive for this direction (requires source or target to be Simplified)".

## Conversion options

The bottom strip holds three toggles:

- **Smart line break** (off by default): re-merge lines broken by OCR / PDF copying based on Chinese punctuation and re-detect paragraphs
- **Single file mode** (off by default): process one file at a time; a new upload replaces the current one
- **Auto export**: download the result right after conversion and skip the preview; hidden when 2+ files are queued (batch mode already exports each file)

At the far right is the custom-replacement strip: the toggle, current s2t / t2s rule counts ("No rules yet" when empty), and the **Manage rules** button.

## Custom Replacement Rules

The tool's power feature — a user-editable list of terms that should NOT be converted.

### How it works

- **s2t rules**: applied during Simp→Trad (`from` is Simplified word, `to` is the Traditional form to preserve)
- **t2s rules**: applied during Trad→Simp
- The two rule sets are stored and managed independently

### When it's applied

The custom replacement rules **only applies when one side is Simplified**:

- ✅ `cn → tw/twp/hk/t/jp` → applies **s2t rules**
- ✅ `tw/twp/hk/t/jp → cn` → applies **t2s rules**
- ❌ `tw ↔ hk`, `t ↔ jp` and other pure-Traditional pairs → rules skipped
- ❌ When the master toggle is off → no rules applied

### Managing rules

Click **Manage rules** in the custom-replacement strip to open the drawer:

- Switch between s2t / t2s direction tabs
- Add, edit, delete individual rules (from → to)
- Batch import / export (the dictionary is shared with the Chinese Novel Formatter tool)

### Typical use cases

- Force the Simplified "机器人" (robot — a common tech term where the Simplified character is preferred) to stay as "机器人" during Simp→Trad instead of becoming "機器人"
- Preserve Simplified forms of brand names regardless of conversion direction
- Add Traditional-form proper names to t2s rules to prevent incorrect simplification

## File upload

- Drag-and-drop or click; supports `.txt`, `.csv`, `.json`, `.md`, subtitle formats and other text formats
- Multi-file by default — drop a batch and process them all at once
- In multi-file mode the textarea is hidden and each file exports under its original name; in single-file mode you can edit the text before converting

## Result card

Batch processing saves successful, nonempty results. One output saves directly; two or three can be packed as ZIP, and four or more are packed automatically. Check the batch result before retrying. If ZIP saving fails, retry it or save the files separately without converting them again.

After a single-text conversion the result card shows:

- The **conversion direction** next to the title (source script → target script)
- A **change count** such as "3 changes (12 chars)", or "No character changes detected"
- **Edit / Highlight diff**: switch between an editable result box and a diff view that marks each change (hover shows "original → converted"). Long texts skip diff highlighting with a notice
- **Copy**: one-click clipboard
- **Export**: download under the original filename (or `jianfan.txt`)
- **Result ➔ Source**: write the result back into the input area for the next step

With **Auto export** enabled, the preview is skipped and the result downloads immediately. In batch mode the result area shows a per-file report like "Batch complete. N of M files output."

## Use cases

- **Document localization**: sync content across Mainland / Taiwan / Hong Kong audiences
- **OCR cleanup**: pair with Smart line break to repair scanned text
- **Academic / classical texts**: use the custom replacement rules to preserve proper names and technical terms
- **Content creation**: publish blogs and novels in both Simplified and Traditional versions
- **Batch data**: process `.json` / `.csv` / multiple TXT files containing Chinese fields

## Why local-only?

Built on [js-opencc](https://github.com/rockbenben/js-opencc) (a JavaScript port of [OpenCC](https://github.com/BYVoid/OpenCC)) with dictionaries synced from upstream. Runs entirely in your browser — **files never leave your machine**, safe for sensitive material.
