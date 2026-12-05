---
id: ticket-01-source-types-prefactor
title: "01 — Prefactor: source types and subcommand CLI"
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
tags:
  - ticket
  - classroom-price-watch
---

# 01 — Prefactor: source types and subcommand CLI

**What to build:** Make the change easy before making the easy change. Every Source in the config gets an optional `type`; a config without it means `login_scrape`, so every existing config keeps working. Validation runs per source type: `credentials` and `selectors` are required only for `login_scrape`, and an unknown type is a clear config error. The CLI learns subcommands, while running it without a subcommand behaves exactly as today (same flags, same JSON lines on stdout, same exit codes).

This ticket adds no new feature for the Owner. It adds the first CLI contract tests, which pin today's default behavior so later tickets cannot break it.

**Blocked by:** None — can start immediately

**Allowed paths:** `login_automator.py`, `src/config/`, `tests/`, `config/sites.example.json`

**Status:** ready-for-agent

- [ ] A config with no `type` on any Source validates and runs exactly as before.
- [ ] `type: login_scrape` behaves the same as no `type`.
- [ ] An unknown `type` fails validation with the Source index and the allowed values.
- [ ] A Source of a non-login type is not rejected for missing `credentials` or `selectors` (the type can be a stub that the CLI reports as not implemented yet).
- [ ] The CLI accepts subcommands; with no subcommand, all existing flags and the stdout JSON shape are unchanged.
- [ ] CLI contract tests cover the default invocation: JSON lines on stdout, exit code 0 on success and 1 on any failure, the existing argument-validation errors.
- [ ] All existing unit tests in `tests/` still pass.

## Verification Evidence

_Not started._
