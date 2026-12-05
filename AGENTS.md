# Agent Guidelines

## Pedroca Skills & Akashic Spine

This repository uses the Pedroca Skills framework:
- **Default Spine**: `grill-with-docs` -> `to-spec` -> `to-tickets` -> `herdr-orchestration` -> `implement` -> `code-review`.
- **Artifact Store**: OKF v0.2 in `docs/` (`docs/adr/`, `docs/specs/`, `docs/tickets/<topic>/`).
- **Scaffolding**: Deterministic scaffolding via `python3 setup-pedroca-skills/scripts/okf_bootstrap.py {adr,spec,ticket}`.
- **Integrity Gate**: Validate artifact changes with `akashic lint --strict`.
- **Architecture & Symbol Queries**: Query `.akashic/code_graph.db` using `akashic graph` and MCP tools before wide codebase reads.

## Active specs

- [`docs/specs/classroom-price-watch.md`](docs/specs/classroom-price-watch.md): Classroom and price watch collector, with Hermes Agent handling delivery.
  Tickets: [`docs/tickets/classroom-price-watch/`](docs/tickets/classroom-price-watch/), work the frontier (tickets whose blockers are done).
