# Encouraging Word / Palabra de Ánimo

**Brother Tom's Lifeware** — *Software that helps you with life* (John 14:6).

A free daily devotional in **English and Spanish**: one verse, a short thought, and a prayer. Big, obvious controls. Clean text, with read-aloud at a relaxed pace. Made especially for people who may not have a lot of resources — it runs on a phone or computer, works offline from a folder or USB stick, and asks for no account and no money.

> "I am Brother Tom. Look up."
> "Soy Brother Tom. Mira hacia arriba."

## What's here

- `index.html` — the whole app in one file (no build step, no dependencies), with an English/Español toggle.
- `data/encouraging-word-90.json` — the first 90 days in English (KJV), structured data.
- `data/encouraging-word-90-es.json` — los primeros 90 días en español (Reina-Valera 1909).
- `data/entries.js` / `data/entries-es.js` — the same entries as script includes, so the app works from `file://` (offline/USB) where fetching JSON would be blocked.

## How to run

- **Just open it:** double-click `index.html`, or put the folder on a USB stick and open it on any computer.
- **Host it:** any static host works (GitHub Pages, Netlify, a church website). Upload the folder as-is.
- **On a phone:** open the hosted page, then Share → Add to Home Screen. That also keeps Safari from erasing saved favorites after a week.

The app opens in Spanish on Spanish-language devices and remembers your choice. Day 1 starts the first day the app is opened and is remembered on the device. Favorites and settings stay on the device only — nothing is sent anywhere.

## The data format

Each day is one entry with named variables — simple structured text, easy to extend:

```json
{
  "day": 1,
  "theme": "Peace",
  "reference": "Psalm 46:10",
  "book_code": "PSA",
  "chapter": 46,
  "verse": 10,
  "translation": "KJV",
  "verse_text": "Be still, and know that I am God…",
  "thought": "Some days the noise gets there before we do…",
  "prayer": "Lord, quiet my heart this morning… Amen."
}
```

`book_code` / `chapter` / `verse` are there so an entry can link into the Peace Bible app at the exact verse. The Spanish file uses the same shape, with Reina-Valera 1909 verse text.

## About the devotionals

Each day centers on who God is and who you are in Christ: loved, accepted, and held by Him. The first 90 days are complete in English and Spanish, with more to come.

## Status

First 90 days complete in English and Spanish. Verse text: KJV and Reina-Valera 1909, both public domain.

## License

- **Code** (`index.html`): MIT License — see `LICENSE`. Use it, adapt it, share it.
- **Devotional content** (`data/` thoughts and prayers): CC BY-NC-ND 4.0 — see `CONTENT-LICENSE.md`. Share it freely with credit to Brother Tom; it must remain free, and please don't change the writing.
- **Verse text** (KJV, Reina-Valera 1909): public domain.

© 2026 Thomas Robert Marr, also known as Brother Tom.
