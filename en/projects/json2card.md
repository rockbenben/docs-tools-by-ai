> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Json2Card: generate shareable cards from JSON

[Project README and source](https://github.com/rockbenben/json2card)

Use this for conversation, quote, changelog or FAQ cards.

## Make a sample

With Docker installed:

```bash
docker run -d -p 3000:3000 ghcr.io/rockbenben/json2card:latest
```

Open [http://localhost:3000](http://localhost:3000) and import:

```json
[["Question","How do I start?"],["Answer","Make a small example."]]
```

Select a ratio and preset, preview the text, then download individual PNGs or a long image. For arbitrary object arrays, map label and text fields.

## Automation and limits

POST /api/generate accepts data and config and returns a ZIP; POST /api/generate-long returns a PNG. See the README for request examples. Only text is rendered; attachments are skipped and Markdown is not a complete page renderer. Data goes to your running server; configure rate limits and access controls before exposing it. If rendering fails, check Chromium and fonts.
