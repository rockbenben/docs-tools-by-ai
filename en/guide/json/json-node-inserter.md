> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# JSON Node Bulk Insert

[JSON Node Bulk Insert](https://tools.newzone.top/en/json-node-inserter) inserts one or more new fields after a reference field, recursing into nested objects while preserving the original field order.

![JSON Node Bulk Insert Interface](/img/json-node-inserter-en.webp "JSON Node Bulk Insert Interface")

## Features

- Precisely insert multiple new fields after the reference field
- Reference-field suggestions: field names found in the source JSON are offered as you type
- Recursive processing of nested objects and arrays
- Existing same-name fields are skipped, never overwritten
- New fields start as empty strings; original structure and field order are preserved

## How to use

### 1. Input JSON data

- Drag a `.json` / `.txt` file into the upload area, or paste JSON directly into the input area
- For large files, prefer the file upload to avoid rendering a huge text value

### 2. Set the insertion parameters

- **Reference field**: a field name (not a JSONPath); new fields are inserted right after it, and field names in the JSON are suggested
- **Insert new fields**: the field names to add, comma-separated (English or Chinese commas)

### 3. Process and export

- Click "Start processing" to insert
- The result panel offers `Copy`, `Copy node` (strips the outer `{}` / `[]`), and `Export` (JSON file)

## Usage tips

- The input JSON must be parseable
- The reference field must exist in the JSON, otherwise an error is shown
- New fields are inserted after the reference field in the order entered
- Purely numeric field names are sorted by value and placed first when serialized
- Number precision: JSON numbers are parsed as floating point; integers beyond the safe range may lose precision in the output, and the tool warns beforehand
- Back up the original data before processing

## Use cases

- Optimize JSON configuration file structure
- Adjust API response data formats
- Batch add new attributes to existing data structures
- Quickly reorder system configuration parameters
