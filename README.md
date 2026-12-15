# PreçoTop Generator — Architecture

Design notes and decision records for a production system that turns a marketplace product link into a published affiliate offer and delivers it to WhatsApp groups.

**The application code is private — this is a commercial product.** What is public here is the architecture and the reasoning behind it: the problems that shaped the system, the options considered, and what each choice cost.

Live: https://painel.precotopgo.com.br

---

## What the system does

An operator pastes a product URL. Seconds later the offer is affiliated, formatted, short-linked, and queued for delivery to WhatsApp groups under a schedule.

```
POST /api/offers { url }
   │
   ├─ SsrfGuard ......... http/https only, store allowlist, internal network blocked
   ├─ RedirectResolver .. follows amzn.to, a.co, meli.la, /sec/ — every hop
   │                      goes back through the guard
   ├─ MarketplaceResolver extracts ASIN / MLB / Magalu code, builds the canonical URL
   ├─ ProductExtractor .. Mercado Livre API, Magalu __NEXT_DATA__, Jsoup on Amazon
   ├─ PriceValidator .... an incoherent field is discarded, never published
   ├─ OfferNormalizer ... picks the best price (list / Pix / coupon)
   ├─ AffiliateLink ..... rule, session or signed API, depending on the store
   ├─ ShortCode ......... 6 characters, ambiguous 0 O 1 l I excluded
   └─ CopyService ....... hook + data + short link → the WhatsApp message
```

Dispatch runs on its own clock:

```
DispatchScheduler (every 60s)
   ├─ DispatchPolicy: window · interval · per-rule limit · global ceiling · active number
   ├─ takes the oldest QUEUED offer for that rule
   ├─ resolves the destination (network → groups)
   └─ per group: write post SENDING → send → SENT/FAILED → sleep 3–8s
```

## Stack

Java · Spring Boot · PostgreSQL · Redis · Docker Compose · Evolution API (WhatsApp) · Playwright · Jsoup

Multi-tenant: per-account schedulers, row level security with composite keys. Deployed across a VPS, Railway and Vercel.

## Decision records

Each record states the problem, the options weighed, the choice and what it cost.

| # | Decision |
| --- | --- |
| [0001](docs/adr/0001-java-spring-over-nestjs.md) | Java and Spring Boot instead of the planned NestJS stack |
| [0002](docs/adr/0002-official-api-before-scraping.md) | Official API first, scraping last — decided by measurement |
| [0003](docs/adr/0003-idempotent-dispatch.md) | Write the post before the external call, with a uniqueness constraint |
| [0004](docs/adr/0004-ssrf-guard-on-redirects.md) | Re-check every redirect hop against the SSRF guard |
| [0005](docs/adr/0005-visible-blocking-reasons.md) | A paused rule must say why it is paused |

## Why this repository exists

Most of what is interesting about a system is not visible in its features. It is in the failure that was anticipated, the shortcut that was rejected, and the measurement that settled an argument. Those live here.
