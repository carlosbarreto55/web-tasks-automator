---
id: ticket-06-classroom-coverage
title: "06 — Classroom coverage"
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
    target: ./05-classroom-tracer.md
tags:
  - ticket
  - classroom-price-watch
---

# 06 — Classroom coverage

**What to build:** Everything else the Owner wants to know from Classroom. New announcements and new course materials create Events. An assignment whose title, description, due date or materials change after it was first seen creates `assignment.updated`, using a stored fingerprint. The Owner's own submission state is tracked per assignment, and a returned grade creates `assignment.graded`.

**Blocked by:** `./05-classroom-tracer.md`

**Allowed paths:** `src/`, `tests/`

**Status:** ready-for-agent

- [ ] `announcement.new` fires once per new announcement in a watched course, with the text and link.
- [ ] `material.new` fires once per new course material post, listing its links, videos, forms and Drive files.
- [ ] `assignment.updated` fires when title, description, due date or materials change, and says which fields changed; an unchanged re-read creates nothing.
- [ ] The Owner's submission state (for example new, turned in, returned) is stored per assignment.
- [ ] `assignment.graded` fires once when a submission is returned with a grade, with the grade in `data`.
- [ ] The first run on a Source records the current state without creating Events.
- [ ] Tested through the Collect run seam with a fake Classroom gateway.

## Verification Evidence

_Not started._
