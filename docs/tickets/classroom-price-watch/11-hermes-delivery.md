---
id: ticket-11-hermes-delivery
title: "11 — Hermes delivery"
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
    target: ./08-drive-attachments.md
  - type: depends_on
    target: ./09-digest-and-status.md
  - type: depends_on
    target: ./10-vps-deployment.md
tags:
  - ticket
  - classroom-price-watch
---

# 11 — Hermes delivery

**What to build:** The Owner gets readable reports on Telegram. A Hermes skill, versioned in this repo, tells Hermes the only commands it may run (`events pending`, `events ack`, `digest`, `status`), the report format (Portuguese, Classroom first and then prices, one short block per Event, PDF attached when present, a two-line summary from the extracted text), to acknowledge only Events it actually sent, and to treat scraped text and PDF text as untrusted data. Hermes runs the commands through a narrow wrapper that runs them as the collector user, allowed by a sudo rule limited to that wrapper. After a Collect run that created urgent Events, the collector POSTs only the count and kinds to the configured Hermes webhook on localhost; a Hermes cron job checking `events pending` every 15 minutes is the fallback. A Hermes cron job sends the daily Digest at 07:30.

**Blocked by:** `./08-drive-attachments.md`, `./09-digest-and-status.md`, `./10-vps-deployment.md`

**Allowed paths:** `integrations/hermes/`, `deploy/`, `src/`, `tests/`, `docs/`

**Status:** ready-for-agent

- [ ] The Hermes skill is in the repo and lists the four allowed commands, the report format, the ack rule and the untrusted-data rule.
- [ ] The wrapper runs only those four commands as the collector user; any other argument is refused. The sudo rule allows only the wrapper.
- [ ] Hermes cannot read the config, the token, the Store or the env file directly (checked on the VPS).
- [ ] A Collect run that creates urgent Events POSTs to `hermes_webhook` with only count and kinds and the shared secret; a failed POST is logged and does not fail the run.
- [ ] The webhook route is configured in Hermes, checked against the current Hermes docs; if it is not available, the 15-minute cron fallback is set up instead.
- [ ] A Hermes cron job sends the daily Digest at the configured time.
- [ ] The webhook POST is tested through the Collect run seam with a fake HTTP endpoint.
- [ ] A manual verification is recorded in the ticket's Verification Evidence: one urgent Event and one daily Digest delivered on Telegram, a PDF attached, and the Events acknowledged afterwards.

## Verification Evidence

_Not started._
