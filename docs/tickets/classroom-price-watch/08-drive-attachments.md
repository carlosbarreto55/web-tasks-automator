---
id: ticket-08-drive-attachments
title: "08 — Drive attachments"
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

# 08 — Drive attachments

**What to build:** The Owner receives the actual files. For every Drive material on a new or updated assignment, announcement or course material, the collector reads the file metadata first. When the teacher blocked downloads (`canDownload` false) it creates `attachment.blocked` with the link. Otherwise it downloads binary files, exports Google Docs, Slides and Sheets to PDF, skips files over `max_size_mb`, and never downloads the same Drive file version twice. Text is extracted from each PDF into a sidecar file; when there is none, the file note says "no text found (scanned PDF?)". The Event's `files` list carries the paths. The real Drive client sits behind a Drive gateway port.

**Blocked by:** `./05-classroom-tracer.md`

**Allowed paths:** `src/`, `tests/`, `config/sites.example.json`, `requirements.txt`

**Status:** ready-for-agent

- [ ] A downloadable PDF is saved under `files_dir`, grouped by course, with a sanitized name, and listed in the Event's `files`.
- [ ] A Google Doc, Slides or Sheets file is exported to PDF when `export_google_docs_as_pdf` is on.
- [ ] A file with `canDownload` false is not downloaded and creates `attachment.blocked` with the link.
- [ ] A file over `max_size_mb` is not downloaded and is listed with a note and its link.
- [ ] The same Drive file id and modified time is never downloaded twice; a changed file is downloaded again.
- [ ] Text is extracted to a sidecar file and its path is in `text_path`; a PDF without text gets `text_path: null` and the scanned-PDF note.
- [ ] Links, YouTube videos and Forms appear in the Event as links, with no download.
- [ ] Tested through the Collect run seam with a fake Drive gateway and small PDF fixtures.

## Verification Evidence

_Not started._
