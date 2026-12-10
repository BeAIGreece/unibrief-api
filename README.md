# UniBrief.eu

RSS feeds from European universities, served as static JSON via GitHub Pages at
`api-rss-feeds.unibrief.eu`.

## How the app navigates (hardcode ONE url)

The app hardcodes a single URL. Every file then points to the next one:

```
STEP 1  GET  https://api-rss-feeds.unibrief.eu/countries.json      ← hardcode this
        [{ "name": "Greece", "code": "GR", "file": "gr.json" }]

STEP 2  GET  https://api-rss-feeds.unibrief.eu/gr.json             ← file from step 1
        [{ "name": "…, "short": "DUTH", "domain": "duth.gr", "file": "gr/DUTH.json" }, …]

STEP 3  GET  https://api-rss-feeds.unibrief.eu/gr/DUTH.json        ← file from step 2
        [{ "name": "Νομικής", "name_en": "Law",
           "rss_url": "https://law.duth.gr/feed/", "type": "department" }, …]

STEP 4  fetch rss_url directly from the university (external feed, not proxied)
```

Rules for coding: resolve each `file` relative to the current URL; there are no
paths to build and no base-url config. A level is just a JSON array — show each
entry's `name`, follow its `file` until `rss_url` appears.

Keep only **one RSS feed per department** (and one `main` feed per university):
if a department exposes several feeds (general, category, tag), pick a single
representative announcement feed for it.

Use the **simplest department name** for `name` / `name_en` — just the
department itself (e.g. `Νομικής` / `Law`), not announcement prefixes
(`Ανακοινώσεις - …`), university suffixes (`… ΑΠΘ`), or category words
(`Νέα`, `News`).

## Folder layout

```
/countries.json          ← step 1: list of countries  [{name, code, file}]
/gr.json                 ← step 2: universities of Greece  [{name, short, domain, file}]
/gr/DUTH.json            ← step 3: departments/feeds of one university  [{name, name_en, rss_url, type}]
/gr/AUEB.json
/gr/AUA.json             ← "[]" until feeds are verified and added
…
```

| Level | File | Fields |
|---|---|---|
| 1 | `countries.json` | `name`, `code`, `file` |
| 2 | `{cc}.json` (e.g. `gr.json`) | `name`, `short`, `domain`, `file` |
| 3 | `{cc}/{SHORT}.json` | `name` (simple department name), `name_en`, `rss_url`, `type` (`main` \| `department`) |

## Covered so far

- **Greece (GR)** — 24 public universities in `gr.json` (source list: GRNET AAI participants, https://aai.grnet.gr/participants)
- **Feeds verified live:** AUA, ASFA, AUEB, AUTH, DUTH, HUA, HMU, IHU, NTUA, PANTEION, UAEGEAN, UNIPI, UOC, UOI, UPATRAS, UOWM, UTH → in their `gr/{SHORT}.json` files
- Empty `[]` university files simply mean "no verified feed yet" — they are valid and the app must handle them.

## Adding a country / university / department

Quickest: open an issue with the **"New University / Department Addition"**
form (`.github/ISSUE_TEMPLATE/new-university.yml`) — simplest department name,
English name, short code, RSS URL.

Or by PR: create the JSON following the table above, then link it from the
level above (`file` field). Verify the feed loads before submitting.
