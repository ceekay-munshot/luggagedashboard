# Luggage Discount & Price Intelligence — India

Live discount **and selling-price** intelligence for the Indian luggage market —
**6 company groups · 10 brands · live Amazon.in & Flipkart scraping.**

Brands tracked: VIP, Skybags, Carlton, Aristocrat (VIP Group) · Safari (Safari
Industries) · Samsonite, American Tourister (Samsonite Group) · HRX · Uppercase ·
Nasher Miles.

---

## What it does

Open the dashboard and click **▶ Fetch Live Data**. It reads current Amazon.in and
Flipkart listing pages for each brand, extracts MRP + selling price for every
product, and builds:

- **Main dashboard** — avg discount by company/brand, distribution, price-tier heatmap,
  company "strategy" cards, investor-style executive summary.
- **💰 Price Tracker** — average selling price by company and brand, top products with
  their current prices, and an average-price-over-time chart that builds up from each
  refresh.
- **📊 Margin Intelligence** — live discounts vs. each company's reported gross margins,
  with a plain-English signal (Marketing Tactic / Liquidation / Premium Hold, etc.).
- **📈 Trend History** — discount trend across refresh sessions (shared across viewers).
- **Export Excel** — every view as a multi-sheet `.xlsx`.

On load, the dashboard **shows the last saved result immediately** (with a banner) so
you don't have to re-scrape just to see the latest numbers — click Refresh for live data.

---

## How it's built (architecture)

| Piece | File | Role |
|---|---|---|
| Front-end (single page) | `index.html` | All UI + charts. For a manual refresh, asks the Worker's `/api/scrape` for each Amazon/Flipkart listing page and computes stats in the browser. **Holds no API key.** |
| API / hosting / daily cron | `worker.js` | Cloudflare Worker. Serves the static site, provides `/api/history`, `/api/scrape` (Firecrawl proxy — adds the key server-side, only for the tracked listing pages), `/api/status` (key health check), and runs a **daily scheduled scrape** so price history builds automatically. |
| Shared history store | Cloudflare **KV** (`LUGGAGE_HISTORY_KV`) | `history` = slim per-day snapshots (aggregates only, so a year fits); `current` = latest full snapshot (per-product detail). Shared across all viewers. |
| Config | `wrangler.jsonc` | Worker + static-assets + KV binding + daily cron (`triggers.crons`). |

Scraping engine: **Firecrawl API v2** (`api.firecrawl.dev/v2`). Firecrawl's v1 API was
shut down on 10 Dec 2026 (it answers HTTP 410). Pages are accepted from Firecrawl's cache
only if under 1 hour old (`maxAge`), and flaky pages (Amazon often returns HTTP 500) are
retried up to 3 times server-side. Amazon and Flipkart use different
page layouts, so `index.html` has a dedicated extractor for each:
- **Amazon** — anchors on the price block (`₹selling … M.R.P: ₹mrp`), takes the product
  name from the URL slug, matches the brand as a whole word, de-dupes by ASIN.
- **Flipkart** — anchors on the product-name link and reads the nearby price block.

Discount % = (MRP − Selling) ÷ MRP × 100 — pure arithmetic from real page data.

---

## Local development

```bash
npm install
npm run dev        # wrangler dev — local preview at http://localhost:8787
npm run deploy     # wrangler deploy — push to Cloudflare
```

The Firecrawl API key lives **only** in a Worker secret (see below) — both the manual
"Refresh Live Data" button and the daily cron use it. Never put the key in `index.html`:
this repo and the page source are public, and an exposed key gets abused or revoked.
For local `wrangler dev`, put `FIRECRAWL_API_KEY=...` in a `.dev.vars` file (git-ignored).

---

## Firecrawl key (required for live data)

Live prices come from Firecrawl. The key is stored as a **Worker secret** — one key
serves both the manual refresh and the daily cron:

```bash
npx wrangler secret put FIRECRAWL_API_KEY
# paste the Firecrawl key when prompted
```

(Or Cloudflare dashboard → Workers & Pages → `luggagedashboard` → Settings →
Variables and Secrets → add a **Secret** named `FIRECRAWL_API_KEY`.) Secrets take effect
immediately — no redeploy needed. The older name `FIRECRAWL_KEY` is still read, but only
when `FIRECRAWL_API_KEY` is not set, so setting `FIRECRAWL_API_KEY` always replaces it. If an
old `FIRECRAWL_KEY` secret exists, you can delete it to avoid confusion.

**Check it works:** open `https://<your-worker-url>/api/status`. You should see
`"keyValid": true`, `"keySecretName": "FIRECRAWL_API_KEY"` and the remaining credits. If it says `keyValid: false`, the key was
revoked or mistyped — create a new one at firecrawl.dev and replace the secret.

If the key is missing or invalid, the dashboard now says so in plain English, stops
immediately (instead of retrying all 10 brands), and keeps showing the last saved data.

---

## Daily automatic price capture (one-time setup)

The Worker runs a scheduled scrape every day at **02:30 UTC (08:00 IST)** — set in
`wrangler.jsonc` under `triggers.crons`. It scrapes all 10 brands server-side and appends
a snapshot to the shared history, so the price/discount trend builds on its own with
nobody clicking "Refresh".

It uses the same `FIRECRAWL_API_KEY` Worker secret as above. Without a working key the
daily cron skips (and stops early on a revoked key) and the rest of the dashboard works normally.

- **Kick off the first capture now** (instead of waiting for tomorrow): `POST /api/capture`
  on the live site — e.g. `curl -X POST https://<your-worker-url>/api/capture`.
- **Credits:** each daily run uses ~20 Firecrawl credits (10 brands × 2 pages), ≈600/month.
  Make sure the Firecrawl plan covers it.
- **Change the time / frequency:** edit `triggers.crons` in `wrangler.jsonc` (standard cron,
  UTC) and redeploy.

---

## One-time setup: auto-deploy on every GitHub push

Connect the repo once and every push to the default branch redeploys automatically —
no manual `wrangler deploy` ever again.

1. Push this repo to GitHub.
2. In the **Cloudflare dashboard** → **Workers & Pages** → **Create** →
   **Workers** → **Connect to Git**.
3. Pick this GitHub repository and the branch to deploy (usually `main`).
4. Build command: `npm run deploy` · Deploy command: (leave default / none) ·
   Root directory: `/`.
5. Save. Cloudflare now builds and deploys on every push to that branch.

> One-time KV step (only if the history store isn't created yet):
> `npx wrangler kv namespace create LUGGAGE_HISTORY_KV` and put the returned id in
> `wrangler.jsonc`. The id already present in this repo is wired up; keep it unless you
> re-create the namespace.

---

## Updating the margin data

Margin figures (gross margin, EBITDA, quarterly trend, source) are seeded in
`index.html` (`MARGIN_SEED`) and stored per-browser in `localStorage`
(`ldi_margin_data`). Update them live via the **✏️** icon on each card in the
Margin Intelligence tab — changes save instantly. Bump `MARGIN_SEED_VERSION` in
`index.html` when you change the built-in seed so existing users pick up the new figures.

---

## Known limitations

- **Price history is not retroactive.** The tool reads *live* prices, so the
  average-price-over-time chart only has data from when capture started — there is no
  backfilled history from before that. Going forward, the **daily cron builds it
  automatically** (see above). A true pre-existing last-1-year history would need a
  historical price-data source (e.g. Keepa for Amazon); not currently integrated.
- **Firecrawl key history.** Until Dec 2026 a key was embedded in `index.html`; since
  this repo is public it was exposed and got revoked ("HTTP 401 Invalid token"). That
  old key is dead. Manual refresh now goes through the Worker's `/api/scrape`, so no
  key ever needs to be in the page again.
- **Manual refresh is sequential** (10 brands × 2 pages) and takes a few minutes; the
  daily cron does the same server-side. Each full scrape spends ~20 Firecrawl credits.
- Page-layout changes on Amazon/Flipkart can require the extractor to be updated.
