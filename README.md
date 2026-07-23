# Arogga Medicine Catalog — A Scraping-to-BI Data Pipeline

I built this project to answer a question I kept running into while prepping
for a Business Intelligence Analyst role: it's easy to *analyze* a clean CSV
someone hands you, but the real job usually starts before that — finding data
that doesn't exist as a dataset yet, and turning it into something trustworthy
enough to build a dashboard on. So I picked a real, messy, publicly-visible
site — [Arogga](https://www.arogga.com), a Bangladeshi online pharmacy with
50,000+ products — and tried to do the whole thing myself, start to finish.

This isn't a polished "look what I built" writeup. I've kept the bugs I hit
and how I fixed them in here on purpose, because that's honestly the part
I learned the most from.

---

## Why Arogga

I wanted a domain close to the industry I'm applying to (logistics/e-commerce,
Pathao), with data that's genuinely business-relevant — pricing, stock,
competition between brands — rather than a toy dataset. Medicine e-commerce
turned out to be a great fit: every product has a brand *and* a generic *and*
a manufacturer, stock runs out constantly, and there's a real "which brand
wins when three companies sell the same drug" competitive story sitting right
there in the data.

---

## The Pipeline, End to End

```
┌─────────────────┐    ┌──────────────────┐    ┌───────────────────┐
│  1. Discovery     │ →  │  2. Extraction     │ →  │  3. Validation       │
│  sitemap.xml       │    │  requests + XPath  │    │  PK/FK/grain checks │
│  → product URLs    │    │  → raw JSON/JSONL  │    │  → clean records     │
└─────────────────┘    └──────────────────┘    └───────────────────┘
                                                              │
┌─────────────────┐    ┌──────────────────┐                │
│  5. Analysis       │ ←  │  4. Load           │ ←──────────────┘
│  SQL / BI queries  │    │  PostgreSQL         │
│  on star schema     │    │  star schema        │
└─────────────────┘    └──────────────────┘
```

---

## Tech Stack (and why I picked each piece)

| Layer | Tool | Why I chose it |
|---|---|---|
| HTTP | `requests` | Arogga's product pages are server-rendered (Next.js SSR) — I checked, and the full product data is already in the raw HTML, so I didn't need Selenium/Playwright at all |
| Parsing | `lxml` (XPath) | More precise than CSS selectors once I was digging into specific nested elements |
| Raw storage | JSONL files | Cheap, append-only, and lets me re-run the parsing logic later without re-hitting the site |
| Warehouse | PostgreSQL | I wanted real foreign keys and constraints, not just a pile of CSVs, because the whole point was practicing proper data modeling |
| Loading | `pandas` + SQLAlchemy | `to_sql` for bulk loads, raw `text()` for DDL and validation queries |

---

## Phase 1 — Finding Every Product Without Guessing

My first instinct was to crawl the category tree by hand, but I found
something better: Arogga's own **sitemap index** at `/sitemap.xml`. It splits
into:

- `sitemap/0.xml` — the entire taxonomy in one file: every brand, generic,
  and category URL. This alone let me fully populate `dim_brand` and
  `dim_generic` before I'd scraped a single product page.
- `sitemap/1.xml` through `19.xml` — every product page, each with a real,
  current `<lastmod>` timestamp.
- `sitemap/lab0.xml` — a separate lab-test product line, which I scoped out
  since I'm focused on medicines.

That `lastmod` timestamp turned out to matter a lot for how I'm thinking about
the future of this project (more on that below) — it means I don't have to
blindly re-scrape 50,000 pages every time I want fresh prices.

---

## Phase 2 — Extraction

Each product page gets fetched directly and parsed with targeted XPath into a
flat JSON record:

```json
{
  "source_url": "https://www.arogga.com/product/149/acerux-400-tablet-400mg",
  "product_id": 149,
  "product_name": "Acerux 400",
  "stock_status": "out_of_stock",
  "dosage_form": "Tablet",
  "strength": "400mg",
  "generic_id": 14,
  "generic_name": "Acyclovir",
  "pack_size": "10 Tablets (1 Strip)",
  "selling_price": 198.0,
  "mrp": 220.0,
  "discount_pct": 10.0,
  "view_count": 2412,
  "requires_prescription": true,
  "brand_id": 100025,
  "brand_name": "Opsonin Pharma Limited",
  "breadcrumb": ["Medicine", "Antimicrobial", "Anti-Viral", "..."],
  "alternative_product_ids": [4428, 4896, 17537, 209],
  "notify_available": false,
  "notify_request_count": null
}
```

A few decisions I made here, and the reasoning behind them:

- **I always write the raw JSON first**, before anything gets parsed into the
  relational schema. When I found a bug later (see below), I didn't have to
  re-scrape anything — I just re-ran the parser against data I already had.
- **The crawl is resumable.** It reads its own output file on startup, figures
  out what's already been scraped, and skips it. My internet actually did
  drop once mid-run, and I lost maybe thirty seconds of progress instead of
  starting over.
- **I kept it polite.** Randomized delays between requests, a real
  `User-Agent` identifying it as a research crawler, no aggressive
  concurrency. It's someone else's server.

---

## Phase 3 — Designing the Schema

```
                dim_date
                    │
dim_category ─┐     │
dim_generic ──┼── dim_product ── fact_product_snapshot
dim_brand ────┘     │
                     │
        bridge_alternative_brands
```

| Table | Grain | Why it looks the way it does |
|---|---|---|
| `dim_category` | one row per category | self-referencing `parent_category_id` — categories on Arogga nest up to 4 levels deep |
| `dim_generic` | one row per active ingredient | the real unit of medical substitutability, not the brand |
| `dim_brand` | one row per commercial brand | kept `manufacturer_name` separate from `brand_name`, since one company can sell several brands |
| `dim_product` | one row per sellable item | links brand + generic + category together |
| `dim_date` | one row per calendar day | so week/month rollups don't need date math in every query |
| `fact_product_snapshot` | one row per (product, scrape date) | price, stock, views, ratings, and a demand signal I almost missed — see below |
| `bridge_alternative_brands` | many-to-many | Arogga curates this list themselves; I used their curation instead of guessing at substitutes |

One thing I'm genuinely glad I caught: most out-of-stock products show a
**"Notify Me When Available"** button instead of "Add to Cart." I almost
didn't model this at all — it's easy to only capture what's on the happy
path. But this is actually the strongest demand signal on the whole site: a
page view is idle curiosity, but a notify request is someone who wanted to
buy something they currently can't. I added `notify_available` and
`notify_request_count` to the fact table once I noticed it.

---

## Phase 4 — Validating What I Actually Loaded

I didn't just eyeball the data after loading it. I ran real checks:

- primary key uniqueness across every table
- every foreign key actually resolves to something that exists
- no duplicate `(product_id, date_id)` pairs in the fact table
- field lengths staying inside sane bounds

### The bug that taught me the most

208 rows failed to load with:
```
StringDataRightTruncation: value too long for type character varying(100)
```
I dug in and found the culprit: my `pack_size` XPath (matching on the words
"Strip"/"Bottle"/"Tube") was occasionally grabbing a huge chunk of unrelated
page text instead of the small "10 Tablets (1 Strip)" label, because that
text happened to *contain* one of those words somewhere deep in a paragraph.
My first instinct was to just widen the column to `TEXT` and move on — but
that only hides the problem, it doesn't fix it. So I added a length guard to
my extraction helper: if a match comes back longer than what a real pack size
could plausibly be, I treat it as a mismatch and discard it instead of storing
garbage. Then I re-scraped just those 208 products instead of the whole
catalog again.

I'm including this in the README on purpose. The debugging process — reproduce
it, trace it to the actual root cause, fix it at the source instead of
papering over it — is honestly a bigger part of the job than writing the
scraper in the first place.

---

## Phase 5 — Loading

```python
load_order = [
    "dim_date", "dim_category", "dim_generic", "dim_brand",
    "dim_product", "fact_product_snapshot", "bridge_alternative_brands",
]
```

Dimensions load before facts so foreign keys resolve. `bridge_alternative_brands`
deliberately has no FK constraint — an alternative product can legitimately
point at an ID I haven't scraped yet (it might live in a different sitemap
file, or the product might have been discontinued) — so I check for orphaned
references with a query after loading instead of letting the constraint block
the load.

---

## What This Data Can Actually Answer

- Which generics have the most brand competition, and does more competition
  mean deeper discounts?
- Which out-of-stock products have the highest unmet demand — i.e. what
  should get restocked first?
- How much does price-per-unit really vary across brands of the same
  generic — is there a genuine "brand premium" in this market?
- Which categories have the worst stockout rates?

---

## How to Run It

1. `pip install requests lxml pandas sqlalchemy psycopg2-binary`
2. Set up PostgreSQL locally (or point `DATABASE_URL` at a hosted instance)
3. Run the notebook cells in order: sitemap discovery → scrape → raw JSONL →
   schema DDL → load → validation queries
4. Start with `limit=20` on the crawl loop before trusting it with the full run

---

## Where I'm Taking This Next

This is the current, working end of the project — not the finish line.
Here's what I'm planning next, roughly in order:

**1. SQL analysis on the warehouse I already built.**
The star schema exists specifically to make this easy — things like brand
fragmentation per generic, discount depth by category, and stockout rate by
manufacturer are all straightforward joins/aggregations against what's already
loaded. This is the immediate next step, not a someday one.

**2. A Power BI / Tableau dashboard on top of that SQL.**
Once the analysis queries are solid, I want a dashboard a non-technical
stakeholder could actually use — filterable by category/brand/manufacturer,
with the unmet-demand (notify) metric surfaced prominently, since that's the
most actionable number in the dataset.

**3. Moving the warehouse to Neon (managed Postgres).**
Right now everything runs against a local Postgres instance. Once I start
scheduling recurring scrapes instead of running things manually, I want the
data living somewhere durable and reachable outside my own machine — Neon
gives me that without having to manage a Postgres server myself.

**4. Scheduling recurring scrapes with Apache Airflow.**
This is the part I'm most excited about. Right now, a "snapshot" only happens
when I manually run the notebook. The real goal is a DAG that:
   - re-fetches the 20 sitemap files on a schedule (cheap — just 20 requests)
   - diffs `lastmod` against what's already stored, so it only re-scrapes
     products that actually changed instead of the whole catalog
   - appends a new row to `fact_product_snapshot` for anything that moved
   - flags meaningful changes — a price drop, a product going out of stock,
     a spike in notify requests — as things worth actually looking at

That turns this from "a one-time scrape I did once" into something closer to
an actual price/stock monitoring tool, which is a much better story to tell
in an interview than a single static dataset.

**Smaller things also on the list:**
- Model combination-generic drugs properly (a `bridge_product_generic` table
  for products with more than one active ingredient)
- Double-check whether the "delivery time" badge is ever actually
  product-specific, or if it's just static marketing copy I should stop
  treating as data
