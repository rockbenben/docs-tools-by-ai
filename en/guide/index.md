> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Tools By AI

:::tip One-line summary
[Tools By AI](https://tools.newzone.top/en) is a **completely free, browser-local** suite of online tools covering translation, text processing, JSON processing, and data conversion. All data stays in your browser — sensitive content never gets uploaded to a server.
:::

## Tool Overview

### 🌍 Translation Tools

Three format-specific translators (subtitle, Markdown, JSON i18n) sharing one endpoint pool (classic MT APIs plus LLMs) across 130+ languages.

- [**Subtitle Translator**](/en/guide/translation/subtitle-translator.md) — SRT / ASS / VTT / LRC with timecode alignment and bilingual output
- [**MD Translator**](/en/guide/translation/md-translator.md) — Markdown that preserves code blocks, LaTeX, and Front Matter
- [**JSON Translate**](/en/guide/translation/json-translate.md) — i18n JSON with selective key translation and key mapping

[→ Enter Translation Tools](/en/guide/translation.md)

### 📝 Text Tools

Eight complementary text utilities covering **format conversion → content cleanup → chunking → joining → diffing → general-purpose ops → spreadsheet batch processing**.

- [**Chinese Conversion**](/en/guide/text/chinese-conversion.md) — Simplified ↔ Traditional, regional variants
- [**Chinese Novel Formatter**](/en/guide/text/novel-processor.md) — web-novel TXT formatting, ad removal, chapter fixes
- [**Text Splitter**](/en/guide/text/text-splitter.md) — split by symbol / chars / paragraphs
- [**Text Joiner**](/en/guide/text/text-joiner.md) — merge columns by template into CSV / SQL / JSON
- [**Brace Expander**](/en/guide/text/brace-expander.md) — expand one template into a full list, bash syntax
- [**Text Diff**](/en/guide/text/text-diff.md) — two-pane diff, first-difference locator, .patch export
- [**Multi-Function Text Processor**](/en/guide/text/text-toolbox.md) — regex match, dedupe, batch prefix/suffix, line ops
- [**Data Batch**](https://tools.newzone.top/en/data-batch) — live spreadsheet dedupe, column extraction, table preview (no dedicated guide yet)

[→ Enter Text Tools](/en/guide/text.md)

### 🔧 JSON Tools

Seven complementary JSON tools covering **read → edit → add → cross-dataset sync**, all built as live workbenches that discover fields and preview results as you configure.

- [**JSON Value Extractor**](/en/guide/json/json-value-extractor.md) — read: auto-discover and extract fields with multiple output formats
- [**JSON Node Edit**](/en/guide/json/json-node-edit.md) — edit: batch prefix/suffix, replace, overwrite
- [**JSON Node Inserter**](/en/guide/json/json-node-inserter.md) — add: insert fields before / after / at start / end of objects
- [**JSON Match & Update**](/en/guide/json/json-match-update.md) — sync: merge values across datasets by ID

[→ Enter JSON Tools (all 7)](/en/guide/json.md)

## A quick tour of the interface

The November 2026 redesign gave every tool the same Craft Studio shell. A few cross-cutting entry points are worth knowing before you dive in:

- **Home dashboard**: tools are grouped by translation / text / JSON / data conversion, with search, pinned favorites, and a recently-used list
- **Top navigation and quick jump**: the nav bar groups every tool; press `/` or click the search box to open the command palette and jump straight to a tool or a file format (SRT, Markdown, JSON, …)
- **Consistent tool pages**: breadcrumb + title and one-line description + a "User guide" link back to these docs + the workbench + FAQ + related tools
- **Drop anywhere on the upload card**: drop files onto the whole upload card, including multiple files for batch runs
- **One shared workbench for translators**: all three translation tools share the same **Translation service settings**, local translation history, and timing details — configure the engine once

## Three Steps to Start

1. **No signup**: every tool is free and runs purely client-side — just open and use
2. **No API key needed** (for translation): the default free GTX engine works out of the box; open **Translation service settings** on the tool page to switch to DeepSeek / Claude / GPT and add your key when you want higher quality
3. **Data stays on your machine**: API keys and translation cache live only in your browser's localStorage / IndexedDB

***

## Philosophy

> The age of AI has arrived, and everyone can now customize their own exclusive tools.

I truly enjoy using AI to write tools or scripts, but to be honest, I still remain cautious about the current capabilities of AI. While it can certainly help us with basic, repetitive tasks, it often falls short of ideal outcomes.

Therefore, I prefer to use AI as an **assistant in tool creation** rather than handing over complete tasks to it. The popular concept of "AI agents" today essentially involves organizing multiple AI tools into a workflow—the core of which still relies on human-defined processes.

My preferred approach is to "toolify" specific tasks. By leveraging AI's abilities, I develop individual, controllable, and practical standalone tools to ensure that every step of the process meets expectations.

[Tools By AI](https://tools.newzone.top/en) is built on this very concept. It uses AI-assisted programming to turn ideas into practical tools. This document, in turn, provides a detailed explanation of the methods and logic behind using these tools.
