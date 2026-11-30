> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# JSON Tools

Seven complementary tools that take you from **read** → **edit** → **add** → **cross-dataset sync**, chaining naturally on one page. All seven now use a **live workbench**: paste JSON and every actionable field is discovered automatically — configure on the left, preview on the right, and results refresh the moment you change anything. Each tool locates data its own way: extraction, editing, and mapping use JSONPath; insertion, swapping, and matching work on field names.

## Pick the Right Tool

| I want to…                                       | Use                                                                                    |
| ------------------------------------------------ | -------------------------------------------------------------------------------------- |
| Discover and extract fields from complex JSON    | [**JSON Field Value Extractor**](/en/guide/json/json-value-extractor.md)               |
| Batch add prefix/suffix, find-replace, overwrite | [**JSON Node Bulk Edit**](/en/guide/json/json-node-edit.md)                            |
| Insert fields before / after / at start / end    | [**JSON Node Bulk Insert**](/en/guide/json/json-node-inserter.md)                      |
| Sort JSON arrays (with optional grouping)        | [**JSON Sort & Group**](/en/guide/json/json-sort-classify.md)                          |
| Swap two field values (with missing-key policy)  | [**JSON Value Swapper**](/en/guide/json/json-value-swapper.md)                         |
| Copy fields across JSON / key remap              | [**JSON Field Value Mapper**](/en/guide/json/json-value-transformer.md)                |
| Sync two JSON datasets by ID                     | [**JSON Match Update**](/en/guide/json/json-match-update.md)                           |
| Translate i18n JSON into multiple languages      | [JSON Translate](/en/guide/translation/json-translate/index.md) (in Translation Tools) |

## Shared Capabilities

- **Browser-local processing**: JSON parsing, field targeting, and every edit run in your browser — source never uploads to a server
- **One live workbench pattern**: the input area accepts pasted JSON or a full-card drop of `.json` / `.txt` files; after pasting, fields / arrays / objects are discovered and listed as chips — click one to create a rule. Results preview live with `Copy` and `Export`, and several tools add `Copy node` (strips the outer `{}` / `[]`) plus result-view switching
- **Lenient parsing**: JSON5 syntax is accepted (comments, trailing commas, single quotes, unquoted keys); fragments missing the outer `{}` / `[]` are wrapped automatically
- **Path and field validation**: wrong paths and missing fields produce specific messages; when only some paths match, valid results are still written out along with the invalid paths
- **Number precision**: integers beyond JavaScript's safe range (snowflake IDs, for example) may lose precision once parsed; string IDs are safe. Some tools warn up front, others only show it in the output
- **Chainable**: pull fields with Extractor, batch-edit with Node Bulk Edit, regroup with Sort & Group — a full pipeline without writing a script

:::tip All seven are live workbenches
There is no Start button: paste JSON and the discovered fields appear as chips — click one to configure. The result pane refreshes instantly as you edit or change options, with preview-view switching plus copy and export. The input area accepts a whole-card file drop.
:::

## Common Combinations

- **i18n dictionary cleanup**: Value Extractor pulls every `title` → translate/review → Node Bulk Edit overwrites them back
- **Product catalog regroup**: Sort & Group by category + price descending → Node Bulk Edit adds a promo prefix
- **Dataset sync**: Export JSON A from the main DB and JSON B from CRM → Match Update merges B's fresh fields into A by ID
