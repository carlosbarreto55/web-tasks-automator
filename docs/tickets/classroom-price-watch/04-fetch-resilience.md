---
id: ticket-04-fetch-resilience
title: "04 — Fetch resilience and failure events"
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

# 04 — Fetch resilience and failure events

**What to build:** The Owner can trust that a broken or blocked Source is visible and never turns into a fake price. Before parsing, the fetch result is checked for blocking (HTTP 403 or 429, known CAPTCHA and bot-check markers, a tiny page with no product data) and recorded as `blocked`. Network errors are retried with backoff, reusing the existing split between client and network errors. Requests to the same shop domain are spaced out with a random delay and capped per run. After 3 failures in a row a `source.failing` Event is created, and `source.recovered` follows the first success after that. One failing Source never stops the others. `render: browser` fetches through the existing headless Chrome driver for pages that need it.

**Blocked by:** `./02-product-price-tracer.md`

**Allowed paths:** `src/`, `tests/`, `config/sites.example.json`

**Status:** ready-for-agent

- [ ] A bot-check fixture page is recorded as a failure with reason `blocked` and never creates a price Observation.
- [ ] Failures carry a reason: `blocked`, `timeout`, `not_found`, `parse_error` or `auth_required`.
- [ ] Network errors are retried with backoff; a run that succeeds on retry counts as a success.
- [ ] `source.failing` fires once when consecutive failures reach the threshold (default 3); `source.recovered` fires once on the next success.
- [ ] A failing Source does not stop the other Sources in the same Collect run, and the exit code is 1.
- [ ] Requests to the same domain are spaced by a random delay inside the configured range (tested with a fake clock or sleeper) and capped per run.
- [ ] `render: browser` uses the existing headless driver; `http` stays the default.
- [ ] All of the above is tested through the Collect run seam with a fake page fetcher.

## Verification Evidence

_Not started._
