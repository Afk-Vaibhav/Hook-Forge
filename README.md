# ⚒ HookForge

A local, offline-friendly YouTube **Title & Description Generator** with a
built-in scoring engine, title rewriter, and description/thumbnail-text
generator. Runs entirely on your own machine — no accounts, no paid APIs,
no data leaving your computer.

---

## Features

- **Title Generator** — enter a topic, audience, and video type, get 8–10
  titles built from proven hook formulas, each labeled with a hook type
  (Curiosity, Story, Mistake, Authority, Warning, Value, Fear,
  Transformation) and scored out of 10.
- **Hook Formula Engine** — 25+ structured title templates
  ("I tried ___ for 30 days", "Nobody tells you about ___", etc.) combined
  with your input and the active style preset.
- **Title Rewrite Tool** — paste a weak title, get 5 rewritten high-CTR
  versions with a before/after score comparison.
- **Description Generator** — produces a structured description (hook
  line, value explanation, SEO keywords, CTA) ready to paste into YouTube.
- **Thumbnail Text Suggestions** — 3–5 punchy 2–4 word phrases per topic.
- **Style Presets** — Default, MrBeast Style, Educational, and Indian Vlog
  (Hinglish) — changes the tone of everything generated.
- **Local History** — every generation is saved to a local JSON file. Click
  any history entry to reload it into the form and reuse or edit it.

Scoring is 100% rule-based (emotional words, ideal length, curiosity-gap
phrasing, numbers/power words) — no external AI calls, so it works fully
offline once installed.

---

## Requirements

- [Node.js](https://nodejs.org) version 16 or newer (includes `npm`).

---

## Setup

1. Open a terminal in this project folder.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the app:

   ```bash
   npm start
   ```

4. Open your browser to:

   ```
   http://localhost:4321
   ```

That's it — the whole app (frontend + backend + your history) runs
locally. Closing the terminal stops the server; running `npm start` again
picks up right where you left off, since history is saved to
`server/data/history.json`.

> Want a different port? Set the `PORT` environment variable, e.g.
> `PORT=5000 npm start`.

---

## Project Structure

```
hookforge/
├── package.json
├── README.md
├── server/
│   ├── server.js                 # Express app + all API routes
│   ├── data/
│   │   └── history.json          # Local "database" (auto-created/updated)
│   └── lib/
│       ├── hookTemplates.js      # Title templates + style presets
│       ├── scoring.js            # Rule-based title scoring engine
│       ├── titleGenerator.js     # Title Generator logic
│       ├── titleRewriter.js      # Title Rewrite Tool logic
│       ├── descriptionGenerator.js
│       ├── thumbnailGenerator.js
│       └── historyStore.js       # Read/write history.json
└── public/
    ├── index.html
    ├── css/style.css
    └── js/app.js
```

---

## API Endpoints

All endpoints are local (`http://localhost:4321/api/...`) and return JSON.

| Method | Endpoint                     | Purpose                                   |
|--------|-------------------------------|--------------------------------------------|
| GET    | `/api/styles`                 | List available style presets              |
| POST   | `/api/generate-titles`        | Generate 8–10 scored titles               |
| POST   | `/api/rewrite-title`          | Rewrite a weak title into 5 versions      |
| POST   | `/api/generate-description`   | Generate a description + thumbnail text   |
| POST   | `/api/generate-thumbnails`    | Regenerate just the thumbnail text ideas  |
| GET    | `/api/history`                | List saved history entries                |
| POST   | `/api/history`                | Save a new history entry                  |
| DELETE | `/api/history/:id`            | Delete one history entry                  |
| DELETE | `/api/history`                | Clear all history                         |

---

## Notes

- **No paid APIs, no internet required after `npm install`.** All
  generation is done with local template + scoring logic.
- History is stored as plain JSON at `server/data/history.json`. Delete
  that file (or use "Clear" in the sidebar) to reset your history.
- The scoring model is intentionally transparent and rule-based (not a
  black box), so results are consistent and instant.
