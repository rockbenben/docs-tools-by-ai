> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# JSON Node Bulk Edit

[JSON Node Bulk Edit](https://tools.newzone.top/en/json-node-edit) targets JSON nodes by path and applies bulk operations to their string values — add prefixes/suffixes, find-replace, or overwrite — a good fit for i18n copy cleanup and field rewrites.

![JSON Node Bulk Edit Interface](/img/json-node-edit-en.webp "JSON Node Bulk Edit Interface")

:::tip 30-second quickstart

1. Paste or upload your JSON data
2. Enter node paths in **JSON paths** (e.g. `title`, `zh.title,en.title` — comma-separated)
3. Fill in operations: **Add prefix** / **Add suffix** / **Find text → Replace text** / **Replace node value**
4. Click **Start processing** — matching string nodes are rewritten at once

:::

## Configuration

| Setting                  | What it does                                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| JSON paths               | Node paths to edit, comma-separated; commas inside brackets belong to the same path                                            |
| Add prefix / Add suffix  | Append text before/after matching values                                                                                       |
| Find text / Replace text | Replace text inside matching values                                                                                            |
| Replace node value       | Overwrite the whole node value with a fixed value; when filled, find-replace and prefixes are ignored                          |
| Capitalize first letter  | Advanced setting; upper-cases the first letter (only for strings starting with a lowercase letter)                             |
| Language code → name     | Advanced setting; turns the language code in the path (zh, en, ja…) into the language name, replacing the "Find text" contents |

Path syntax:

- **Bare field names** are recursive: `title` equals `$..title` and matches the field at any depth
- **Paths starting with `$`** are absolute: `$.products[*].name`, `$.products[0].name`
- Separate multiple paths with commas (English or Chinese); existing field paths are suggested as you type
- Numeric keys are distinguished between object properties and array indexes; malformed or missing paths are reported as invalid

## Order of operations

1. If "Replace node value" is filled: it overwrites the whole value and nothing else applies
2. Otherwise "language code → name" (when enabled) or "find text → replace text" runs first
3. Then prefix and suffix are added
4. Finally "Capitalize first letter" is applied

:::warning Strings only
Numbers, booleans, objects, and arrays are left untouched, so types are preserved. If every matching node is non-string, the tool says "Matched nodes are not string values; nothing was modified"; when only some paths are invalid, valid nodes are still rewritten and the invalid paths are listed in one warning.
:::

:::warning Number precision
JSON numbers are parsed as floating point in the browser; integers beyond the safe range (18-digit snowflake IDs, for example) may lose precision in the output. The tool warns before processing — keep such IDs as strings when exactness matters.
:::

## Results

- The result panel offers `Copy`, `Copy node` (strips the outer `{}` / `[]`), and `Export` (JSON file)
- The output keeps the original JSON structure and indentation

## Supported language codes

"Language code → name" recognizes the language codes zh, en, ja, ko, es, fr, de, it, ru, pt, hi, ar, bn in node paths.
