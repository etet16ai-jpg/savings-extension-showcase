# Zolit: a price-comparison Chrome extension, plus "Today's Numbers" data service

> **Showcase repository.** Screenshots and a technical walkthrough only. The source code is kept in a private repository.
> "Zolit" is a working name and may change before release.

![Zolit](docs/images/08-promo.png)

[עברית](README.he.md)

Zolit is a Manifest V3 Chrome extension that shows a similar, cheaper product while the user is on a product page. On Israeli online supermarket and pharmacy sites, it compares prices by barcode against the official Price Transparency files. A sibling service, the Civic Worker, publishes official economic indicators (exchange rates, interest, CPI, price-controlled goods) as JSON for a public "Today's Numbers" web page.

## Stack / Layers

| Layer | Technology | Role |
|---|---|---|
| Browser extension | Chrome Manifest V3, vanilla JavaScript, closed Shadow DOM | Reads product title, price and barcode (read-only) and shows a small card |
| Proxy Worker | Cloudflare Workers (free plan) | Signs affiliate API requests server-side and serves barcode price lookups. The API secret never reaches the browser |
| Price index | Node.js indexer, nightly cron, Workers KV | Streams and parses the chains' gzip XML price files into a compact sharded index |
| Civic Worker | Cloudflare Workers + Cache API | Aggregates official data sources, caches them and falls back to the last good value marked `stale` |
| Tests | `node:test`, headless Chrome | Unit tests, DOM tests on saved page fixtures, rendered screenshots |

## Features

**Extension**
- Detects product pages on Amazon, eBay and AliExpress, and shows a similar, cheaper product from an affiliate partner store.
- Affiliate link is created **only after the user clicks**. No link injection, no link replacement, no page modification.
- Mandatory, visible disclosure ("Affiliate link" with an explanation button) on every affiliate offer.
- Israeli supermarket and pharmacy pages: barcode lookup against the official Price Transparency files of 5 chains. Information only, no affiliate link, with the date of the price file.
- User control: one-click off, "label only" mode, and a closed card stays closed on that page.
- Handles single-page navigation, where a product opens without a page load.

**Civic Worker ("Today's Numbers")**
- Exchange rates with a 30-day series, Bank of Israel rate and prime, CPI, price-controlled basic goods, mortgage rates, and crypto prices (marked as volatile and not advice).
- `changes[]` feed of plain-language sentences for a news ticker, for example a change in a regulated maximum price.
- Every value carries its source name, link and update date. A failed source returns the last cached value with `stale: true`, and never an invented value.
- CORS limited to the site that displays the data.

## Walkthrough

> The card in screenshots 1–6 is rendered from the extension's real UI code on demo store pages, without any real site's branding. The partner store's name is hidden in these screenshots.

![Product card](docs/images/01-product-card.png)
*1. On a product page, a small card shows a similar product at a lower price and the saving.*

![Affiliate disclosure](docs/images/02-affiliate-disclosure.png)
*2. The (i) button explains the affiliate link: possible commission, same price for the user, similar but not necessarily identical product.*

![Supermarket barcode comparison](docs/images/03-supermarket-barcode.png)
*3. Israeli online supermarket: the barcode is matched against the official price files, and the lowest price at another chain is shown with the file date.*

![Source explanation](docs/images/04-supermarket-source.png)
*4. Where the price comes from: the Price Transparency law files. Prices vary by branch. No affiliate link.*

![Label mode](docs/images/05-label-mode.png)
*5. "Don't show automatically" mode: only a small label, and the card opens on click.*

![Settings](docs/images/06-settings.png)
*6. Settings popup: on/off, label-only mode, and the privacy policy.*

![Civic JSON](docs/images/07-civic-json.png)
*7. Civic Worker response (excerpt): a card with source, update date and `stale` flag.*

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    CS[Content script<br/>read-only extractor + Shadow DOM card]
    BG[Service worker]
  end
  CS -->|title, price or barcode| BG
  BG -->|search / link after click| PW[Proxy Worker]
  BG -->|barcode| PW
  PW -->|signed request| AFF[Affiliate API]
  PW --> KV[(Workers KV<br/>sharded price index)]
  IDX[Nightly indexer<br/>stream gzip XML, top items per chain] --> KV
  GOV[Price Transparency files<br/>published by the chains] --> IDX
  OFF[Official sources<br/>central bank, statistics bureau, open data] --> CW[Civic Worker<br/>Cache API, stale fallback]
  CW -->|civic.json, CORS to one site| PAGE["Today’s Numbers web page"]
```

Design notes:
- The extension holds no secrets. Request signing (HMAC-SHA256) happens in the Worker.
- The price index is built from the files the law requires chains to publish: gzip streaming and a lightweight XML parser keep memory low, and the result is split into 100 shards by barcode suffix so a lookup reads one small object.
- Leading zeros are normalized, because the same product can appear as UPC or EAN in different files.
- Everything runs on free tiers: Workers free plan, KV within its daily write limit, and a nightly cron run at low CPU and I/O priority.

## Privacy & Security

- No personal data, no browsing history, no accounts. The extension sends only the product title, price and currency, or the barcode on Israeli grocery sites.
- Minimal permissions: `storage`, plus host access for product images and the project's own Worker.
- Affiliate API keys exist only as Worker secrets. POST endpoints are restricted to the extension's own origin.
- Rate limiting per client at the Worker.
- The civic data shows official sources only, always with attribution and an update date.

## Links

- Chrome Web Store: coming soon
- "Today's Numbers" page: https://siteflys.com/hisachon/
- Contact: siteflys@gmail.com

Built with Claude Code, from planning and implementation to tests, screenshots and deployment scripts.

© SiteFlys. All rights reserved. See [LICENSE](LICENSE).
