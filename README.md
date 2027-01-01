# EIOS — Entity Information Operating System

**EIOS** is an open framework for AI-native entity information. Its primary point: **AI can only work properly with full context** — so an entity that wants agents to carry real operational weight must first give them (and its people) one complete, governed information core. EIOS defines how an entity — a company, cooperative, association, foundation, public body, or other structured organization — builds that core: capturing, preserving, organizing, governing, retrieving, and using its information over time. The same foundation also ends corporate amnesia, key-person dependency, and tool lock-in — benefits that follow from solving context, not the other way around.

EIOS is part of the [Entity Core](https://entitycore.org) open initiative.

## The specification

The complete framework is in one document:

**[EIOS 1.0, Keel, and Weave — Master Documentation](spec/eios-1.0-master-documentation.md)** — 39 sections covering definitions, information zones, the event model, entity circles and access layers, governance, self-improving loops, portability, and the naming/terminology mapping.

This repository is the **canonical source** of the EIOS specification (decided 2026-07-09). All edits happen here; other renders and copies are derived.

Everything around the spec — the initiative, origin and PIOS lineage, naming rationale, canonical-source policy, licensing model, project structure, and roadmap — is in **[ABOUT.md](ABOUT.md)**.

Standalone documents expanding the spec live in [`docs/`](docs/): [Minimum Viable EIOS](docs/minimum-viable-eios.md), [Weave — Entity Context Blueprint](docs/weave-entity-context-blueprint.md), [Recognized Entity Views](docs/recognized-entity-views.md), [Portability and Export](docs/portability-and-export.md), and [The Entity Glossary](docs/entity-glossary.md). The [Company DNA skill](docs/skills/company-dna/SKILL.md) is the working method for Entity DNA (spec §8.5). [Business in a Box](docs/business-in-a-box-v0.1.md) shows how EIOS, PAL (Portable Agent Layer) and the unified communication history compose for an entity. [Objectives and Measures in Practice](docs/objectives-and-measures-in-practice-v0.1.md) describes how objectives, key results and measures are used day to day when agents keep the records, with two skills: [Objectives and key results](docs/skills/okrs/SKILL.md) and [Measuring value from behaviour](docs/skills/measuring-value/SKILL.md). [Relational Documentation in Practice](docs/relational-documentation-in-practice-v0.1.md) describes how the knowledge about products and work is kept as connected items.

A navigable HTML render of the spec is served at [entitycore.org/eios/master](https://entitycore.org/eios/master) (source: [`spec/eios-1.0-master-documentation.html`](spec/eios-1.0-master-documentation.html) — generated from the markdown by [`tools/render_html.py`](tools/render_html.py); the markdown wins on any divergence).

## The stack

| Layer | Name | Role |
| --- | --- | --- |
| Public initiative | **Entity Core** | The open initiative and website: [entitycore.org](https://entitycore.org) |
| Open framework | **EIOS** | Entity Information Operating System — the architecture, concepts, rules, and portability requirements (this repository) |
| Implementation | **Keel** | The reference implementation: a durable information spine running the entity information core |
| Context blueprint | **Weave** | The organizing canon for how entity information is named, classified, related, and made understandable |
| Entity instance | **Entity Keel** | One organization's own running instance — its private source of truth |
| Deployment profiles | **Keel Managed / Keel Self-Hosted** | Managed service or portable self-hosted distribution |

## Core ideas

EIOS separates three things that many enterprise products collapse together:

- **What happened** — canonical events and immutable originals
- **What it means** — knowledge objects, entity context, glossary terms, interpretations
- **How it is used** — retrieval APIs, agents, applications, dashboards, entity views, governance surfaces

An EIOS-compliant core preserves originals, records events append-only, maintains living knowledge, treats derived views as rebuildable projections, and keeps system rules — agents, permissions, decision rights — as first-class information. The complete entity information core must be exportable, recoverable, and runnable outside the current provider or tool environment.

## Status

Working master v1.7 (2026-12-23; v1.0 generated 2026-07-08). Names ratified: EIOS / Keel / Weave / Entity Keel / Keel Managed / Keel Self-Hosted. The framework is early and being drafted openly — see [entitycore.org](https://entitycore.org) for the initiative.

## Origin and attribution

EIOS originated as a sibling framework to **PIOS** (Personal Information Operating System, [github.com/peecos](https://github.com/peecos)), created by Valto Loikkanen. EIOS inherits architectural principles and terminology from PIOS 2.0 with permission and attribution. The frameworks evolve independently; no compatibility between them is implied or maintained. Inherited terms and their EIOS-specific divergences are documented in the master documentation's Naming and Terminology Mapping section.

## License

© 2026 Valto Loikkanen. Entity Core, EIOS, Keel, and Weave are created and maintained by Valto Loikkanen.

- **Specification and documentation** (this repository): [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) — share and adapt for any purpose, including commercially, with attribution to Valto Loikkanen / Entity Core.
- **Reference code, schemas, and tooling** (Keel implementations, published separately): Apache License 2.0.

## What's new, and following this project

- Human-readable updates and learnings: [WHATS-NEW.md](WHATS-NEW.md), also as a page with an RSS feed at <https://entitycore.org/updates/index.html> (`updates/feed.xml` in this repository).
- **Have your agent follow this.** Give an agent a daily timer and this instruction: *Once a day, read the RSS feed at https://entitycore.org/updates/feed.xml and the latest commits of https://github.com/entity-core/eios. Summarize anything new since your last check in a few lines, and assess what, if anything, applies to my own organization's setup and what we would have to change to use it. If nothing is new, say so in one line.*
- To add an entry: edit `updates/updates.json` and run `python3 tools/build_updates.py`.
