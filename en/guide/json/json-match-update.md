> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# JSON Match Update

[JSON Match Update](https://tools.newzone.top/en/json-match-update) matches two JSON arrays by field and writes one target field's value into the matching source records, reporting how many entries were actually updated. It's commonly used to backfill fresh counts, ratings, or any per-row attribute into a canonical dataset.

![JSON Match Update Interface](/img/json-match-update-en.webp "JSON Match Update Interface")

## Usage steps

### 1. Prepare your data

- **Source data**: the full JSON array to be updated (input area on the left)
- **Target data**: the JSON array providing new values ("Input target JSON" on the right)

### 2. Input data

- The input area accepts pasted JSON or a `.json` / `.txt` file dropped into the upload area
- The target data is a plain text area — paste JSON directly (no file upload)

### 3. Configure fields

| Setting             | Default   | Purpose                                          |
| ------------------- | --------- | ------------------------------------------------ |
| Source match field  | `id`      | Field in the source data used for matching       |
| Target match field  | `card_id` | Field in the target data used for matching       |
| Source update field | `weight`  | Field in the source data to be written           |
| Target update field | `count`   | Field in the target data providing the new value |

None of the four field names may be empty; field suggestions from the corresponding dataset appear as you type.

### 4. Process data

Click "Start processing". The tool matches and backfills, then reports "Updated entries" in the toast; a count of 0 is shown as a warning.

### 5. View results

The result panel offers `Copy`, `Copy node` (strips the outer `{}` / `[]`), and `Export` (JSON file).

## Matching rules

- Both inputs must be JSON arrays of objects; otherwise the tool reports "This tool needs a JSON array"
- Match keys are compared as strings: `12345` and `"12345"` are treated as the same
- Duplicate match values in the target data: the last record containing the update field wins
- Target rows missing the update field, or whose match field is `null`, are skipped
- Source entries with no match stay unchanged
- Each run updates one field; values are written as-is (numbers, strings, booleans keep their types)

:::warning Private-dataset rule
If a source entry's `zh.title` contains "失效", its weight is forced to 0, taking precedence over matched values. This rule is kept for a specific card/SKU dataset — clean up such titles beforehand if you don't want it.
:::

:::tip Number precision
JSON numbers are parsed as floating point; integers beyond the safe range (snowflake IDs, for example) may lose precision in the output, and the tool warns beforehand.
:::

## Data format examples

Original data format:

```json
[
  {
    "id": 12345,
    "weight": 10,
    "zh": {
      "title": "Example Title"
    }
  }
]
```

Target data format:

```json
[
  {
    "card_id": 12345,
    "count": 25
  }
]
```

Result data:

```json
[
  {
    "id": 12345,
    "weight": 25,
    "zh": {
      "title": "Example Title"
    }
  }
]
```
