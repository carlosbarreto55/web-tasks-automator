---
id: ticket-10-vps-deployment
title: "10 — VPS deployment"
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

# 10 — VPS deployment

**What to build:** The collector runs on the Owner's Hostinger VPS without the Mac. A dedicated Linux user owns the config, token, Store and files with modes 600 and 700. A systemd timer starts `collect` every 15 minutes, and each Source's `check_every` decides whether it actually runs. Secrets come from an env file only that user can read. Old Observations and downloaded files are pruned after their retention periods so the small disk, shared with PaperReaderApi, does not fill up. A deployment guide explains install, update and rollback.

**Blocked by:** `./02-product-price-tracer.md`

**Allowed paths:** `deploy/`, `docs/`, `src/`, `tests/`, `README.md`

**Status:** ready-for-agent

- [ ] A deployment guide covers creating the collector user, installing dependencies, the env file, permissions, the systemd service and timer, updating and rolling back.
- [ ] The systemd timer runs `collect` every 15 minutes, and a failed run does not stop the next one.
- [ ] Config, token, Store and files are readable only by the collector user.
- [ ] Observations older than `retention_days` (default 180) and downloaded files older than their configured period are pruned during a Collect run.
- [ ] Retention pruning is tested through the Collect run seam with a fake clock.
- [ ] A manual run on the VPS is recorded in the ticket's Verification Evidence: timer active, one Collect run logged, permissions checked.

## Verification Evidence

_Not started._
