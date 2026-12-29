---
id: ticket-02-product-price-tracer
title: "02 — Tracer bullet: product price watch"
type: Architecture
status: active
valid_from: 2026-12-05
artifact: ticket
scope:
  system: web-tasks-automator
  env: production
relations:
  - type: supported_by
    target: ../../specs/classroom-price-watch.md
  - type: depends_on
    target: ./01-source-types-prefactor.md
tags:
  - ticket
  - classroom-price-watch
---

# 02 — Tracer bullet: product price watch

**What to build:** The first complete path through the new collector. The Owner adds a `product_page` Source with a URL, a label and a target price, runs `collect`, and gets a `price.target_reached` Event when the price is at or below the target. `events pending` prints it as JSON and `events ack <id>` marks it delivered.

Along the way this ticket creates the pieces every later ticket uses: the Collect run (it runs only the Sources that are due, honoring `check_every`; `--source` and `--force` override that), the SQLite Store with forward-only migrations and a single-run lock, the Event contract with stable ids and `schema_version`, and money stored as integer cents plus currency. The product page is fetched over plain HTTP and read from JSON-LD `Product`/`Offer`, then meta tags, then `fallback_selectors`.

**Blocked by:** `./01-source-types-prefactor.md`

**Allowed paths:** `login_automator.py`, `src/`, `tests/`, `it/`, `config/sites.example.json`, `requirements.txt`

**Status:** ready-for-agent

- [ ] `collect` on a due `product_page` Source stores an Observation with price (cents), currency, availability and time, and prints one JSON line per Source with its status and new Event ids.
- [ ] A Source that is not due is skipped, unless `--force` is passed or `--source` names it.
- [ ] Price is read from JSON-LD first, then meta tags, then `fallback_selectors`. Each order is covered by an HTML fixture test.
- [ ] A price at or below `target_price` creates one `price.target_reached` Event; a second run at the same price creates no new Event (the stable id stops duplicates).
- [ ] `events pending` prints unacknowledged Events oldest first with the full Event shape and `schema_version`; `events ack` removes them from pending and is idempotent.
- [ ] A second `collect` started while one is running exits with status 0 and an "already running" message, and does not write.
- [ ] The Store is created and migrated on first use, and opening it again does not re-run migrations.
- [ ] Tests use the Collect run seam: a real SQLite file in a temp dir, a fake clock and a fake page fetcher.
- [ ] An integration test reads a real `books.toscrape.com` product page through `fallback_selectors`.

## Verification Evidence

_Not started._
