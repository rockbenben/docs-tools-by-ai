> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# JSON Field Value Mapper

[JSON Field Value Mapper](https://tools.newzone.top/en/json-value-transformer) copies a field's value into a target field **in the same record**, with JSONPath batch targeting. Target fields must already exist — the tool never creates new fields.

![JSON Field Value Mapper Interface](/img/json-value-transformer-en.webp "JSON Field Value Mapper Interface")

## When to use it

- **Multilingual templates**: copy `en.prompt` into each language field, then let a translator fill them in
- **Batch array filling**: `items[*].en` → `items[*].ja`, copied record by record
- **Structure reorganization**: migrate values into another set of existing field names

## How to use

### 1. Input JSON

Paste JSON content, or drag a `.json` / `.txt` file into the upload area. The top level must be an object or an array.

### 2. Choose a mode

- **Custom mapping**: add source and target fields row by row; use `Add mapping` / `Delete mapping`
- **Preset template · AIShort**: one click copies `en.prompt` into 11 language fields (see the table below); the target field names are listed once selected, and they must already exist

### 3. Fill in mappings

- Fields are JSONPath expressions such as `en.prompt` or `items[*].en`
- A source field can be a bare field name (recursive) or an absolute path starting with `$`
- Existing field paths are suggested as you type — click one to fill it in

### 4. Start processing

Click "Start processing"; the result panel offers `Copy`, `Copy node`, and `Export` (JSON file).

## Pairing rules

- **Record-level pairing**: source and target fields inside the same parent object are paired directly; arrays are paired by their `[*]` record identity, so values never cross records
- Object/array values are deep-copied before writing, so multiple mappings don't affect each other
- If input and output node counts can't be paired one-to-one, the tool processes the matching pairs and warns "Some input and output node counts don't match"

## Preset template details

Preset mode configures the following mappings:

- `en.prompt` → `ar.prompt` (Arabic)
- `en.prompt` → `bn.prompt` (Bengali)
- `en.prompt` → `de.prompt` (German)
- `en.prompt` → `es.prompt` (Spanish)
- `en.prompt` → `fr.prompt` (French)
- `en.prompt` → `hi.prompt` (Hindi)
- `en.prompt` → `it.prompt` (Italian)
- `en.prompt` → `ja.prompt` (Japanese)
- `en.prompt` → `ko.prompt` (Korean)
- `en.prompt` → `pt.prompt` (Portuguese)
- `en.prompt` → `ru.prompt` (Russian)

## Notes

:::warning Target fields must already exist
This tool never creates fields. An unmatched target path reports "Invalid target field (target field must already exist)"; to add fields, use [JSON Node Bulk Insert](/en/guide/json/json-node-inserter.md) first.
:::

- **Empty source/target field**: "Source and target fields cannot be empty"
- **Malformed path**: "Invalid path or key"
- **Wrong top-level type**: a top level that is neither an object nor an array reports "Invalid JSON format"
- **Number precision**: JSON numbers are parsed as floating point; integers beyond the safe range (snowflake IDs, for example) may lose precision in the output, and the tool warns beforehand
- **Performance**: for large files, drop them into the upload area instead of pasting huge text; everything runs locally in your browser
