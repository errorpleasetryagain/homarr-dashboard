# Adam's Homarr Dashboard

A personal homelab dashboard config for Homarr.

## Services

| Service | URL | Notes |
|---|---|---|
| Navidrome | http://192.168.1.43:4533 | Music server on Nasty Nas |
| TrueNAS | http://192.168.1.43 | NAS management |
| Notion | https://notion.so | Shared notes (Adam + Aimee) |
| Apple Podcasts | https://podcasts.apple.com | Opens in browser |

## Widgets

- **Calendar** - Google Calendar integration (connect in Homarr settings)
- **RSS News** - F1, tech (The Verge), design (Dezeen), fashion (Vogue UK)
- **Savings Tracker** - London / Car / Life pots (manual update widget)

## RSS Feeds Included

- F1: `https://www.formula1.com/content/fom-website/en/latest/all.xml`
- Design/Art: `https://feeds.feedburner.com/dezeen`
- Tech: `https://www.theverge.com/rss/index.xml`
- Fashion: `https://www.vogue.co.uk/feed/rss`

## Phase 2

- Ollama / local AI agent integration

## Setup

1. Copy `homarr-config.json` to your Homarr config directory
2. Restart Homarr
3. Connect Google Calendar in Homarr integrations settings
4. Set savings pot targets manually in the widget

