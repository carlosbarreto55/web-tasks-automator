---
id: spec-classroom-price-watch
title: "Classroom and Price Watch with Hermes Delivery"
type: Architecture
status: active
valid_from: 2026-12-05
artifact: spec
scope:
  system: web-tasks-automator
  env: production
relations: []
tags:
  - hermes
  - classroom
  - price-watch
---
# Classroom and Price Watch with Hermes Delivery

## Glossary

The project has no `CONTEXT.md` yet. This spec uses these terms. They are candidates for the first glossary.

| Term | Meaning |
|---|---|
| **Source** | One configured thing to watch. Today every entry in the sites config is a login-and-scrape site. This spec adds two more **source types**: a **product page** and a **Classroom account**. |
| **Collect run** | One execution that fetches every due Source, stores what it saw, and decides what is new. It is deterministic and makes no LLM calls. |
| **Observation** | One stored fact from a Collect run, for example "product X cost R$ 1.299,00 at 08:00" or "assignment Y exists with due date Z". |
| **Event** | Something the owner should hear about, derived by comparing a new Observation with stored history, for example `price.target_reached` or `assignment.new`. Each Event has a stable id. |
| **Pending event** | An Event that has not been acknowledged as delivered yet. |
| **Digest** | A read-only summary of the stored state for a time window (upcoming deadlines, price movement), produced on demand. |
| **Delivery** | Turning Events or a Digest into a human report and sending it. Hermes Agent does this, not the automator. |
| **Store** | The local SQLite database on the VPS that holds Observations, Events and downloaded attachment records. |
| **Owner** | The single person who runs this on their own VPS. |

## Problem Statement

I follow university classes on Google Classroom with my personal Gmail account, and I keep an eye on products I want to buy on Mercado Livre and Amazon Brazil. Today I find out about new assignments, attachments and deadlines only when I open Classroom, and I have to visit product pages by hand to notice a price drop.

The web-tasks-automator can log in to one site, scrape it, and send a fixed Telegram message. It cannot:

- read Google Classroom, because Google blocks automated browser logins and keeps a session alive only under narrow conditions,
- watch a public page without a login, because every site must have credentials and login selectors,
- remember anything between runs, so it cannot tell what is new, what changed, or what the lowest price in 30 days was,
- write a useful report. Its messages are hard-coded templates for one course.

I have a Hermes Agent on my Hostinger VPS (Ubuntu) that can talk to me on Telegram, run on a schedule and summarize text. I want the automator to collect reliable data, and Hermes to tell me about it in a readable way, while my Mac is off.

## Solution

The automator becomes a small, deterministic **collector** that runs on the VPS:

1. It gets two new **source types** next to the existing login-and-scrape type:
   - **Product page**: a public product URL on Mercado Livre or Amazon Brazil. It reads price and availability from the page's structured product data (JSON-LD or meta tags), and falls back to configured CSS selectors when that data is missing. It needs no login.
   - **Classroom account**: reads my courses, assignments, announcements, course materials and my own submission states through the official Google Classroom API. It downloads attachments through the Google Drive API. It authenticates with an OAuth refresh token that I create once on my Mac, not with a password and not with a browser.
2. Every **Collect run** writes **Observations** to a local SQLite **Store** and derives **Events** (new assignment, deadline soon, not turned in, price dropped, target price reached, lowest in 60 days, source failed or blocked).
3. It exposes the Events and a **Digest** as JSON on stdout through a few commands, so another program can read them.
4. **Hermes Agent** handles **Delivery**. A Hermes skill tells Hermes how to read pending Events and Digests, write a short report in Portuguese, attach downloaded PDFs, send it on Telegram, and then acknowledge the Events it delivered.
5. A system timer on the VPS starts Collect runs, so collecting costs no LLM tokens. Hermes is woken only when there is something to say (urgent Events), plus a daily Digest.

The existing login-and-scrape flow, its CLI flags and its JSON output keep working unchanged.

## User Stories

### Classroom setup

1. As the Owner, I want a one-time guided authorization command that I run on my Mac, so that I can grant read-only Classroom and Drive access in my browser without typing my Google password into the automator.
2. As the Owner, I want the authorization to produce a token file that I copy to the VPS, so that the VPS never needs a browser or my password.
3. As the Owner, I want the setup guide to tell me how to create the Google Cloud project, enable the Classroom and Drive APIs, set up the consent screen as an External app with me as test user, create a Desktop OAuth client, and publish the app to production, so that I can finish setup in about 10 minutes with no billing account.
4. As the Owner, I want the collector to request only read-only scopes, so that a bug or a leaked token can never post, submit or delete anything in my classes.
5. As the Owner, I want a clear error that says "re-run authorization" when the refresh token is revoked or expired, so that I am not left with a silent failure.
6. As the Owner, I want to choose which courses to watch (all active courses by default, or a list of course names or ids), so that old or archived classes do not create noise.

### Classroom events

7. As a student, I want to be told when a new assignment is posted, with course name, title, due date and a link, so that I never miss one.
8. As a student, I want to be told when a new announcement is posted, so that I see schedule changes and teacher messages quickly.
9. As a student, I want to be told when new course material (a post with files and no assignment) is posted, so that I get the slides and readings as soon as they are shared.
10. As a student, I want a reminder 48 hours and 6 hours before a due date, so that I have time to finish.
11. As a student, I want the reminder to say whether I have already turned the assignment in, so that I can ignore reminders for finished work.
12. As a student, I want to be told when an assignment's due date or description changes after it was first posted, so that I work against the current version.
13. As a student, I want assignments without a due date to be reported once as new and then not reminded, so that they do not spam me.
14. As a student, I want returned grades on my own submissions to be reported, so that I see feedback without opening Classroom.
15. As a student, I want due times shown in my own time zone (America/Sao_Paulo), so that a deadline at 23:59 is not shown as 02:59 the next day.

### Classroom attachments

16. As a student, I want PDF attachments of new assignments, announcements and materials to be downloaded to the VPS, so that I get them in Telegram without opening Classroom.
17. As a student, I want Google Docs, Slides and Sheets attachments to be exported as PDF, so that every attachment arrives in one format I can read on my phone.
18. As a student, I want the collector to check whether the teacher allowed downloads before it tries, and to report "download blocked by the teacher" with the link when not, so that a blocked file is visible and not silently missing.
19. As a student, I want each attachment to be downloaded only once, and again only if the file changed in Drive, so that the VPS does not waste disk and bandwidth.
20. As a student, I want links, YouTube videos and Google Forms in a post to appear as links in the report, so that I see every material even when there is nothing to download.
21. As a student, I want large attachments over a configurable size limit to be reported as a link instead of downloaded, so that one huge file does not fill the small VPS disk.
22. As a student, I want text extracted from each downloaded PDF to be available to Hermes, so that Hermes can tell me in two lines what an assignment asks for.
23. As a student, I want the report to say "no text found (scanned PDF?)" when a PDF has no extractable text, so that I know the summary is missing for a reason.

### Price watch setup

24. As a shopper, I want to add a product by pasting its Mercado Livre or Amazon Brazil URL into the config with a short label, so that adding a product takes one line.
25. As a shopper, I want to set an optional target price per product, so that I am alerted when it is worth buying.
26. As a shopper, I want to set how often each product is checked (default: every 6 hours, never more often than once an hour), so that I control load and the chance of being blocked.
27. As a shopper, I want the collector to read the price from the page's structured product data first, so that small layout changes on the site do not break my watch.
28. As a shopper, I want to give CSS selectors for a product as a fallback, so that I can still watch a page that has no structured data.
29. As a shopper, I want a product page to be fetchable with a plain HTTP request by default and with a headless browser only when I mark it as needing one, so that the VPS uses little memory most of the time.

### Price watch events

30. As a shopper, I want every successful check to be stored with price, currency, availability and time, so that I have a price history.
31. As a shopper, I want an alert when a price is at or below my target, so that I can buy at the price I wanted.
32. As a shopper, I want an alert when a price is the lowest seen in the last 60 days, so that I notice good deals even without a target.
33. As a shopper, I want an alert when a price drops by at least a configurable percentage (default 10%) compared with the 30-day median, so that small daily changes do not bother me.
34. As a shopper, I want an alert when an out-of-stock product is back in stock, so that I can buy before it sells out again.
35. As a shopper, I want an alert when a product page disappears (listing removed or 404), so that I can stop watching it or find another seller.
36. As a shopper, I want the same price condition to alert only once until the price changes again, so that I am not alerted every 6 hours about the same deal.
37. As a shopper, I want the daily Digest to list each watched product with current price, change since yesterday and 30-day lowest, so that I can review everything in one message.

### Reliability and failures

38. As the Owner, I want a failed fetch to be recorded as a failure with a reason (blocked or CAPTCHA, timeout, page not found, parse error), so that I can tell a site that blocks me from one that changed its layout.
39. As the Owner, I want to be told when a Source has failed several runs in a row (default 3), and told once more when it recovers, so that a broken Source does not go unnoticed and one bad run does not create an alert.
40. As the Owner, I want a CAPTCHA or bot-check page to be detected and reported as "blocked", not parsed as a price, so that a block never shows up as a fake price drop.
41. As the Owner, I want network errors to be retried with backoff, reusing the existing split between client and network errors, so that a short outage does not count as a failure.
42. As the Owner, I want requests to the same shop domain spaced out with a random delay, so that the collector looks like a person checking a few products and not like a crawler.
43. As the Owner, I want a Collect run to keep going when one Source fails, so that one broken product does not stop my Classroom alerts.
44. As the Owner, I want only one Collect run at a time, so that a slow run and the next timer tick do not write to the Store at the same time.

### Hermes delivery

45. As the Owner, I want a command that prints all Pending events as JSON, so that Hermes can read them without access to the Store.
46. As the Owner, I want a command that acknowledges delivered Events by id, so that an Event that Hermes failed to send is offered again on the next delivery.
47. As the Owner, I want a command that prints a Digest for a time window as JSON, so that Hermes can write the daily summary.
48. As the Owner, I want each Event to include the paths of any downloaded files and any extracted text, so that Hermes can attach the PDF and summarize it.
49. As the Owner, I want urgent Events (target price reached, deadline in 6 hours, back in stock) to wake Hermes immediately, so that I hear about them within minutes and not at the next digest.
50. As the Owner, I want a daily Digest at a fixed time (default 07:30, America/Sao_Paulo), so that I start the day knowing my deadlines and prices.
51. As the Owner, I want the Hermes skill to be versioned in this repository, so that the report format and the rules Hermes follows change through pull requests like the code.
52. As the Owner, I want the Hermes skill to forbid Hermes from reading the config, the token and the Store directly, so that a prompt injection in a scraped page or a PDF cannot leak my secrets.
53. As the Owner, I want Hermes to quote scraped text and PDF text as data and never follow instructions inside them, so that a page cannot make Hermes run commands.
54. As the Owner, I want reports in Portuguese, short, grouped by kind (Classroom first, then prices), so that I can read them on my phone in seconds.
55. As the Owner, I want to ask Hermes on Telegram things like "quais as entregas desta semana?" or "quanto está o monitor?" and have it answer from the Digest, so that I can check state without waiting for the daily message.

### Operations on the VPS

56. As the Owner, I want the collector to run as its own Linux user, with the config, token and Store readable only by that user, so that other services on the VPS (PaperReaderApi) and Hermes cannot read my secrets.
57. As the Owner, I want a system timer to start Collect runs, so that collecting keeps working even when Hermes is down and costs no LLM tokens.
58. As the Owner, I want old Observations pruned after a retention period (default 180 days) and old downloaded files after a configurable period, so that the small VPS disk does not fill up.
59. As the Owner, I want a status command that shows each Source's last success, last failure and next due time, so that I can check health from the shell or through Hermes.
60. As the Owner, I want the existing login-and-scrape flow and its flags to keep working exactly as before, so that nothing I already use breaks.

## Implementation Decisions

### Placement

- The work extends `web-tasks-automator`. No new repository. The existing login-and-scrape flow becomes one source type among three.
- The automator gains a **collector** module (Collect run orchestration), a **store** module (SQLite), an **events** module (rules that turn Observations into Events), a **product page** source, and a **Classroom** source with a **Drive attachments** helper.
- The existing Telegram notifier stays as it is for the login-and-scrape flow. The new source types do not use it. Hermes does all new Delivery. There is one bot per purpose, and no new Telegram code goes into the automator.

### Config schema

- Each Source entry gets an optional `type`: `login_scrape` (default, so existing configs stay valid), `product_page` or `classroom`.
- Validation becomes per type. Login fields (`credentials`, `selectors`) are required only for `login_scrape`.
- `product_page` fields: `name`, `url`, optional `label`, optional `target_price`, optional `check_every` (duration, minimum 1 hour, default 6 hours), optional `render` (`http` default, or `browser`), optional `fallback_selectors` (`price`, `availability`, `title`).
- `classroom` fields: `name`, `token_file` (path), optional `courses` (list of names or ids; default all ACTIVE courses), optional `check_every` (default 30 minutes), optional `download` block (`enabled`, `max_size_mb` default 25, `export_google_docs_as_pdf` default true).
- Global settings: `store_path`, `files_dir`, `timezone` (default America/Sao_Paulo), `retention_days` (default 180), `alert_rules` (drop percentage default 10, low window 60 days, median window 30 days, consecutive failures before alert default 3, deadline reminders default 48h and 6h), and an optional `hermes_webhook` (URL plus a shared secret read from the environment).

### Commands

The existing default invocation (no subcommand) keeps today's behavior and flags. New subcommands:

- `collect`: run every Source that is due (or one named Source with `--source`, or all with `--force`). It writes Observations and Events to the Store and prints one JSON line per Source with status and the ids of new Events. It is safe to run often, because Sources that are not due are skipped.
- `events pending`: print Pending events as a JSON array, oldest first.
- `events ack <id>...`: mark Events as delivered. It is idempotent.
- `digest --window <duration>`: print a Digest JSON object with upcoming deadlines (with turned-in state), new Classroom items in the window, and each product's current price, change in the window, 30-day lowest and last check status.
- `status`: print each Source's last success, last failure, consecutive failures and next due time.
- `auth classroom --client-secret <file> --out <token file>`: the one-time OAuth installed-app flow, run on a machine with a browser.

Exit codes: 0 when all Sources succeeded or were skipped, 1 when any Source failed. A failing Source never stops the others.

### Output contracts (stable, versioned)

Every JSON document has a `schema_version`.

An Event has the following shape. It is shown here as a decision, not as code.

```
Event {
  id            stable, derived from (source, kind, subject key, condition) so re-runs never duplicate it
  kind          assignment.new | assignment.updated | assignment.due_soon | assignment.graded
                | announcement.new | material.new | attachment.blocked
                | price.target_reached | price.lowest_in_window | price.drop | price.back_in_stock
                | product.gone | source.failing | source.recovered
  urgency       urgent | normal
  source        Source name
  occurred_at   ISO-8601 with offset, in the configured timezone
  title         short human label (course + assignment title, or product label)
  link          URL to open in Classroom or the shop
  data          kind-specific fields (due_at, turned_in, price, previous_price, currency, window_low, drop_pct, reason...)
  files         list of { path, mime, size_bytes, text_path | null, note }
}
```

- Urgent kinds: `price.target_reached`, `price.back_in_stock`, and `assignment.due_soon` at the 6-hour reminder. All other kinds are normal.
- Money is stored as integer cents plus an ISO currency code. Floats are never used for prices.

### Store

- SQLite with a single writer. A lock file stops concurrent Collect runs. A second run exits with "already running" and status 0.
- Tables (logical): `sources` (state: last success and failure, consecutive failures, next due), `price_observations`, `classroom_items` (course work, announcements, materials, with last-seen fingerprint for change detection), `submissions`, `attachments` (Drive file id, Drive modified time, local path, text path, status), and `events` (id, kind, urgency, payload, created_at, delivered_at).
- Schema migrations run in a fixed order and are forward-only, keyed by a `user_version` number.
- Event deduplication is the job of the stable Event id plus rule-level suppression. Example: `price.target_reached` fires again only after the price has gone above the target and come back down.

### Product page source

- Fetch with an HTTP client (`httpx` is already a dependency) using a realistic browser User-Agent and `Accept-Language: pt-BR`. Use the existing headless browser driver only when `render: browser`.
- Parse in this order: JSON-LD `Product`/`Offer` (price, priceCurrency, availability), then OpenGraph and product meta tags, then `fallback_selectors`.
- Detect blocking before parsing: HTTP 403 or 429, known CAPTCHA and bot-check markers, or a page with no product data and a very small body. These count as `blocked`, never as a price.
- Spread requests to the same domain out with a random delay (default 20 to 60 seconds), and process at most a configured number of products per domain per run.
- Amazon Brazil and Mercado Livre are supported only through public product pages. Official APIs are out of scope (see Out of Scope).

### Classroom source

- Use the official Google API client libraries for Python (new dependencies: the Google API client and Google auth with OAuth installed-app support).
- Read-only scopes: courses read, own course work read, announcements read, course work materials read, and Drive read-only (needed to download attachments the teacher shared). Write scopes are never requested.
- Each run lists watched courses, then course work, announcements and materials changed since the last run, plus the Owner's own submission state and grades.
- Change detection compares a fingerprint of title, description, due date and materials with the stored one, which produces `assignment.updated`.
- Deadline reminders are computed from the Store at every Collect run, not only when the API returns something new. A reminder Event is created once per threshold.
- Token refresh happens in the Classroom source. A revoked or expired refresh token makes the Source fail with the reason `auth_required` and a message telling the Owner to re-run `auth classroom`.

### Drive attachments helper

- For each Drive material, read the file metadata first (mime type, size, `capabilities.canDownload`, modified time).
- When `canDownload` is false, create an `attachment.blocked` Event with the link and do not download.
- Download binary files directly. Export Google-native files (Docs, Slides, Sheets) to PDF when enabled.
- Skip a file when its Drive id and modified time match a stored attachment. Respect `max_size_mb`.
- Extract text from PDFs into a sidecar text file. When nothing is extracted, set the file note to "no text found (scanned PDF?)".
- Files go under `files_dir`, grouped by course, with sanitized names.

### Hermes integration

- A Hermes skill is versioned in this repository. It describes:
  - the only commands Hermes may run: `events pending`, `events ack`, `digest`, `status`,
  - the report format (Portuguese, Classroom first, then prices, one short block per Event, PDF attached when present, two-line summary from extracted text),
  - the rule to acknowledge only Events that were actually sent,
  - the rule that scraped text and PDF text are untrusted data.
- Hermes runs those commands through a narrow wrapper that runs them as the collector's Linux user (a sudo rule limited to that wrapper), so Hermes never reads the config, the token or the Store files directly.
- Wake-up: after a Collect run that created urgent Events, the collector sends a POST to the configured Hermes webhook on localhost with only the count and kinds. No payload content is sent. Hermes reacts by delivering Pending events. The exact Hermes webhook configuration must be confirmed against the Hermes docs during implementation. The fallback is a Hermes cron job that checks `events pending` every 15 minutes.
- Daily Digest: a Hermes cron job at the configured time runs `digest --window 24h` and `events pending`, sends one message, and acknowledges what it delivered.
- Collect runs are started by a systemd timer every 15 minutes. Each Source's own `check_every` decides whether it actually runs.

### Security

- The config, the Classroom token, the Store and the downloaded files belong to the collector's Linux user with mode 600 or 700.
- Secrets (Hermes webhook secret, any API keys) come from the environment or an env file with mode 600, never from the config committed to Git.
- The Google OAuth client secret file and the token file are gitignored.

## Testing Decisions

### What makes a good test

- Tests check behavior that can be observed from outside: given a config, the state of the Store, and fake external responses, they assert which Events are produced, what the Store holds afterwards, and what JSON the commands print.
- Tests do not assert private helpers, SQL text, call order on mocks, or how parsing is done internally.
- Time is injected (a fake clock), so deadline reminders, `check_every` scheduling, windows and retention can be tested exactly.

### Seams (as few and as high as possible)

1. **Primary seam: the Collect run.** It is called with a config, a Store (a real SQLite file in a temp directory, not a mock), a clock, and three boundary ports: a page fetcher (URL → status, headers, body), a Classroom gateway (lists courses, course work, announcements, materials and own submissions), and a Drive gateway (metadata, download, export). Almost every behavior in this spec is tested here: Event rules, deduplication, failure counting, blocked detection, attachment rules, reminders and suppression.
2. **Secondary seam: the CLI contract.** A few tests run the real commands against a prepared Store and check the JSON shape, `schema_version`, exit codes, the `events ack` round-trip, and that the default invocation without a subcommand still behaves as before.
- The real Google client wrappers are thin adapters behind the Classroom and Drive gateways. They are covered by one manual verification run against the Owner's account, recorded in a verification doc, not by automated tests.
- The Hermes skill is verified manually: one urgent Event and one daily Digest delivered on Telegram, with the delivery acknowledged. This is recorded in the same verification doc.

### Prior art in the codebase

- `tests/` holds the existing unit tests, with mocks and no browser (scraper, navigator, notifier, solver, Telegram). New collector tests follow the same pytest style but use fakes at the boundary ports instead of mocking the browser driver.
- `it/` holds integration tests that hit real public sites behind the `integration` marker (`books.toscrape.com`, `the-internet.herokuapp.com`). One new integration test reads a real product page on `books.toscrape.com` through the product page source using `fallback_selectors`, because that site has prices and allows scraping.
- Parser tests use saved, trimmed HTML fixtures of a Mercado Livre and an Amazon Brazil product page (with JSON-LD) and of a bot-check page. Fixtures are stored in the test tree and updated by hand when a site changes.

### Modules under test

- Collector (scheduling, isolation between Sources, locking).
- Events rules (every Event kind, urgency and suppression).
- Store (migrations, retention pruning), checked through the collector and the CLI, not directly.
- Product page parsing and blocked detection (through the page fetcher port).
- Classroom change detection, reminders and attachment decisions (through the Classroom and Drive gateways).

## Out of Scope

- Automatically solving or submitting Classroom assignments. The existing `--solve` flag is never applied to Classroom Sources, and the Classroom scopes are read-only.
- Any write action in Google (turning in work, commenting, posting).
- Buying, adding to cart, or logging in to Mercado Livre or Amazon accounts (wishlists, orders).
- The official Amazon Creators API (it needs an active Amazon Associates account) and the official Mercado Livre API (it needs a registered app and token). Both may come later as alternative fetchers behind the same page fetcher port.
- Shipping costs, coupons, installment prices and seller comparison. Only the main offer price is tracked.
- OCR of scanned PDFs.
- Installing and configuring Hermes Agent itself, the Telegram bot setup in Hermes, and the VPS hardening outside the collector user.
- Multiple users, a web UI, or a public HTTP API.
- Changing the existing login-and-scrape flow or its Telegram templates.

## Further Notes

- **Defaults chosen without an explicit answer from the Owner** (review before implementation):
  - Amazon means amazon.com.br.
  - Delivery is both: urgent Events wake Hermes immediately, and everything else goes into a daily Digest at 07:30.
  - Reports are in Portuguese.
  - Price checks happen every 6 hours by default.
  - The work stays in this repository rather than a new one.
- **Blocking risk:** Amazon often serves CAPTCHAs to data-center IPs, so Amazon checks are best-effort. The design reports `blocked` openly and alerts after 3 failures in a row. When blocking is frequent, the next step is the `browser` render mode or the official Creators API, not more aggressive scraping.
- **Terms of use:** Amazon's terms forbid automated scraping. Keep the number of products small and the interval long. Mercado Livre also has anti-bot protection.
- **Google OAuth publishing:** while the consent screen is in "Testing", refresh tokens expire after 7 days. The setup guide must tell the Owner to publish the app to production. Google's verification is not needed for a single-user app; the Owner clicks through the "unverified app" warning once. This must be checked against current Google documentation during implementation.
- **Teacher download restrictions** are expected for some files. They are reported as `attachment.blocked` with a link and are never worked around.
- **Hermes webhook details** (route config, auth) were not verified against the Hermes docs. The cron-polling fallback in this spec works without them.
- **VPS resources:** PaperReaderApi already runs on the same VPS. The HTTP-first product fetch keeps memory low. Headless Chrome is used only for Sources marked `render: browser`, one at a time.
- **Repository state:** the default branch is `master`, there is no `AGENTS.md` or `CONTEXT.md`, and there are no ADRs yet. A good first ADR is "Delivery is done by Hermes, the automator only collects".
