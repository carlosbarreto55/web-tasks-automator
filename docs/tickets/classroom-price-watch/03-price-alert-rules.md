---
id: ticket-03-price-alert-rules
title: "03 — Price alert rules"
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
    target: ./02-product-price-tracer.md
tags:
  - ticket
  - classroom-price-watch
---

# 03 — Price alert rules

**What to build:** The rest of the price Events, so the Owner hears about good deals even without a target. After each successful Observation the rules check: lowest price in the configured window (default 60 days), a drop of at least the configured percentage (default 10%) against the 30-day median, back in stock after being out of stock, and the listing being gone (404 or removed). Each condition alerts once and fires again only after it stopped being true and became true again.

**Blocked by:** `./02-product-price-tracer.md`

**Allowed paths:** `src/`, `tests/`, `config/sites.example.json`

**Status:** ready-for-agent

- [ ] `price.lowest_in_window` fires when a price is the lowest in the window, with `window_low` and the previous low in `data`.
- [ ] `price.drop` fires when the price is at least `drop_pct` below the 30-day median, with `drop_pct` and `previous_price` in `data`.
- [ ] `price.back_in_stock` fires on the first in-stock Observation after one or more out-of-stock ones.
- [ ] `product.gone` fires once when the page returns 404 or the product data says it is no longer listed.
- [ ] No rule fires twice for the same ongoing condition; `price.target_reached` re-arms only after the price went above the target and came back.
- [ ] No rule fires on the first Observation of a new Source, except `price.target_reached`.
- [ ] Thresholds and windows come from `alert_rules` with the defaults from the spec.
- [ ] All rules are tested through the Collect run seam with a fake clock that moves across days.

## Verification Evidence

_Not started._
