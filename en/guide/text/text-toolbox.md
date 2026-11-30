> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Multi-Function Text Processor

[Multi-Function Text Processor](https://tools.newzone.top/en/text-toolbox) gathers the text cleaning, extraction and formatting you do most often onto one page. The point isn't a wall of separate buttons — it's an **operation catalog plus a step chain**: every click appends a step, the chain runs top to bottom, and each step's output is the next step's input, recomputed as you go.

![Multi-Function Text Processor interface](/img/text-toolbox-en.webp "Multi-Function Text Processor in use")

## What it's for

- **Pull specific content out**: URLs, JSON keys, fields matching a pattern
- **Strip the noise**: ad lines, quote residue, HTML tags, blank lines, duplicate lines
- **Rescue text copied from a terminal**: remove the leading bar (`▎`) and hard wraps from Claude Code / terminal output and get paragraphs back
- **Batch formatting**: prefix/suffix every line into Markdown lists, CSV, SQL `IN (...)`
- **Normalize case**: UPPERCASE / lowercase / Capitalize Each Word / English Title Case / Sentence case
- **Reorder data**: sort ascending or descending, reverse, swap adjacent lines
- **Collapse lines into one**: join a column with any separator for pasting into a sheet or query
- **Multi-step jobs**: filter, then regex, then affixes — click them in order and the chain runs the whole thing

## Layout

A three-tier full-width workbench that is side by side on wide screens (≥ 960px) and stacks on narrow ones:

1. **Input / Result side by side**: Input area on the left, Result on the right. The input header holds the Smart trim / Raw mode switch and Export source; the result header holds Result ➔ Source, Copy, and Export
2. **Chain and preset hub**: when steps exist, the left side shows "N steps applied" and the step chips linked by arrows (click a chip to edit its settings, `×` removes a step), plus Clear steps; the right side is the preset dropdown with Save as preset / Update preset / Delete preset
3. **Command deck**: a full-width two-column area — Line by line and Letter case on the left, Regex engine and Convert on the right

## The Input area

- **Paste**: drop text straight into the Input box (placeholder "Type or paste text, or drag and drop files here")
- **Upload**: click Upload or drop files onto the whole card; accepts TXT, MD, JSON, CSV and other text files; the loaded name shows as a chip you can remove on its own
- **Smart trim / Raw mode**: the header switch. On (default) most line-level operations first trim each line's surrounding whitespace and skip blank lines; off it reads **Raw mode** and keeps the original structure. See the FAQ for the full scope
- **Export source**: writes the current input out unchanged as `text-source.md`
- **Clear all**: clears the input, the uploaded file, and the step chain
- The footer shows live "characters · lines" counts

Past roughly 1,000,000 characters the input box turns read-only with an explanation, while processing and export still work on the full content.

## The step chain

The chain is the backbone — understand it and you never have to memorize button order:

- **A step is added by clicking its operation.** At that moment the console fields' current values are **snapshotted** into the step; editing the fields afterwards does not silently rewrite steps you already added.
- **Execution order is click order**, top to bottom. Evaluation starts from the source text and each step's output feeds the next, so five clicks aren't five manual runs.
- **Async steps are awaited in sequence**: Smart split and the Weibo link converter take time, and the chain waits for them before continuing.
- **Source text is never modified**: every operation reads the source and writes to the result; the result is derived live and read-only.
- The chain is visible as "N steps applied" plus a row of step chips joined by `→`. Each chip reads `operation · parameter summary`, e.g. `Delete · ad,promo`, `Add prefix/suffix · 1000----`.
- **Steps with parameters open a parameter popover on click**, and the edit applies to that step alone; chips for operations with nothing to configure aren't clickable. The `×` on the chip is "remove this step".
- **Steps that can't run are skipped and marked**: invalid regexes or an empty delete keyword are blocked the moment you click; problems that only show up with real input — like Swap adjacent lines meeting an odd line count — skip that step during evaluation and label the chip "This step didn't run: reason", while the rest of the chain keeps going.
- **There is no drag-to-reorder.** To change the order, remove the step and click again in the order you want — or use Result ➔ Source to restart from the current output.
- The chain persists in localStorage under `text-toolbox-chain` and survives a reload. On restore, unrecognized operations are dropped and missing parameters fall back to factory defaults.

:::tip When to use Result ➔ Source
The chain is re-editable: tune a step's parameters, delete a step, add one. Reach for **Result ➔ Source** only when the current output should become the **new input** for a different run — it writes the result back into Source and clears the steps.
:::

## Presets

A preset is a **saved step chain** including each step's own parameters.

- **Select a preset**: every dropdown entry shows its step sequence on a second line (longer chains fold to `… +N`)
- **Save as preset**: enabled when the chain isn't empty; type a **Preset name** in the dialog
- **Update preset / Delete preset**: only for presets you saved yourself
- Loading a preset **replaces** the current chain rather than appending
- If your chain no longer matches the loaded preset, the dropdown reads "Modified (was: name)" as a reminder that you haven't saved it back
- Two built-ins ship with the page and cannot be edited or deleted:
  - **Extract links, reversed** — Run match (loose URL) › Reverse order › Merge into one line (separator `,`)
  - **Extract URLs, dedupe, sort** — Run match (strict URL) › Deduplicate › Sort ascending
- Your own presets and the active selection live in localStorage keys `text-toolbox-presets` and `text-toolbox-activePresetId`. **Presets can't be imported or exported** — on another browser you rebuild the chain

:::warning Think before editing a chain
Built-in presets are read-only so someone else's chain can't quietly drift in your hands. Want a variant? Load it, then save under a new name instead of overwriting.
:::

## Line by line: sort · delete · dedupe · merge · affix

The band header names what's inside. Each row puts parameters on the left and the verb on the right, so a row reads as "with this condition → do this".

### Sort

- **Sort ascending / Sort descending**: Unicode string order. The button label shows the direction the _next_ click will apply, so it flips as you click
- **Reverse order**: flip the line order
- **Swap adjacent lines**: exchange lines in pairs. Blank lines are dropped first (the remaining count must be even, otherwise it reports an error), then a blank line is re-inserted between each pair. Useful when a metric sits on the line above its link and you plan to follow with "Extract links with metrics"

### Duplicates

- **Deduplicate**: keeps the first of each identical line; blank lines participate too, so only the first blank line across the document is kept
- **Deduplicate (keep blanks)**: deduplicates non-empty lines only and leaves every blank line intact, preserving paragraph layout
- **Collapse blank lines**: compresses adjacent runs of blank lines into a single blank line. It does not inspect duplicate lines and is purely about blank-line density; freely chainable with deduplication
- Deduplicate does **not** read the Delete row's keyword field — it operates independently

### Delete

One condition field feeds one button: **Delete · \[match mode] · \[content] → Delete these lines**.

- **Match mode** (segmented control):
  - **Contains**: delete a line if any keyword appears in it (substring)
  - **Whole line**: delete only exact line matches (ignoring surrounding whitespace)
- **Content to delete**: separate several conditions with **commas or line breaks** (e.g. `ad,promo,group id`); stored locally
- **Delete these lines**: removes the hits, keeps the rest, writes to the Result panel, leaves Source alone

### Merge

- **Merge into one line** joins all lines into one
- **Separator**: what to join with; **leave it empty for direct concatenation**, and `\t`, `\n`, `\s`, `\\` escapes are supported
- Example: `, ` turns a column into `A, B, C`; `\t` gives a tab-separated line you can paste into one Excel row

### Add prefix/suffix

- **Prefix content**: prepended to every line; factory default is `1000----` (and the field can be cleared)
- **Suffix content**: appended to every line; factory default is empty
- The button on this row is labelled **Apply** — "Add prefix/suffix" is the row label
- Example: prefix `- `, empty suffix → plain text becomes a Markdown list
- Example: prefix `'`, suffix `',` → a string list becomes a SQL `IN (...)` clause

## Letter case

One operation, five quick buttons, applied line by line without touching blank lines or indentation:

- **UPPERCASE** / **lowercase**
- **Capitalize Each Word**: capitalizes the first letter of every word (simple title-case rule)
- **English Title Case**: follows English headline conventions — the first and last words are always capitalized, while small words such as `a / an / the / of / and / in` stay lowercase; good for English titles, filenames, and article headings
- **Sentence case**: capitalize the first letter of each sentence, lowercase the rest

In a step's parameter popover, the case mode is a dropdown, so any step can be switched to any of the modes above.

## Regex engine

Controls top to bottom:

- **Regex field** (placeholder "Enter regular expression..."): any JavaScript regex; the factory value matches strict URLs
- **Presets**: four chips that fill the field and set the flags each pattern needs
  - **URL (no params)** — plain `https://` links, no trailing punctuation
  - **URL (loose match)** — also handles parentheses, semicolons and friends
  - **Remove index (. 、)** — leading `1. `, `2、`, `3) `
  - **Extract JSON keys** — every key name, in multiline mode
- **Match mode**: global (g) / multiline (m) / case-insensitive (i); only `g` is on by default
- **Replace**: a "Replace with…" field plus the **Replace** button. Replacement text is a **literal** — no `$1` group references
- **Run match**: lists every hit on its own line
- **Remove matches**: deletes hits, keeps everything else, collapses runs of blank lines to two
- **Extract links with metrics**: groups by seven **Chinese** metric words (点赞 / 转发 / 评论 / 播放 / 差 / 曝光 / 阅读) and outputs `link,value` per line — so it only works on text containing those Chinese words
- **Pair extract**: the **Extract & pair** button with "Pairing regex" and "Template" fields. The anchor is the shared regex field above (there is no separate anchor input any more): it takes the first match per line, the pairing regex then captures outside the anchor on the same line (falling back to the next line), and output follows the template where `$0` is the anchor and `$1` the captured pair. When every paired value is numeric, a total is appended in the result

## Convert

- **Smart split**: reflows long text into paragraphs, with **Chinese paragraphs / English paragraphs** on the adjacent segmented control (English uses the browser's built-in Intl.Segmenter for sentence boundaries; Chinese follows paragraph rules)
- **Format text**: removes blank lines, and trims each line's ends according to the Smart trim switch
- **Tidy CLI text**: purpose-built for text copied out of Claude Code / terminals — strips the leading quote bar (`▎ ▌ │`) and indentation and rejoins hard-wrapped lines (Chinese joins directly, English gets a space), keeping list items and code blocks line by line. **It is the only operation that depends on blank lines**, so if an earlier step already dropped them the click warns you on the spot ("previous step dropped blank lines") and the step is skipped
- **JSON beautify**: lenient parsing (unquoted keys, single quotes, comments) plus 2-space indentation; when the input contains integers beyond the safe range, a precision warning is appended below the result
- **Weibo link converter**: turns mobile Weibo (`m.weibo.cn`) links into PC `weibo.com` links and appends the blogger's profile URL. Links carrying only a uid resolve locally; detail pages need a network lookup for uid/bid, and entries that fail to resolve are labelled in the output text with the reason (no uid, uid/bid not found, network failure, unrecognized link)

:::tip The Weibo converter needs the network
Resolving Weibo detail pages sends requests, so it is slow and the chain waits for it. Offline or behind a blocked network this step fails while the rest of the chain still works. Smart split is local — it is async because it has to scan sentence boundaries, not because it calls out.
:::

## The Result panel

- Titled **Result** and permanently read-only — the output is derived live from the step chain, so change the source or a step instead of editing it in place
- With an empty chain, wide screens show a placeholder: "Run an action below — the result appears here"
- Three actions, left to right: **Result ➔ Source** (write output back and clear the steps), **Copy**, **Export** (downloads `text-processed.md`)
- Some steps append a note below the result: the pair-extract total, the JSON precision warning, and the Weibo conversion success / failure summary
- The footer shows the same "characters · lines" counts

## Working tips

- **Plan the chain backwards from the goal**: "clean then affix" is Delete → Deduplicate → Add prefix/suffix, clicked once each in that order
- Save a chain you use often as a preset; the two built-ins are ready to run
- Test on a small sample first and read each chip's parameter summary to confirm it matches your intent
- Can't write the regex? Give an AI the requirement, a sample input and the expected output
- Prefer chaining over repeated "Result ➔ Source" round-trips — the latter clears your steps

Everything runs in your browser and **nothing is uploaded** (the Weibo link converter is the one step that makes network requests), so sensitive text is safe to process here.
