> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# JSON Value Swapper

[JSON Value Swapper](https://tools.newzone.top/en/json-value-swapper) swaps the values of two top-level fields across every item of a JSON array, and checks which items are missing either field.

![JSON Value Swapper Interface](/img/json-value-swapper-en.webp "JSON Value Swapper Interface")

## Features

- Lists the array objects' available fields as clickable "Available fields" buttons
- Swaps the two chosen top-level fields in every array item
- Preserves all other fields and the overall structure
- Missing-field detection with an item count

## Usage steps

### 1. Input a JSON array

Paste a JSON array into the input area, or drag a `.json` / `.txt` file into the upload area.

### 2. Choose the fields to swap

- The "Available fields" row lists every first-level key found in the array objects; click the buttons to fill "Swap fields 1" and "Swap fields 2"
- You can also type the two field names manually (case-sensitive)
- Click "Start swap" once both are filled; with only one filled, the tool asks for two field names

### 3. Run the swap

Click "Start swap". Only objects containing both fields are swapped; items missing either field stay unchanged and "Some items missing specified fields" reports the count.

### 4. Manage the result

The result panel offers `Copy`, `Copy node` (strips the outer `{}` / `[]`), and `Export`; exported files are named `json_swapped_<timestamp>.json`.

:::warning First-level fields only
Nested object fields are out of scope. If the top level is not an array, the tool reports "This tool needs a JSON array; the top level is not an array."
:::

:::warning Number precision
JSON numbers are parsed as floating point; integers beyond the safe range (snowflake IDs, for example) may lose precision in the output, and the tool warns before processing.
:::

## Notes

- Field names are case-sensitive
- Non-object array elements are left as-is
- Back up important data before processing
- `Clear all` in the input card header clears the entered field names and the result too
