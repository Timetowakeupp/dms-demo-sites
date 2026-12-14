# DMS Demo Sites

Auto-generated demo websites for DMS leads. Each client folder has 3 files:

- `index.html` — full site
- `preview.html` — blurred teaser preview
- `demo.html` — Fully BKD scenarios playback demo

## Hosted at

**[dms-demo-sites.pages.dev](https://dms-demo-sites.pages.dev)** (Cloudflare Pages auto-deploys on every push to `main`)

Each client sits at `dms-demo-sites.pages.dev/<slug>/`

## Generation pipeline

Built by **[dms-demo-engine](https://github.com/Timetowakeupp/dms-demo-engine)** — a GHL lead triggers n8n, which runs `build-demo.py`, which commits new files here, which triggers a Cloudflare Pages deploy.

Humans don't manually edit this repo — it's rebuild-safe output.
