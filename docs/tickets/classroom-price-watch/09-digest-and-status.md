---
id: ticket-09-digest-and-status
title: "09 — Digest and status"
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
    target: ./03-price-alert-rules.md
  - type: depends_on
    target: ./04-fetch-resilience.md
  - type: depends_on
    target: ./07-deadline-reminders.md
tags:
  - ticket
  - classroom-price-watch
---

# 09 — Digest and status

**What to build:** The Owner (and Hermes) can see the whole picture on demand. `digest --window <duration>` prints one JSON object with upcoming deadlines and their turned-in state, new Classroom items in the window, and for each watched product the current price, the change in the window, the 30-day lowest and the last check status. `status` prints each Source's last success, last failure, consecutive failures and next due time. Both commands only read the Store.

**Blocked by:** `./03-price-alert-rules.md`, `./04-fetch-resilience.md`, `./07-deadline-reminders.md`

**Allowed paths:** `login_automator.py`, `src/`, `tests/`

**Status:** ready-for-agent

- [ ] `digest --window 24h` prints a JSON object with `schema_version` and sections for deadlines, new Classroom items and products.
- [ ] Deadlines are sorted by due time, shown in the configured time zone, and include `turned_in`.
- [ ] Each product shows current price, change in the window, 30-day lowest and last check status (including `blocked`).
- [ ] `status` prints, per Source, last success, last failure with reason, consecutive failures and next due time.
- [ ] Neither command writes to the Store or creates Events.
- [ ] CLI contract tests run both commands against a prepared Store and check the JSON shape.

## Verification Evidence

_Not started._
