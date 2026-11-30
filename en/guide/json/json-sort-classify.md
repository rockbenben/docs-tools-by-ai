> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# JSON Sort & Group

[JSON Sort & Group](https://tools.newzone.top/en/json-sort-classify) reshuffles a JSON array by rules you pick. At its core is one single-field sort; optionally, a **group field** buckets items first and the same sort strategy runs inside each bucket — **you learn one thing, use it in two places**.

![JSON Sort & Group interface](/img/json-sort-classify-en.webp "JSON Sort & Group interface")

:::tip 30-second quickstart

1. Paste or upload your JSON array
2. Pick a **sort type** (Custom order / Numeric ascending / Numeric descending)
3. Fill in the **sort field** (which field to sort by, e.g. `name`, `price`)
4. **Group field** is optional — fill it to bucket first and sort within each group; the button then reads **Group**
5. Click **Sort** / **Group** — the array is reshuffled per your rules

:::

## How it works

**Group field (optional)**

- Empty: sorts the whole array once, and the button reads "Sort"
- Filled: buckets items by this field (buckets ordered by first appearance), then sorts inside each bucket; the button reads "Group"

**Sort type + sort field** always apply, whether or not you grouped. Three types:

| Type               | What it does                                                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Custom order       | Write the desired order line-by-line under "Sort order". **Values not in the list — and an empty list — keep their first-appearance order** |
| Numeric ascending  | Smallest to largest by the sort field; missing or unparseable values go last                                                                |
| Numeric descending | Largest to smallest by the sort field; missing or unparseable values also go last                                                           |

:::tip Within-group sorting
With a group field set, the labels change to "Within-group sort" and "Within-group sort field" — same three types and the same field input, just scoped to each bucket.
:::

## Example 1: single-field custom order

```json
[{ "name": "Apple" }, { "name": "Banana" }, { "name": "Orange" }]
```

To show them as "Banana, Apple, Orange":

- Group field: leave empty
- Sort type: Custom order
- Sort field: `name`
- Sort order:

```
Banana
Apple
Orange
```

## Example 2: group first, sort each group by value

```json
[
  { "type": "Fruit", "price": 5 },
  { "type": "Drink", "price": 3 },
  { "type": "Fruit", "price": 2 },
  { "type": "Drink", "price": 8 }
]
```

Group by `type`, then sort each group by `price` ascending:

- Group field: `type`
- Within-group sort: Numeric ascending
- Within-group sort field: `price`

Result: Fruit comes first (it appeared first), its items ordered by price asc; then all Drink items, also asc.

## Three common patterns

- **Group only, preserve original within groups**: Group field = category key; sort type = Custom order with an empty list.
- **Group then sort by another field**: Group field = category key; within-group sort = numeric ascending/descending, within-group sort field = numeric key.
- **Custom order across the whole array**: Leave group field empty; sort type = Custom order with the full list under "Sort order".

## Other features

- **Input**: drag and drop a `.json` / `.txt` file, or paste JSON
- **Field suggestions**: group and sort field inputs suggest field paths from the current JSON
- **Export**: copy, copy node, or download the JSON result
- **Number precision**: JSON numbers are parsed as floating point; integers beyond the safe range may lose precision in the output, and the tool warns beforehand
