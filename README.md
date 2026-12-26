# Bursa Equity Pipeline

Turns Bursa Malaysia annual report PDFs into a queryable database of financial
statement line items — deterministic extraction, no LLM needed for the core path.

## The design bet

Bursa filings are **visually inconsistent but semantically standardised** — every issuer
reports under MFRS (= IFRS), but the tables come in every imaginable combination of
borders, shading, fonts and column order.

The pipeline does not parse layouts by style. It:

1. **Extracts cells with coordinates** deterministically. Figures are right-aligned in
   every filing, so clustering the *right edges* of numeric words recovers the columns
   regardless of styling. (`src/bursa/extract/layout.py`)
2. **Maps labels to concepts** via a seeded synonym table (~500 synonyms across 137
   concepts, English + Malay, including bank and REIT-specific vocabulary). The LLM mapper
   (`src/bursa/mapping/llm_mapper.py`) exists for unmapped rows but the deterministic path
   handles the vast majority. The model is never shown a number and never asked to produce
   one — `assert_no_figures` enforces this at runtime.
3. **Validates against accounting identities.** 12 rules per period: assets = liabilities +
   equity, the balance sheet foots, profit before tax reconciles to profit after tax, cash
   flow rolls forward, EPS × shares ≈ PATAMI, the equity statement closes to the balance
   sheet, and so on (`src/bursa/validate/rules.py`). Cross-period checks add magnitude
   sanity, Q4 = full year − (Q1 + Q2 + Q3), equity roll-forward and cross-document
   comparative matching.
4. **Cross-validates against yfinance** — 6 key concepts benchmarked against Yahoo Finance
   data, classified as MATCH/CLOSE/MISMATCH/SCALE_ERROR.

## Quick start

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\pip install -e ".[dev,export]"
.venv\Scripts\activate
```

macOS / Linux:

```bash
python3 -m venv .venv
.venv/bin/pip install -e ".[dev,export]"
source .venv/bin/activate
```

Then, on any platform:

```bash
bursa init-db          # schema + 137 concepts + 499 seed synonyms
bursa company add 1295 "Public Bank Berhad"   # or: bursa company import-csv bursa_main_market.csv
bursa upload report.pdf --company 1295        # full pipeline in one shot
bursa serve            # API + progress dashboard at http://localhost:8000
```

Settings come from `.env` (copy `.env.example`). With no `.env`, the database is a local
SQLite file. Only the LLM mapper, IR-URL discovery and the morning brief call the
Anthropic API; extraction, validation and analysis run without credentials.

## CLI Commands

| Command | Description |
|---------|-------------|
| `bursa init-db` | Migrate the schema to the latest Alembic revision and seed the concept taxonomy |
| `bursa seed` | Insert (or top up) the 137 concepts and their seed synonyms |
| `bursa upload <pdf> -c <CODE>` | Upload a PDF and run the full pipeline |
| `bursa ingest [path]` | Ingest PDFs from the inbox or a path |
| `bursa serve` | Start the FastAPI server and progress dashboard |
| `bursa status` | Pipeline health at a glance |
| `bursa company add/list/set-ir-url/import-csv` | Manage companies |
| `bursa scrape annual-reports` | Crawl IR sites for annual reports |
| `bursa scrape discover-ir-urls` | Use Claude + web search to find IR URLs |
| `bursa scrape import-ir-urls` | Import IR URL candidates from a JSON file instead of calling the API |
| `bursa scrape report` / `scrape prune` | Summarise a scrape run; delete ingested documents with no primary statement |
| `bursa extract statements` | Extract IS, BS, CF, EQ from documents |
| `bursa normalize facts` | Write Fact rows from extractions. PDF extraction runs in `--workers` processes (default: CPUs − 2, ~7x faster on 12 threads); one process writes, a commit per company. `--only-without-facts` skips companies already done |
| `bursa normalize derive` | Derive missing facts from identities |
| `bursa validate facts` | Run accounting-identity validation |
| `bursa validate comparative` | Cross-document consistency check |
| `bursa benchmark facts` | Cross-validate against yfinance |
| `bursa valuation metrics` | Compute FCFF, FCFE, EBITDA, EV |
| `bursa analysis dupont` | 3- and 5-factor DuPont ROE decomposition |
| `bursa analysis growth` | Revenue / earnings / asset CAGR (3Y, 5Y), ROE trend |
| `bursa analysis prices` | P/E, P/B, EV/EBITDA, dividend yield at FY-end close (yfinance) |
| `bursa peers sector NAME` / `peers peers CODE` / `peers sectors` | Sector medians, quartiles, percentile ranks; one company vs its peers; sector list |
| `bursa export excel -c CODE` / `export csv -o FILE` | Analyst workbook per company / long CSV (`pip install .[export]`) |
| `bursa db upgrade` / `downgrade` / `stamp` / `current` / `check` / `revision` | Alembic schema migrations |
| `bursa storage migrate-to-r2` / `storage verify` | Copy local PDFs to R2 (dry run unless `--execute`) |
| `bursa dividends history CODE` / `dividends screen` | Dividend history; consistent-payer screen |
| `bursa fiveyear check -c CODE` | Compare facts with the report's own 5-year summary |
| `bursa hygiene report` | Read-only data-quality decision list (duplicates, wrong codes, junk docs) |
| `bursa brief generate [--date]` | Research the daily morning brief via the Anthropic API (web search); needs credentials |
| `bursa brief validate` / `schema` / `list` | Check brief files against the format, print its JSON Schema, list dates |

### Daily morning brief

Malaysian macro developments and top Bursa corporate news, shown under Results feed →
Morning briefs. One JSON file per day in `briefs/` (gitignored), following
`src/bursa/briefs/schema.py`; the research brief both generators follow is
`src/bursa/briefs/instructions.md`. Two ways to produce it:

- a Claude Code scheduled task (`bursa-morning-brief`, weekdays ~7:30 am MYT) that researches
  with web search, writes the file and validates it with `bursa brief validate`;
- `bursa brief generate`, which does the same through the Anthropic API. Model and effort
  come from `BRIEF_MODEL` (default `claude-sonnet-5-5`; `claude-haiku-5-5` is cheaper) and
  `BRIEF_EFFORT` (default `medium`), or `--model` per run; it prints token and search usage.

The app adds the deterministic part itself: upcoming annual reports and the statutory filing
calendar for the next 14 days.

## API

Start with `bursa serve`. The progress dashboard is at `http://localhost:8000/` (pipeline
funnel, per-company coverage by fiscal year, validation/benchmark rates, live job progress for
`bursa normalize facts`, roadmap status); API docs at `http://localhost:8000/docs`.

| Endpoint | Description |
|----------|-------------|
| `GET /api/status` | Pipeline health |
| `GET /api/progress` | Dashboard snapshot: funnel, coverage, jobs, roadmap |
| `GET /api/feed?months=&days=` | Results feed: results grouped by FY-end month with digests, plus upcoming Listing Requirements filing deadlines |
| `GET /api/feed/briefs`, `GET /api/feed/brief?date=` | Daily Bursa morning brief (macro + corporate news from `briefs/YYYY-MM-DD.json`) plus upcoming annual reports and the filing calendar |
| `GET /api/feed/report/{code}?fy=` | Per-company results report: bottom line, headline numbers vs prior year, flags, sector context, data quality |
| `GET /api/peers/sectors`, `/api/peers/sector/{sector}`, `/api/peers/{code}` | Peer comparison |
| `GET /api/dividends/{code}?prices=` | Dividend history: DPS, payout, cover, streak, yield |
| `GET /api/fiveyear/{code}` | Facts vs the report's own 5-year summary page |
| `GET /api/review`, `POST /api/review/{id}/resolve`, `GET /api/concepts` | Concept-review queue for unmapped labels |
| `GET /api/companies` | List/search companies |
| `GET /api/companies/{code}` | Company detail with documents |
| `POST /api/upload` | Upload PDF, run pipeline |
| `POST /api/upload/ingest`, `POST /api/upload/finalize/{code}` | Bulk upload: ingest each PDF, then normalize/derive/validate once per company (Upload → Bulk / folder in the UI) |
| `GET /api/facts/{code}` | Facts by company/period |
| `GET /api/validation/{code}` | Validation results |
| `GET /api/benchmark/{code}` | Benchmark results |
| `GET /api/valuation/{code}` | Valuation metrics |
| `GET /api/analysis/{code}/dupont` | DuPont decomposition |
| `GET /api/analysis/{code}/growth` | Growth rates and ROE trend |
| `GET /api/analysis/{code}/prices` | Market-price ratios |

React frontend (dashboard, results feed + per-company results reports, companies, company detail
with valuation / DuPont / growth / dividends / 5-year check / peers tabs, peers, upload, concept review): `cd frontend; npm install; npm run dev`
→ http://localhost:3000 (proxies `/api` to the backend on :8000). See `frontend/README.md`.

## Pipeline stages

```
scrape → ingest → extract → normalize → derive → validate → benchmark → valuation
```

## Coverage

In the author's local database (as of October 2026):

- 977 companies registered, 592 with documents
- 82.4% by market cap (RM1,599B / RM1,940B), 92.5% of large caps
- 5-year backfill (2021–2026)
- 137 concepts across IS, BS, CF, EQ (including bank and REIT-specific)

## Why a fact is keyed by the document that reported it

`facts` is unique on
`(company, concept, period, basis, continuity, reported_in_document_id)`.

FY2023 as originally filed and FY2023 as restated in the FY2024 report are **two
different true facts**. Keying on the reporting document means restatements, prior-period
comparatives and re-extractions coexist instead of colliding.

## Layout

```
src/bursa/
  api/               FastAPI backend (companies, upload, facts, validation, benchmark, valuation,
                     analysis, peers, dividends, five-year check, results feed, concept review)
    static/          progress dashboard served at /
  config.py          settings (.env)
  cli.py             Typer CLI
  hygiene.py         read-only data-quality decision list
  db/                models, enums, session, Alembic migrations
  storage/           local + Cloudflare R2 behind one interface
  scrapers/          IR website crawler, content filter, robots.txt compliance
  extract/
    classify.py      page classification (IS, BS, CF, EQ headings)
    layout.py        cells + bounding boxes via right-edge clustering
    page_scoring.py  two-layer page selection (keywords + numeric density)
    statement_extract.py  full extraction orchestration
    eps_note.py      share count from the EPS note
    five_year.py     the report's own 5-year summary page
    ocr.py           OCR fallback for scanned pages (not yet verified on a real scan)
  mapping/
    taxonomy.py      137 canonical concepts with seed synonyms
    synonyms.py      label normalisation + deterministic synonym lookup
    llm_mapper.py    LLM classifier (labels in, concepts out, never sees figures)
  normalize/         numbers, scale, fiscal calendar
  pipeline/          ingest, normalize, derive, validate stages
  validate/
    rules.py         12 per-period accounting-identity rules + cross-period checks
    comparative.py   cross-document consistency (restatement detection)
    five_year_check.py  facts vs the 5-year summary page
  benchmark/         yfinance cross-validation
  valuation/         FCFF, FCFE, EBITDA, EV computation
  analysis/          annual fact selection, DuPont, growth, market-price ratios, peers,
                     dividends, results feed
  export/            Excel workbook per company, long CSV
  briefs/            daily morning brief: schema, generator, research instructions
frontend/            React + Vite UI (see frontend/README.md)
tests/               478 tests
scripts/
  export_cache.py    dump facts + validation results to a pickle for quick analysis
  scraping/          one-off batch scrapers used to build the PDF library (run from the repo root)
data/scrape_runs/    company lists, logs and IR-URL candidates from those scrape batches
docs/HANDOFF.md      development log: what was built and fixed, session by session
```

Reference files kept at the repo root:

| File | Used by |
|---|---|
| `bursa_main_market.csv` | Main Market listing (code, name, sector); `company import-csv`, `hygiene report` |
| `Malaysia_Company_Ind_2025.xlsx` | Damodaran industry classification; the source of the sector map built into `benchmark/sectors.py` |
| `market_cap_report.json` | Market caps from yfinance, used by `hygiene report` |
| `manual_downloads.txt` | Companies whose reports need manual download, with market caps; dashboard and `hygiene report` |
| `statement_extraction.json` | Output of `bursa extract statements` for 74 companies (raw rows, no PDFs) |

## Tests

```powershell
.venv\Scripts\python -m pytest -q     # 478 tests  (macOS / Linux: .venv/bin/python -m pytest -q)
```

## Roadmap

### Data Completeness

- [ ] Process 385 manual-download companies (3 large + 24 mid + 358 small) — see `manual_downloads.txt`
- [x] Add quarterly report ingestion (Q1–Q4 period semantics, cumulative vs individual quarter) — Bursa's standard 4-column layout
- [ ] Historical data before 2021

### Infrastructure

- [x] Alembic migrations for schema evolution (`bursa db ...`; existing DBs: `bursa db stamp`)
- [ ] Switch to R2 cloud storage for team access — ready and tested offline (`bursa storage migrate-to-r2`, dry run by default); needs R2 credentials to flip
- [x] Export to Excel/CSV for analyst consumption
- [x] React frontend (dashboard, company detail, upload UI, concept review UI) — in `frontend/`

### Extraction Quality

- [ ] OCR support for scanned PDFs (Tesseract + pdf2image) — `--ocr` flag wired, not yet verified on a real scanned PDF
- [ ] Wire LLM concept mapper for unmapped rows (exists in `src/bursa/mapping/llm_mapper.py`)
- [x] Equity statement matrix layout → structured facts normalization

### Validation & Analysis

- [ ] Bursa financial highlights cross-check
- [x] 5-year summary page extraction and cross-validation
- [x] EPS back-check against shares outstanding (shares from the EPS note; `eps_consistency` rule)
- [x] Share price integration (P/E, P/B, EV/EBITDA with market data)
- [x] Dividend history and yield tracking
- [x] Growth rate computation (revenue CAGR, earnings growth)
- [x] DuPont decomposition (3-factor and 5-factor ROE)
- [x] Peer comparison / sector analysis

## Legal

`bursamalaysia.com` is never targeted — it sits behind a Cloudflare CAPTCHA. For IR sites:
`robots.txt` is checked and respected per host at runtime. Annual report PDFs are
copyrighted: keep originals private. Extracted numeric facts are facts; the source PDFs are
not yours to redistribute.
