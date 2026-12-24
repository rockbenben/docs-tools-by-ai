> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# EventPrep: turn an agenda into a preparation checklist

[Project README and source](https://github.com/rockbenben/event-prep)

## Attend an event

1. Open the [website](https://event.newzone.top/), choose an event and verify date, venue and time zone.
2. Expand the agenda and routes, identify must-attend sessions and resolve conflicting times.
3. Complete preparation items; confirm tickets, transportation and changes with the organizer.
4. Checklist and reading state remain in this browser and do not sync automatically.

## Maintain an event

After installing dependencies in the local project:

```bash
npm run new -- 2026-11-example --title "Example Event"
npm run build
npm run preview
```

Edit the generated `content/<slug>/event.md`, preserving structure and providing sourced dates, venues and agenda. Never publish ticket QR codes, phone numbers or identity details in content/. The site is a static snapshot, not realtime organizer notifications.
