# Thailand Construction Material Price Tracker

A local web app that shows Thai construction material prices with name,
unit, price, and last-updated time — and can refresh prices from live
government sources.

## What's inside

```
app.py                 # backend + local HTTP server (port 8787)
dashboard.html         # single-page UI (served by app.py)
parse_pdf.py           # one-shot: parse the SPB 2568 reference PDF
materials_seed.json    # ~1,200 materials pre-extracted from the PDF
materials.db           # SQLite store (created on first run)
```

## Run it

```bash
# 1. Install the two deps used by the live scraper
pip install requests beautifulsoup4

# 2. Start the dashboard (auto-seeds from materials_seed.json)
python app.py

# 3. Open http://localhost:8787/ in your browser
```

## Refresh from live Thai sources

Click the "⟳ Refresh from web" button, or run from the shell:

```bash
python app.py --scrape-only     # update DB and exit
```

Live sources:

- Bureau of Trade & Economic Indices — <https://index.tpso.go.th/construction-material-prices>
- Ministry of Commerce price index — <http://www.indexpr.moc.go.th/>

Both sites change HTML from time to time. If the scraper returns 0
rows, open `app.py` and adjust the `scrape_tpso()` selectors to match
the current page markup.

## Schedule automatic updates

**Linux / macOS** — add to crontab for hourly updates:

```
0 * * * * cd /path/to/construction_app && /usr/bin/python3 app.py --scrape-only
```

**Windows** — Task Scheduler → Create Basic Task → Trigger: Daily
(repeat every 1 hour) → Action: `python app.py --scrape-only` in the
app directory.

## Dashboard features

- Full-text search across name, code, and category (Thai or English)
- Filter by category (20 categories: โครงสร้าง, คอนกรีต, เหล็ก, ไฟฟ้า …)
- Sort by any column (click the header)
- Per-material price history stored automatically
- "Last Updated" column shows the timestamp + source pill

## Data model

Every price change is appended to `price_history`, so you can chart
price movement for any `code` via `/api/history?code=A7153`.

## Sources & credits

- *บัญชีราคาค่าวัสดุและค่าแรงงาน ปี 2568* (SPB/OBEC, designobec.blogspot.com)
- Bureau of Trade & Economic Indices (สำนักดัชนีเศรษฐกิจการค้า)
- Ministry of Commerce (กระทรวงพาณิชย์)
