# Google Maps Lead Scraper — Playwright (Python)
Contact neildojeta@gmail.com for more info

A multi-process Google Maps scraper that extracts business leads (name, phone, address, website, rating, reviews) by combining business types with locations into search queries. It runs multiple headless Chromium browsers in parallel, pre-filters incomplete listings from the feed preview to save time, deduplicates results, and outputs per-query CSV files plus a single combined CSV.

---

## Features

- **Multi-process parallelism** — launches `N` independent browser processes (default 3), distributing queries round-robin for balanced workloads.
- **Preview-level pre-filtering** — inspects the feed card for each listing *before* clicking into it. Listings missing a phone number, address, or website in the preview are skipped entirely, saving 2–3 seconds per skip.
- **Post-scrape filtering & dedup** — after extraction, rows missing required fields are dropped and duplicates (by phone + address + website) are removed via an external `dedup.py` module.
- **Virtualized-feed handling** — Google Maps keeps only ~40 articles in the DOM at any time. The scraper tracks progress via `aria-label` sets (not DOM indices), scrolling in configurable batches (`SCROLL_BATCH_SIZE`) and detecting stale/end-of-list states.
- **Anti-detection measures** — rotates User-Agent, disables the `navigator.webdriver` flag, types queries keystroke-by-keystroke to trigger Maps' JS handlers, dismisses consent/sign-in popups, and periodically restarts the browser to reset fingerprinting.
- **Memory management** — runs Python GC, clears browser JS heap, and on Windows calls OS-level heap compaction + working-set trimming. Configurable flush and browser-restart intervals.
- **Organized output** — CSVs are saved under `output/<business_type>/`, logs under `logs/<business_type>/`, and everything is merged into `output/_combined_leads.csv` at the end.

---

## Requirements

- Python 3.10+
- [Playwright for Python](https://playwright.dev/python/)

### Install

```bash
pip install playwright
playwright install chromium
```

> The script also imports `dedup.deduplicate_rows` — make sure `dedup.py` is in the same directory.

---

## Input Files

### `sample_businesses.csv`

A CSV (or plain list) of business types / service categories to search for. The first row is auto-detected as a header if it contains keywords like "business", "type", "category", etc.

```
Business Type
HVAC Services
Plumbing Services
Roofing Contractors
```

### `location.txt`

One location per line — cities, states, regions, or any geographic qualifier.

```
North Carolina
South Carolina
Virginia
```

The scraper builds queries by combining every business type with every location, e.g. `"HVAC Services in North Carolina"`.

---

## Usage

```bash
python scraper_multiple_pre_filterphone.py
```

On launch the script prints all queries it will run, then prompts:

```
How many listings per query? (enter a number, or "all"):
```

Enter a number (e.g. `50`) or type `all` (caps at 120 per query).

---

## Configuration

All tuning constants live at the top of the script:

| Constant | Default | Description |
|---|---|---|
| `NUM_BROWSERS` | `3` | Parallel browser processes |
| `SCROLL_BATCH_SIZE` | `10` | New unseen results to accumulate per scroll cycle before scraping them |
| `FLUSH_EVERY` | `1` | Run memory flush every N queries per browser |
| `RESTART_BROWSER_EVERY` | `1` | Kill and relaunch the browser every N queries (resets DOM bloat and fingerprint) |

---

## Output

```
output/
├── HVAC_Services/
│   ├── HVAC_Services_in_North_Carolina.csv
│   └── HVAC_Services_in_South_Carolina.csv
├── Plumbing_Services/
│   └── ...
└── _combined_leads.csv
```

Each CSV has the following columns:

| Column | Description |
|---|---|
| Business Name | Name from the listing's `<h1>` |
| Phone Number | Extracted from `data-item-id="phone"` or tooltip fallback |
| Address | Full address string |
| City | Parsed from the address |
| State | Parsed from the address (two-letter code when available) |
| Website | Cleaned origin + path (no trailing slash) |
| Rating | Star rating (e.g. `4.8`) |
| Reviews | Review count (digits only) |
| Search Query | The query that produced this result |

---

## Logging

Logs are written per business type under `logs/<business_type>/` with a timestamped filename. Each log captures DEBUG-level detail to the file and INFO-level output to the console.

---

## How It Works

1. **Query generation** — every `(business_type, location)` pair becomes a Google Maps search query.
2. **Round-robin dispatch** — queries are distributed evenly across `NUM_BROWSERS` worker processes.
3. **Per-query scrape cycle:**
   - Navigate to Google Maps and type the query into the search box.
   - Wait for the results feed to appear.
   - **Pre-skip** visible listings that lack phone/address/website in their preview card.
   - Click each remaining listing → wait for the detail panel → extract data via injected JS → navigate back.
   - When all visible articles are scraped, scroll for the next batch and repeat.
4. **Post-processing** — each query's results are filtered (must have phone + address + website), deduplicated, and saved to a per-query CSV.
5. **Combine** — after all workers finish, every per-query CSV is merged into `_combined_leads.csv`.

---

## Notes

- The browser restarts after every query by default (`RESTART_BROWSER_EVERY = 1`). This is aggressive but helps avoid detection on long runs. Increase it if startup overhead is a concern.
- Google Maps may return fewer results than requested depending on the query and region.
- The `dedup.py` module must expose a `deduplicate_rows(rows: list[dict]) -> list[dict]` function.
- Running too many browsers on a low-resource machine may cause timeouts — reduce `NUM_BROWSERS` accordingly.
