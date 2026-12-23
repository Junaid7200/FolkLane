# FolkLane

FolkLane is a fashion discovery app that brings Pakistani clothing brands into one catalog. Instead of visiting a dozen brand websites, shoppers can browse luxury, casual and budget collections side by side, open any product, and add items to a single cart. Behind the storefront is a scraping backend that collects products from each brand's own site and stores them in SQLite.

**Live site:** [folklane.netlify.app](https://folklane.netlify.app)

## Results

- **676 products** from **11 Pakistani fashion brands** in one catalog.
- **12 brand scrapers**, each written for that brand's site, with retries, background jobs and a run history.
- One **repository layer** serves the same data from **SQLite in development** and a **JSON snapshot in production**, so the deployed app needs no database server.

## Features

### Storefront
- **Home page** with a hero, brand sliders, category cards and a scrolling marquee.
- **Three categories:** luxury, casual and budget. Each brand can sit in more than one.
- **Browse by category, then by brand** (`/category/$category`, `/category/$category/brand/$brand`).
- **Product detail page** with an image gallery, price in PKR and the brand's own description.
- **Cart** that persists in `localStorage`, and a demo checkout page with a shipping form and order summary.
- Image placeholders and a smart image component so missing or slow brand images do not break the layout.

### Scraping backend
- **Per-brand scrapers** in `src/server/scrapers/brands/` for the 11 brands in the catalog (MTF, Cosset, Maria Nasir, Dr. Haris, Sobia Nazir, Jindjan, Saima Collection, Urge, Mirakk, Khalid Rashid Fabrics and Royal Garments) plus D.M Collection, which has a scraper but is not in the current snapshot. Most read the store's Shopify product JSON, and all use Cheerio to parse HTML.
- **Shared scraper utilities:** request timeouts, absolute URLs, image de-duplication, HTML sanitising and stable product IDs.
- **Background jobs with BullMQ and Redis:** a scrape job per brand, a separate worker process, retries with exponential backoff, and a scheduler that re-scrapes on a cron pattern (every 12 hours by default).
- **Scrape run history** stored in SQLite, so every manual or scheduled run is recorded with its status.
- **JSON API** built on TanStack Start server routes:
  - `GET /api/brands`, `GET /api/brands/$brandId/products`, `GET /api/products/$productId`
  - `POST /api/jobs/scrape/brand/$brandId` to queue a scrape
  - `GET /api/jobs/scrape-runs` and `GET /api/jobs/schedulers` to inspect jobs
- **Health page** (`/backend-health`) that reports database and queue status.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | TanStack Start, TanStack Router (file-based routes), React 19, TypeScript |
| Styling | Tailwind CSS v4, Lucide icons |
| Data | SQLite (better-sqlite3, WAL mode), JSON catalog snapshot |
| Scraping | Cheerio, native `fetch` |
| Jobs | BullMQ on Redis |
| Build and hosting | Vite 7, Netlify (TanStack Start adapter) |
| Testing and quality | Vitest, Testing Library, ESLint, Prettier |

## How it works

```
Brand websites ──> scrapers (Cheerio / Shopify JSON) ──> BullMQ jobs ──> SQLite (brands, products, scrape_runs)
                                                                             │
                                                         export-catalog-snapshot.ts
                                                                             │
                                                                             v
                                                              data/catalog.snapshot.json
                                                                             │
Storefront routes ──> catalogApi ──> SQLite in development, JSON snapshot on Netlify
```

- `src/server/api/catalogApi.ts` is the single entry point for brand and product data. When it runs on Netlify it reads the bundled snapshot. Locally it reads SQLite through the repositories in `src/server/db/repositories/`.
- `netlify.toml` bundles both `data/folklane.sqlite` and `data/catalog.snapshot.json` with the server functions.

## Project structure

```
src/
  routes/               Pages (home, about, category, brand, item, cart, checkout, backend-health)
    api/                JSON API routes for brands, products and scrape jobs
  components/           Header, hero, sliders, cards, product detail, image helpers
  context/CartContext   Cart state saved to localStorage
  data/catalog.ts       Category definitions, local fallback data and price formatting
  server/
    api/                catalogApi (data access) and health checks
    db/                 SQLite client, schema, seed and repositories
    scrapers/           Base utilities, one scraper per brand and the run orchestrator
    queue/              Redis connection, queues, job definitions, worker and scheduler
scripts/                Snapshot export and catalog clean-up scripts
data/                   SQLite database and catalog snapshot
```

## Running it locally

Requirements: Node.js 22 and pnpm. Redis is only needed to run scrape jobs.

```bash
pnpm install
pnpm dev                    # http://localhost:3000
```

To scrape brands in the background, start Redis and run the worker in a second terminal:

```bash
pnpm worker:scrape
```

After a scrape, refresh the production snapshot:

```bash
pnpm db:export-snapshot
```

### Environment variables

All optional, with sensible defaults in `src/server/config/env.ts`:

`SQLITE_FILE`, `REDIS_URL`, `SCRAPE_MAX_PRODUCTS`, `SCRAPE_MAX_PAGES`, `SCRAPE_SCHEDULE_PATTERN`, `USD_TO_PKR_RATE`

### Scripts

| Script | What it does |
| --- | --- |
| `pnpm dev` | Start the dev server on port 3000 |
| `pnpm build` | Production build with Vite |
| `pnpm preview` | Preview the production build |
| `pnpm worker:scrape` | Run the BullMQ scrape worker |
| `pnpm db:export-snapshot` | Export SQLite data to `data/catalog.snapshot.json` |
| `pnpm test` | Run Vitest |
| `pnpm lint` | Run ESLint |
| `pnpm format` | Run Prettier |
| `pnpm check` | Format and auto-fix lint issues |

## Author

Built by [Syed Junaid Jaffery](https://github.com/Junaid7200).
