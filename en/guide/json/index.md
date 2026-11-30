> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# JSON Tools

Seven complementary tools that take you from **read** → **edit** → **add** → **cross-dataset sync**, and they chain naturally on one page. Each tool locates data its own way: extraction, editing, and mapping use JSONPath; insertion, swapping, and matching work on field names.

## Pick the Right Tool

| I want to…                                       | Use                                                                                    |
| ------------------------------------------------ | -------------------------------------------------------------------------------------- |
| Discover and extract fields from complex JSON    | [**JSON Field Value Extractor**](/en/guide/json/json-value-extractor.md)               |
| Batch add prefix/suffix, find-replace, overwrite | [**JSON Node Bulk Edit**](/en/guide/json/json-node-edit.md)                            |
| Insert new fields after a specific node          | [**JSON Node Bulk Insert**](/en/guide/json/json-node-inserter.md)                      |
| Sort JSON arrays (with optional grouping)        | [**JSON Sort & Group**](/en/guide/json/json-sort-classify.md)                          |
| Swap values of two keys                          | [**JSON Value Swapper**](/en/guide/json/json-value-swapper.md)                         |
| Copy fields across JSON / key remap              | [**JSON Field Value Mapper**](/en/guide/json/json-value-transformer.md)                |
| Sync two JSON datasets by ID                     | [**JSON Match Update**](/en/guide/json/json-match-update.md)                           |
| Translate i18n JSON into multiple languages      | [JSON Translate](/en/guide/translation/json-translate/index.md) (in Translation Tools) |

## Shared Capabilities

- **Browser-local processing**: JSON parsing, field targeting, and every edit run in your browser — source never uploads to a server
- **One input/output panel across tools**: the input area accepts pasted JSON or a full-card drop of `.json` / `.txt` files, with `Upload` and `Clear all` in its header; results offer `Copy` and `Export`, and most tools also offer `Copy node` (strips the outer `{}` / `[]`)
- **Lenient parsing**: JSON5 syntax is accepted (comments, trailing commas, single quotes, unquoted keys); fragments missing the outer `{}` / `[]` are wrapped automatically
- **Path and field validation**: wrong paths and missing fields produce specific messages; when only some paths match, valid results are still written out along with the invalid paths
- **Number precision**: integers beyond JavaScript's safe range (snowflake IDs, for example) may lose precision once parsed; string IDs are safe. Some tools warn up front, others only show it in the output
- **Chainable**: pull fields with Extractor, batch-edit with Node Bulk Edit, regroup with Sort & Group — a full pipeline without writing a script

:::tip Mostly four-part layout
Most tools follow "input area → configuration → Start processing → result". Field Value Extractor is now a live workbench: pick the fields and output format and the result updates immediately, no Start click. The input area accepts a whole-card file drop, and the result panel always offers copy and export.
:::

## Common Combinations

- **i18n dictionary cleanup**: Value Extractor pulls every `title` → translate/review → Node Bulk Edit overwrites them back
- **Product catalog regroup**: Sort & Group by category + price descending → Node Bulk Edit adds a promo prefix
- **Dataset sync**: Export JSON A from the main DB and JSON B from CRM → Match Update merges B's fresh fields into A by ID
