# 0002 — Official API before scraping, decided by measurement

**Status:** accepted
**Date:** 2026-09-22

## Context

The system needs product data — title, list price, current price, instalments, image — from three Brazilian marketplaces: Mercado Livre, Magalu and Amazon.

The obvious first instinct is to scrape. It needs no credentials, no approval process and no per-store integration work. The question was whether it still works.

Rather than assume, the three stores were probed on the same day with two different clients: a real headless Chromium and plain `curl`.

## What the measurement showed

| Store | Scraping | Path that works |
| --- | --- | --- |
| Magalu | 403 from both clients | none known — no public API |
| Amazon | bot verification page | PA-API |
| Mercado Livre | redirects to account verification | API with OAuth token |

Scraping a large marketplace does not work any more. Not "works unreliably" — it does not return the page at all, to either client.

## Decision

The harvest module tries paths in a fixed order:

1. **Authenticated official API** — first choice wherever one exists
2. **Panel with a stored session** — where the store exposes data to a logged-in account
3. **Scraping** — last, and only where nothing above is available

Playwright sits at level 2, for pages that need JavaScript to render. It is explicitly *not* a tool for defeating bot detection. Conflating those two things is how a scraper ends up working on a developer's laptop and failing in production.

## Consequences

**Cost.** Each store needs its own credential path: an OAuth app for Mercado Livre, PA-API approval for Amazon. That is setup work and an approval dependency before any data flows.

**Magalu has no good answer.** With no public API and scraping blocked, Magalu is handled by whatever the panel session allows. It is the weakest of the three and is known to be so.

**The measurement expires.** This decision rests on what was true on 2026-09-22. Marketplace defences change. The probe script (`sondar-ml.sh`) exists so the measurement can be repeated rather than re-argued, and the result is dated for exactly that reason.

## Why it was worth writing down

The alternative — building a scraper first and discovering the 403s in production — costs a week and produces a system whose failure mode is silent empty data. Half a day of probing turned an assumption into a table.
