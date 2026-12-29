---
id: ticket-05-classroom-tracer
title: "05 — Tracer bullet: Classroom auth and new assignments"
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
  - type: depends_on
    target: ./02-product-price-tracer.md
tags:
  - ticket
  - classroom-price-watch
---

# 05 — Tracer bullet: Classroom auth and new assignments

**What to build:** The first complete Classroom path. The Owner follows the setup guide (Google Cloud project, Classroom and Drive APIs, External consent screen published to production, Desktop OAuth client), runs `auth classroom` once on the Mac, copies the token file to the VPS, adds a `classroom` Source, and gets an `assignment.new` Event for each new assignment in the watched courses.

Only read-only scopes are requested. The token is refreshed automatically; a revoked or expired token makes the Source fail with reason `auth_required` and tells the Owner to run `auth classroom` again. The real Google client sits behind a Classroom gateway port, so tests use a fake.

**Blocked by:** `./01-source-types-prefactor.md`, `./02-product-price-tracer.md`

**Allowed paths:** `login_automator.py`, `src/`, `tests/`, `docs/`, `config/sites.example.json`, `requirements.txt`, `.gitignore`

**Status:** ready-for-agent

- [ ] `auth classroom --client-secret <file> --out <token file>` runs the installed-app OAuth flow in the browser and writes a token file that only the current user can read.
- [ ] Only read-only Classroom and Drive scopes are requested.
- [ ] A `classroom` Source watches all ACTIVE courses by default, or only the listed course names or ids.
- [ ] The first run on a new Source records existing assignments without creating Events for them (no backlog flood); later runs create one `assignment.new` per new assignment, with course, title, due date and link.
- [ ] A revoked or expired token makes the Source fail with reason `auth_required` and a message naming `auth classroom`.
- [ ] The OAuth client secret and token files are gitignored.
- [ ] A setup guide in the docs walks the Owner through the Google Cloud console steps, including publishing the app to avoid the 7-day token expiry in Testing mode (checked against current Google docs).
- [ ] Collect run tests use a fake Classroom gateway; a manual verification run against the Owner's account is recorded in the ticket's Verification Evidence.

## Verification Evidence

_Not started._
