# About EIOS and the Entity Core initiative

This document covers everything *around* the EIOS specification — the initiative, origin, naming, governance, licensing, and project structure. The framework itself lives in the [master documentation](spec/eios-1.0-master-documentation.md).

## The initiative

**Entity Core** ([entitycore.org](https://entitycore.org)) is an open initiative for AI-native entity information. Its starting point is simple: **AI can only work properly with full context.** Agents that see fragments produce fragments — more AI on scattered information just generates noise faster. Entity Core defines how an organization gives its AI agents and its people one complete, governed information core: knowledge, decisions, agreements, financials, customer signals, and operating memory in a form both can actually work with.

Building that foundation also cures problems that predate AI — corporate amnesia, key-person dependency, tool lock-in, ungoverned decision trails. Those benefits are real, but they follow from the foundation; the AI-native information core is the point.

The initiative maintains one framework and its surrounding assets:

| Name | What it is |
| --- | --- |
| **Entity Core** | The public initiative, website, and GitHub organization |
| **EIOS** | Entity Information Operating System — the open framework and specification |
| **Keel** | The reference implementation of EIOS: a durable information spine |
| **Weave** | The Entity Context Blueprint: the organizing logic of entity information |
| **Entity Keel** | One organization's own running instance — its private source of truth |
| **Keel Managed / Keel Self-Hosted** | The two deployment profiles |

## Origin and lineage

EIOS originated as a sibling framework to **PIOS** (Personal Information Operating System, [github.com/peecos](https://github.com/peecos)), created by [Valto Loikkanen](https://github.com/valto). PIOS asks how an *individual person* can preserve, organize, govern, and use their information over time. EIOS asks the same question for an *entity* — a company, cooperative, association, foundation, public body, or other structured organization that must justify its continued existence through stakeholder value.

On **2026-07-08**, EIOS was founded as an independent framework. The founding decision established four rules that govern the relationship:

1. **Copy at fork, not shared dependency.** Principles, terms, and patterns inherited from PIOS are copied into EIOS and owned here. Neither framework references the other as a live dependency.
2. **Attribution carries lineage.** Recognition of origins is expressed through attribution, not through name matching or structural coupling.
3. **No backwards compatibility.** Neither framework constrains the other. Inherited terms may be redefined in EIOS without coordination, and vice versa.
4. **Divergence is documented, not accidental.** The specification's [Naming and Terminology Mapping](spec/eios-1.0-master-documentation.md#37-naming-and-terminology-mapping) section records which terms were inherited, from where, and how their EIOS meaning differs.

On **2026-11-21**, a fifth rule was added:

5. **Later learnings are adopted, not tracked.** EIOS may adopt a principle PIOS learns after the fork, as a deliberate, dated, attributed adaptation recorded in the specification (owner direction, 2026-11-21). Adoption creates no shared text, no tracking obligation, and no dependency.

## Why the names

- **Keel** is intentionally structural rather than cognitive or organizational. The keel is the structural spine of a vessel: it is laid first, everything else is built on and around it, and while crews, cargo, engines, and flags change, the keel is what makes it the same ship. That is entity continuity in one word.
- **Weave** describes how an entity's many threads — people, agents, agreements, decisions, customers, finances, obligations — are structured into one coherent fabric. It extends the fiber metaphor inherited from PIOS, where **Cotton** is the personal fiber: personal fiber, woven into entity fabric.
- **EIOS** parallels PIOS deliberately: sibling frameworks, different centers of gravity.

Names were ratified 2026-07-08: EIOS / Keel / Weave / Entity Keel / Keel Managed / Keel Self-Hosted.

## Canonical source and document policy

- **This repository is the canonical source of the EIOS specification** (decided 2026-07-09). All edits happen here; every other copy or render is derived.
- The specification is versioned as a working master. The current version is **v1.7** (2026-12-23: weighing a matter and a decision covering its documented steps in §23.8; also 2026-12-23, as v1.6: what a key result's definition states, measured values as recorded events, and measuring customer value by what people do, in §8.6; 2026-12-18: the communication history, access, use and disclosure, teams and assignments, and agent records as foundation records were added on that date, with [Business in a Box](docs/business-in-a-box-v0.1.md) as a companion; 2026-12-17: levels of credibility replacing the knowledge status vocabulary, the owner defined, decision rules, delegated adding, the Keel as single source of truth, automatic recording, routines, guarded actions held in the Keel, member type on channels, open questions, and the Company DNA skill; the Keel reference implementation still implements the v1.4 vocabulary and follows in a later release; v1.4 adopted post-fork learnings as entity principles: Principles 28–31 and an amended Principle 22, authority transition, access grants and controlled disclosure, receipts, Keel boundaries and component roles, intake packages; v1.3 stated AI-native primacy; v1.2 added agent communication and authority patterns; v1.1 incorporated the origin-discussion gap assessment; v1.0 was generated 2026-07-08 from the EIOS Framework working draft with inherited sections incorporated at fork).
- Derived renders (HTML, PDF, website summaries) may exist but never diverge intentionally; if they disagree with this repository, this repository wins.

## Licensing

**© 2026 Valto Loikkanen.** Entity Core, EIOS, Keel, and Weave — the frameworks, specifications, and documentation — are created by Valto Loikkanen and published under open licenses. Attribution under CC BY 4.0 credits Valto Loikkanen / Entity Core.

Two licenses, split by artifact type, chosen to match the recognition-of-source intent:

| Artifact | License |
| --- | --- |
| Specification and documentation (this repository and the EIOS/Weave framework texts) | [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) |
| Reference code, schemas, and tooling (Keel implementations and related software, published separately) | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

CC BY 4.0 allows sharing and adapting for any purpose, including commercially, with attribution. Apache-2.0 adds an explicit patent grant for the code side.

**Attribution statement** (for reuse):

> EIOS originated as a sibling framework to PIOS (Personal Information Operating System, github.com/peecos), created by Valto Loikkanen. EIOS inherits architectural principles and terminology from PIOS 2.0 with permission and attribution. The frameworks evolve independently; no compatibility between them is implied or maintained.

## Project structure

| Where | What |
| --- | --- |
| [entitycore.org](https://entitycore.org) | Initiative website: overview pages for EIOS, Keel, Weave, principles, and the documentation index |
| [github.com/entity-core/eios](https://github.com/entity-core/eios) | This repository — the canonical EIOS specification |
| [github.com/entity-core](https://github.com/entity-core) | The GitHub organization: all Entity Core repositories |
| [github.com/entity-core/brand](https://github.com/entity-core/brand) | Visual design guide: logo, typography, colors, component conventions |
| [github.com/entity-core/media](https://github.com/entity-core/media) | Overview media: video, audio, and visual briefs |
| [github.com/entity-core/keel](https://github.com/entity-core/keel) | Keel — the reference implementation (currently: reference architecture seed) |
| valto@valtoai.com | Contact for pilots, contributors, reviewers, and media |

## Status and roadmap

EIOS is early and developed openly. Current state and planned documentation:

| Item | Status |
| --- | --- |
| EIOS 1.0 master documentation | **Published** (this repository) |
| Governing principles | Published (in the spec; summarized on the website) |
| Minimum viable EIOS | **Published** ([docs/minimum-viable-eios.md](docs/minimum-viable-eios.md)) |
| Weave — standalone context blueprint | **Published** ([docs/weave-entity-context-blueprint.md](docs/weave-entity-context-blueprint.md)) |
| Portability and export | **Published** ([docs/portability-and-export.md](docs/portability-and-export.md)) |
| Recognized entity views | **Published** ([docs/recognized-entity-views.md](docs/recognized-entity-views.md)) |
| Entity Glossary | **Published** ([docs/entity-glossary.md](docs/entity-glossary.md)) |
| Keel reference architecture | **Seed draft published** ([entity-core/keel](https://github.com/entity-core/keel)) |
| Keel implementations (managed / self-hosted) | Not started — follows the reference architecture |

## Getting involved

The work is open to collaborators interested in entity memory, AI-native organizations, governance, financial context, agreements, customer signal loops, and agent-ready information architecture. Reach out at **valto@valtoai.com**, or open an issue in this repository.
