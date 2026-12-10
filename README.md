# UniBrief.eu

## Purpose

UniBrief supports the API to use RSS feeds from universities across Europe. This repository will be hosted on GitHub Pages at `api-rss-feeds.unibrief.eu`.

## Data Structure

### Countries

A JSON list of countries, each containing:
- `name`: Country name (e.g., "Greece")
- `code`: ISO country code (e.g., "GR")
- `iso3`: ISO3 country code (e.g., "GRC")
- `unis`: Array of university short codes belonging to this country
- `rss_base`: Base URL for the country's RSS feeds (e.g., `https://api-rss-feeds.unibrief.eu/greece`)

**Example**: `data/countries/greece.json`

### Universities

Per-country university listing with department RSS feed URLs.

**Example**: `data/universities/greek-unis.json`

Each university entry contains:
- `name`: Full university name
- `domain`: Official website domain
- `short`: 3-4 character abbreviation used in URLs/navigation

### List of 24 Greek Public Universities

1. **AUA** - Agricultural University of Athens (aua.gr)
2. **AUTH** - Aristotle University of Thessaloniki (auth.gr)
3. **ASFA** - Athens School of Fine Arts (asfa.gr)
4. **AUEB** - Athens University of Economics and Business (aueb.gr)
5. **DUTH** - Democritus University of Thrace (duth.gr)
6. **HUA** - Harokopio University (hua.gr)
7. **HMU** - Hellenic Mediterranean University (nmc.hmu.gr)
8. **HOU** - Hellenic Open University (eap.gr)
9. **IHU** - International Hellenic University (ihu.gr)
10. **IONION** - Ionian University (ionio.gr)
11. **NTUA** - National Technical University of Athens (ntua.gr)
12. **UOA** - National and Kapodistrian University of Athens (uoa.gr)
13. **PANTEION** - Panteion University of social and political sciences (panteion.gr)
14. **TUC** - Technical University of Crete (tuc.gr)
15. **UOC** - University of Crete (uoc.gr)
16. **UOI** - University of Ioannina (uoi.gr)
17. **UOM** - University of Macedonia (uom.gr)
18. **UPATRAS** - University of Patras (upatras.gr)
19. **UNIPI** - University of Piraeus (unipi.gr)
20. **UTH** - University of Thessaly (uth.gr)
21. **UNIWA** - University of West Attica (uniwa.gr)
22. **UOWM** - University of Western Macedonia (uowm.gr)
23. **UAEGEAN** - University of the Aegean (aegean.gr)
24. **UOP** - University of the Peloponnese (uop.gr)

## Per-University Department RSS Feeds

Within each university folder, departments have their own RSS feed files:

```
data/universities/greek-unis.json   <- master list
data/universities/AUA/              <- folder per university short code
  └─ departments.json               <- list of departments with RSS URLs
  └─ dept-name1-rss.xml             <- RSS feed for department 1
  └─ dept-name2-rss.xml             <- RSS feed for department 2
  └─ ...
```

The **app (Android/iOS)** will read from the master `countries` JSON first, then select a country, then browse universities, then per-university departments — all driven by these files.

## Adding New Universities / Departments

To add a new university or department, please use the [GitHub Issues](https://github.com/angeloschouvardas/unibrief-api/issues) form (see `.github/ISSUE_TEMPLATE/`), or submit a Pull Request with new JSON files following the same structure.

### Form for Additions (GitHub)

1. **Open an Issue** using the template
2. **Or fork the repo** and add/modify JSON files in:
   - `data/countries/` — one JSON per country
   - `data/universities/` — one JSON per country with university short codes
   - `data/universities/{short}/` — department RSS feed XML/JSON files
3. **Submit PR** — maintainer will review and merge

## API Routes (GitHub Pages)

The hosted API at `api-rss-feeds.unibrief.eu` will serve the JSON structure:

- `GET /countries` — list all countries
- `GET /countries/{code}` — get country details with university list
- `GET /universities` — get all universities grouped by country
- `GET /universities/{short}` — get university details and department RSS feeds
- `GET /universities/{short}/departments` — list department RSS feeds

## Tutorials

- **Basic navigation**: Read `data/countries/greece.json` → select country → read `data/universities/greek-unis.json` → browse university departments
- **App integration**: The mobile apps will fetch from the single base URL `https://api-rss-feeds.unibrief.eu/` and navigate the JSON hierarchy
- **Adding data**: Follow the GitHub Issue template or submit PR with JSON files

## Development

This repository contains the data files that power the UniBrief API. The frontend/mobile apps consume these JSON files to:

1. Show country selector
2. Show university selector per country
3. Show department RSS feed URLs
4. Load and display RSS content

The structure is designed to be simple, flat JSON that can be easily parsed by any frontend framework or mobile app.

---

*Last updated: 2026-12-10*
