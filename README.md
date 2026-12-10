# Momento Viewer

A free, local, single-file HTML viewer for the iPhone Momento journal exports. Read your journal in a browser — no install, no account, nothing uploaded.

## Why I built this

I have an extensive journal going back decades and no good way to read it on my Mac — Momento never made a Mac app, and the iOS app hasn't been updated since December 2023. Day One poorly imports Momento, and I'm not paying a subscription to read my own journal. So I built a viewer.

## Download

Download `momento-viewer.html` from the [latest release](releases/latest) — or clone this repo and open the file directly. That's the whole install: one file, double-click to open.

## How to use

1. In Momento, export your journal — the `.zip` file Momento makes (include media if you want your photos).
2. Download `momento-viewer.html` from the latest release above.
3. Double-click it to open in any modern browser (Safari, Chrome, Edge, Firefox).
4. Click **Choose .zip file…** or drag the `.zip` onto the page.
5. Browse.

## What it does

- One page per day, entries at their timestamps, photos inline at theirs; previous/next day navigation, and click a photo to step through the day's photos
- Full-text search with highlighted snippets, click through to the day
- Calendar, and filters by tag, person, and place — your journal's own most-used tags lead
- On This Day, a random-day Surprise Me, and a photo gallery grouped by year
- Stats: a plain-English summary of the journal ("the journal, in other words"), charts by year, month, and time of day, streaks and gaps, a year-by-year table, and word clouds. The Words per entry chart has an All entries / Full entries toggle (Full entries = more than 10 words), so one- and two-word stubs don't drag the average down.
- Print a day, a set of results, or the whole journal
- Six color themes (red, blue, emerald, gold, graphite, plum) in a dropdown, font size controls, and a comfortable/widescreen reading width

I tested it on my full library — 7,000+ days, 15,000+ entries, 5,000+ photos, about 3.1 million words — and it handles it fine.

## Privacy

Everything runs locally in your browser — your journal is held in memory only, never uploaded anywhere, and the file makes zero network requests. There is no account, no analytics, no tracking. It ships empty: no journal included.

## What it doesn't do

- No videos. A single iPhone video can dwarf the whole text archive, and this is an HTML file, not a media app. Photos only.
- No Events, pinned places, or external feeds — the export doesn't really carry those anyway.
- No Starred page. Momento removed its 1–5 star rating; if you want to mark favorites, a custom tag does the job and the tag filter picks it up.

## Large journals

The text of 20+ years is only about 25 MB — photos decide the size. A `.zip` up to about 2–3 GB loads comfortably on a 16 GB Mac; much beyond that and the browser may struggle with memory.

## Screenshots

![Load screen](screenshots/upload.png)

_Load screen: drop in the export Momento makes._

![Day view](screenshots/day.png)

_A day page: entries at their timestamps, photos inline, previous/next day navigation._

![Search results](screenshots/search.png)

_Full-text search with highlighted matches and click-through to the day._

![Photo lightbox](screenshots/lightbox.jpeg)

_Click a photo to open it full-screen and step through the day's photos._

![On This Day](screenshots/on-this-day.png)

_On This Day: today's date in past years, most recent first._

![Photo gallery](screenshots/gallery.jpeg)

_Photo gallery: all photos grouped by year, newest first, with jump-to-year._

![Stats dashboard](screenshots/dashboard.png)

_Stats dashboard: compare years, months, time of day, and more._

![Stats home](screenshots/stats.png)

_Stats home: the journal in everyday terms — novels, printed pages, read-aloud days._

![Word cloud](screenshots/word-cloud.png)

_Word clouds: top words overall, and distinctive words by year, tag, person, or decade._

## Make it your own

It's one HTML file — open it in any editor, or drop it into your AI editor of choice and ask for changes. If you share a modified version, keep the `Required Notice: Copyright (c) 2026 sklender` line for the base code and add your own `© [year] [name]` line for your revisions.

## License

Free to use and modify for non-commercial purposes. It may not be sold. Provided as-is, with no warranty or support. Licensed under the PolyForm Noncommercial License 1.0.0 — see [LICENSE](LICENSE). © 2026 sklender. Not affiliated with Momento or d3i Ltd. — this is a fan-made tool that reads the plain-text export Momento itself produces; it contains no Momento code.
