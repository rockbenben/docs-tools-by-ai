---
head:
  - - meta
    - property: og:title
      content: Translation Tools Changelog - Feature Updates & Bug Fixes | Tools By AI
description: See what changed in our translation tools over time, written for everyday users — new features, usability improvements and bug fixes, including milestones like AI context translation and multi-language support.
---

# Changelog

This page records **changes you can actually notice** — new features, tweaks and quality-of-life improvements. Internal refactors and day-to-day fixes are no longer listed.

**Milestones**: the project was open-sourced and localized in 2025; Glossary arrived in 2026.06; the site got a new look and rebuilt workbenches in 2026.11.

Upcoming features: add AI polishing for translated subtitles.

## 2026.11

- **Brand-new interface**: a Craft Studio theme, a tools dashboard on the home page, a search box at the top (press `/`), and light / dark themes. Every tool page now follows the same "description → workbench → FAQ → related tools" layout, and you can drop files anywhere on the input card.
- **Translation workbench**: input on the left, settings on the right, results underneath. Translation service settings lets you search services, switch between service config and prompts, test a connection in one click and open the official docs.
- **Translation history**: each tool keeps a local record of every translation (never uploaded). Review runs by file and language, compare two side by side or diff them, and export a backup. After a run you can expand the timing details for each file × target language.
- **Markdown translation**: Front Matter, code blocks, formulas and links are detected automatically and marked Protected / Will translate — click one to change it. Review results in Preview / Compare / Source; edits are marked Edited and can be reset in one click.
- **JSON translation**: while you type you see "X / Y strings matched", placeholder and number-precision warnings, and can preview the fields to translate; the modes are now five simple cards. Review translations row by row (search, translated-only filter, paging, inline edits), or check the JSON view and the Compare view.
- **Multi-language**: one result card with language tabs, ZIP download in one go, and the source language is skipped automatically.
- **Subtitle translation**: choose translation only, bilingual, or both, with configurable order and format; seven ASS style presets; the bilingual review panel supports search, an edited-only filter and per-row reset.
- **Batch tools**: the data batch workbench now dedupes and extracts columns as you type, with text and table previews and automatic TSV / CSV detection.
- **JSON workbenches rebuilt**: all seven JSON tools now use live workbenches — fields / arrays / objects are discovered automatically and chips build rules with a click; configure on the left and preview on the right with no Start button. Extraction offers Lines / Comma / SQL IN / JSON array output, while edit, insert, swap, map and match all show before/after comparisons plus missing-key and unmatched warnings.
- **Safer by default**: settings export comes in shareable and with-credentials versions; subtitles, Markdown and JSON each have format protection so a bad model reply never lands in your output; JSON protects placeholders like `{name}` and `{{count}}`; switching to your own endpoint no longer replays old translations.
- **Providers and languages**: the DeepL / Nvidia NIM built-in proxy moved to a new domain; 133 languages are now available.

## 2026.09–10

- **Subtitles**: edits in the bilingual review panel write back live, and unapplied edits block copy and export so downloads never lag the screen; multi-language runs list the languages actually exported; SSA subtitles are supported; bilingual files are named `movie.{lang}.bilingual.ass`.
- **AI thinking effort**: levels now match what each model actually offers (Min / Low / Medium / High / Max) instead of switches that could not really be turned off.
- **Bookmarks and text tools**: Flare bookmark import handles HTML escapes, IMGPrompt dedupes names better, and the novel text cleaner is less likely to delete body text; Edge free translation moved to a new endpoint.
- Tools with their own repositories link the source button to that repository, and the brace expander shows an example right away.
- **Providers**: Azure OpenAI moved to the new API (no more `apiVersion` field); OpenCode Go joined as a subscription plan; Custom has quick-address buttons for 9Router and OmniRoute.
- **Faster pages**: dialogs, panels and scripts you are not using are no longer loaded up front, making the first view noticeably lighter.
- **Accessibility and visuals**: visible keyboard focus, readable text contrast in dark mode, no horizontal overflow on narrow screens; Hungarian added, bringing the interface to 19 languages.

## 2026.07–08

- **Big provider update**: StepFun, OpenCode Zen, TokenHub and Cerebras added; GitHub Models and Perplexity Sonar retired; LiteLLM became a Custom shortcut; models can be picked from a list or typed, and thinking levels are labeled per model.
- **Sturdier subtitles**: translated lines appear live; ASS / LRC detection fixed; when a whole-block translation goes wrong it falls back to line by line; an invalid key stops the run immediately; file encoding detection is more accurate.
- **Command-line translation**: `yarn cli` can batch-translate subtitles, Markdown and JSON just like the website, which makes scripting easier.
- **Also**: exports can target a fixed folder; right-to-left languages (Arabic, Hebrew and others) are laid out line by line and bilingual ASS fonts no longer break; MiLMMT joined as a local model.
- Models that do not support a custom temperature no longer show the control, so you cannot set a value that will fail.

## 2026.05–06

- **Glossary**: set fixed translations for names and terms per language, keep multiple glossaries per show or project, import and export TSV; the AI prefers your translations.
- **Free translation upgrade**: GTX moved to a new endpoint (the old one is still selectable), Edge free translation was added, requests slow down instead of failing when rate-limited, and chunked translation reduces request counts.
- **Easier failure handling**: the failure panel shows original file line numbers, you can retry just the failed languages, and failed lines fall back to the original text.
- **Providers**: LiteLLM self-hosted gateway, YandexGPT and GitHub Models added; relay services can use your own address.
- **Subtitles and export**: visual ASS style settings (4 presets + custom), unified restyling for bilingual subtitles, cleaner export file names, and SRT / VTT bilingual output as ASS.
- **Accessibility**: every tool control works with the keyboard, and screen-reader users can jump straight to the content.
- **More providers**: TranslateGemma (local translation model), MiniMax, Tencent Hunyuan, Baidu ERNIE and Cohere added, each with regional endpoints.
- **Model capabilities**: thinking mode and reasoning effort for major services; the Custom endpoint gained a no-system-message switch, address auto-completion and Prompt presets.
- **Language picker**: grouped by region and number of speakers, with Top 10 / Europe / East Asia / Indian subcontinent presets for multi-language mode.

## 2024–2025

- AI context-aware translation (translate with surrounding context so terms and tone stay consistent); the interface was localized and the project open-sourced; custom system / user prompts for LLM providers.
- Bilingual subtitles accept more timeline formats; translate into several languages at once; DeepSeek, DeepLX, Siliconflow, OpenAI and Groq added.
- Automatic file encoding and source-language detection; translations can sit above or below the original line; chunked concurrency settings per provider.
- The subtitle tool takes shape: extract text only, VTT / ASS and bilingual subtitles, and 35 languages.
- Local cache, GTX batching and delay settings, skipping numeric-only text, automatic single / multi-file detection and clearer export names.
