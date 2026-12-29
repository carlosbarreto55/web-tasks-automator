---
id: ticket-07-deadline-reminders
title: "07 — Deadline reminders"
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
    target: ./06-classroom-coverage.md
tags:
  - ticket
  - classroom-price-watch
---

# 07 — Deadline reminders

**What to build:** The Owner gets a reminder 48 hours and 6 hours before each due date, shown in the configured time zone (default America/Sao_Paulo), and each reminder says whether the assignment was already turned in. Reminders are computed from the Store on every Collect run, so they fire even when Classroom returns nothing new. Each threshold fires once. The 6-hour reminder is urgent. Assignments without a due date get no reminders.

**Blocked by:** `./06-classroom-coverage.md`

**Allowed paths:** `src/`, `tests/`, `config/sites.example.json`

**Status:** ready-for-agent

- [ ] An assignment due in under 48 hours creates one `assignment.due_soon` Event for the 48h threshold, and one more under 6 hours.
- [ ] The 6-hour reminder has urgency `urgent`; the 48-hour one is `normal`.
- [ ] Each reminder includes `due_at` in the configured time zone and `turned_in`.
- [ ] A due date moved later re-arms reminders for the new date; a due date moved earlier does not create duplicates for thresholds already passed.
- [ ] Assignments without a due date never create reminders.
- [ ] Thresholds come from `alert_rules` with defaults 48h and 6h.
- [ ] Tested through the Collect run seam with a fake clock, including a due time near midnight in America/Sao_Paulo.

## Verification Evidence

_Not started._
