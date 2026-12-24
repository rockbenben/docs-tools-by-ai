> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Text Joiner

[Text Joiner](https://tools.newzone.top/en/text-joiner) solves the "two lists that need to be merged row by row" problem: names in one column and URLs in another to build Markdown links; a column of IDs to build a SQL `IN (...)`; several columns of tabular data to reassemble into CSV. **Row-by-row alignment plus template placeholders** — configure once, produce the whole batch.

It is the inverse of [Text Splitter](/en/guide/text/text-splitter.md), and pairs well with the batch prefix/suffix in [Multi-Function Text Processor](/en/guide/text/text-toolbox.md) — that one only adds fixed affixes to a single column, whereas cross-column joining needs this tool.

![Text Joiner interface](/img/text-joiner-en.webp "Text Joiner interface")

:::tip 30-second quickstart

1. Fill in **Columns** at the top: one text per column, one entry per line
2. Click a **preset** (CSV / Markdown link / SQL IN …) or write your own **line template** like `{1},{2}`
3. The result updates live on the right with an item count — copy or export it; in the empty state, example cards fill everything in for you

:::

## Layout

Three blocks, top to bottom:

1. **Columns** (full width): column cards, column-count stepper, per-column line count and clear button, placeholder chips; the auto-split toggle sits at the bottom
2. **Line template** (left): preset chips, template box, placeholder chips, assembly, row handling, my templates
3. **Result** (right): live output with an item-count badge, copy / export, character · line stats; scenario example cards appear when there's nothing to join

## Columns

- **Column count**: 1 to 8, via the stepper or by typing. Lowering the count never loses content — extra columns sleep in place and come back when you raise it again; the output only reads the first N columns
- **Each column card**: the `{N}` chip on the left inserts that placeholder into the template at the cursor (columns already used in the template are highlighted); the header also shows the column's line count and a clear button
- **Row mismatch**: when columns have different line counts, the header shows "Row counts differ"
- **Auto-split pasted table**: multi-column content copied from Excel or Google Sheets is split by tab across the columns when pasted into any column box, and the column count follows ("Split into a table: N rows × M columns"). Above the column limit, only the first 8 are filled and an overflow warning appears. Turn the toggle off at the bottom to paste tables as-is
- **Clear all**: empties every column

## Line template

The template decides what **each row** produces, referencing the current row of each column with `{1}`, `{2}`:

| Template       | Input (columns 1 / 2) | Output                |
| -------------- | --------------------- | --------------------- |
| `{1},{2}`      | `apple` / `apple.com` | `apple,apple.com`     |
| `- [{1}]({2})` | `Site` / `https://…`  | `- [Site](https://…)` |
| `'{1}'`        | `A001`                | `'A001'`              |

Column numbers you haven't defined are left as-is rather than replaced with empty strings. Clicking the `{N}` chip in a column header or below the template box inserts that placeholder at the cursor.

### Built-in presets

Eight presets fill in all four settings — template, line separator, prefix, suffix — in one click; hover a chip to preview the actual output shape:

- **CSV** / **Quoted CSV** / **TSV**: rebuild tabular data
- **Markdown list** / **Markdown link**: `- {1} {2}` / `- [{1}]({2})`
- **JSON array**: one object per row (`{"c1": "…", "c2": "…"}`), wrapped in `[ ]` and joined with `,`
- **SQL IN**: emits `IN ('a', 'b', 'c')` (with template `'{1}'`)
- **SQL VALUES**: emits a full `INSERT INTO table (col1, col2) VALUES ('…', '…'), …;`

Presets are generated from the current column count — set it to 3 and the CSV preset becomes `{1},{2},{3}`; an active preset's template is regenerated when the count changes. A hand-written template also extends/truncates with the count (its separator and affixes are left alone).

## Assembly

The structure is **prefix · row ⟨separator⟩ row · suffix**:

- **Line separator**: what goes between rows — a newline `\n` by default; SQL IN uses `, `
- **Overall prefix / suffix**: what wraps the entire result, e.g. `[\n` and `\n]` for a JSON array

Separators and affixes accept escapes like `\n` and `\t`. The template itself is not escape-parsed, so type a real tab if you need one.

## Row handling

- **When columns differ in length**:
  - **Pad empty** (default): follow the longest column, filling missing cells with empty strings
  - **Truncate**: follow the shortest column, dropping the extra rows
- **Skip empty rows** (on by default): a row where every column is empty produces no output

## My templates

Configurations you've tuned can be saved and reused:

- **Save as template / Update current template / Delete template**: manage several named configurations (loading one restores its template, separator, prefix, and suffix)
- **Export config / Import config**: a JSON file containing all templates plus the current settings, for moving between machines or sharing with teammates

## Result area

The result updates live on the right:

- An **item-count badge** next to the title, and character · line stats at the bottom
- Choose TXT, CSV, TSV, Markdown, JSON or SQL in the result toolbar. Presets suggest an extension but changing it does not rewrite the result. JSON export is blocked while the result is invalid; fix the template or save the same text as TXT.
- Three empty-state messages: scenario example cards when there's no content (CSV / SQL VALUES / JSON array / Markdown link, each labelled with columns × rows and a preview — click to fill it in); a prompt to write a template when content exists but the template is empty; and a "no output with the current settings" notice when every row is skipped

## Recipes

The table below assumes column 1 = `Alice / Bob` and column 2 = `12 / 15`, and lists all four settings for each goal.

| Goal                      | Line template            | Line separator | Global prefix                          | Global suffix | Output                                                                   |
| ------------------------- | ------------------------ | -------------- | -------------------------------------- | ------------- | ------------------------------------------------------------------------ |
| **CSV rows**              | `{1},{2}`                | `\n`           | —                                      | —             | `Alice,12` ⏎ `Bob,15`                                                    |
| **Markdown list**         | `- {1} ({2})`            | `\n`           | —                                      | —             | `- Alice (12)` ⏎ `- Bob (15)`                                            |
| **Markdown links**        | `- [{1}]({2})`           | `\n`           | —                                      | —             | `- [Alice](12)` ⏎ `- [Bob](15)`                                          |
| **SQL `IN (...)`**        | `'{1}'`                  | `, `           | `IN (`                                 | `)`           | `IN ('Alice', 'Bob')`                                                    |
| **SQL `INSERT`**          | `('{1}', {2})`           | `,\n`          | `INSERT INTO t (name, score) VALUES\n` | `;`           | `INSERT INTO t (name, score) VALUES` ⏎ `('Alice', 12),` ⏎ `('Bob', 15);` |
| **JSON array**            | `{"n": "{1}", "v": {2}}` | `,\n`          | `[\n`                                  | `\n]`         | `[` ⏎ `{"n": "Alice", "v": 12},` ⏎ `{"n": "Bob", "v": 15}` ⏎ `]`         |
| **Quote a single column** | `"{1}"`                  | `,`            | —                                      | —             | `"Alice","Bob"`                                                          |
| **Batch shell commands**  | `mv {1} {2}`             | `\n`           | —                                      | —             | `mv Alice 12` ⏎ `mv Bob 15`                                              |

Most of these have a one-click preset (CSV / TSV / Markdown list / Markdown link / JSON array / SQL IN / SQL VALUES / Quoted CSV) that fills all four settings for you — tweak from there.

### Typical workflows

- **Spreadsheet data into a database**: copy multiple columns from Excel → paste into any column box (auto-split) → click the **SQL VALUES** preset → copy out a complete `INSERT`
- **Build a query filter from a list of IDs**: paste the IDs into column 1 → click the **SQL IN** preset → paste straight into `WHERE id IN (...)`
- **Bulk link list for a doc**: titles in one column, URLs in the other → **Markdown link** preset → paste into your Markdown
- **Single-column batch formatting**: set the column count to 1 with a template like `{1} — done`, turning it into a per-line affixer
- **The inverse of Text Splitter**: use [Text Splitter](/en/guide/text/text-splitter.md) to break a long text on separators → process it → join it back by template here

Everything runs locally in your browser — **nothing is uploaded**.
