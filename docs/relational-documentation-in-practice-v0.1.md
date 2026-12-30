# Relational Documentation in Practice v0.1

`Status: draft v0.1 (2026-12-30) for maintainer review; not adopted`
`Concept by Valto Loikkanen, December 2026`
`Follows: specification v1.6` `Relates to: spec Principle 30, §8.6, §17.1, §20.2, §27, §30` `License: CC BY 4.0`

**Relational documentation means that what an entity knows about its work is
kept as connected items, not as separate documents.** Opening any one item shows everything linked to it: pull one string and all
that is attached comes with it. This document describes the practice as it was used by
a product team, what it taught, and how it fits the specification's typed
links (§8.6). It changes nothing in the specification, and where the two
differ the specification wins.

It is a companion to [Objectives and Measures in Practice](objectives-and-measures-in-practice-v0.1.md),
which covers the upper part of the same chain.

## 1. Where this comes from

A product team kept its whole working knowledge this way for several years, by
hand, in a general workspace tool: applications, their features down to the
smallest complete unit, interface texts, data fields, components, tasks, iterations
and meeting records, each a record linked to the others. The examples here are
from building software, because that is where it was used. Sections 6 and 9
are specific to software; the rest is expected to hold for other work but has
not been used there.

## 2. The problem it answers

Most of what a piece of work needs has already been decided by the time the
work starts: the wording, the design, the business rule, the data. But it was
decided in different places by different people, and by the time the work
reaches the person or agent who carries it out, nobody remembers where it is.
The usual answer is to ask the one person who knows. In that team's experience
a large share of working time then goes to finding information that exists, and quality suffers because
whoever meets a gap fills it with a guess.

In a product, quality comes from consistency: things work as they were decided, not as
whoever happened to land on the problem improvised.

## 3. What relational documentation is

- **Not separate documents.** A long document about a product repeats what
  other documents say and goes stale in parts.
- **Not documents with links.** A link in a shared folder points one way and
  says nothing about what kind of connection it is.
- **Connected items.** Each thing is one item, kept once, and connected to the
  others the way records are connected in a database: this unit uses these
  texts, these data fields and these components; this task builds that unit;
  this meeting decided that rule.

Where an item describes direction or work, these connections are the
specification's typed links: an item *serves* the one above it, is *made of*
the ones beneath, *depends on* others, or is a *peer* (§8.6). Other
connections, such as the texts a unit uses or the meeting that decided a rule,
use the specification's untyped related fields. Product knowledge as linked
objects is spec §27.

## 4. The smallest complete unit

The practice rests on one unit: **the smallest bundle of things that makes
sense when seen together from the business, the design and the development
point of view.** Smaller than that, and one of the three can no longer judge
it. Larger, and it cannot be finished, tested or changed by itself.

Each discipline has had its own form of this unit: for design, one task a user
completes; for the interface, one assembled component; for the system behind
it, one use case. Kept as one unit, they describe the same thing from three
sides. Today the unit is written as one short definition: what it lets someone
do, what it needs, and how success is seen. This unit is what the companion
document calls a *feature*.

Everything else connects to this unit:

| Connected to the unit | Examples |
| --- | --- |
| What it belongs to | the app or service, a group of related units, the milestone |
| What it is made of | steps, screens, components, texts, data fields, the function behind it |
| The work on it | tasks, iterations with their feedback, meeting records |
| What it decided or assumed | decisions, assumptions, ideas parked for later |

## 5. Complete, part by part

A unit is not simply done or not done. It is complete **for its texts**, **for
its data**, **for its components**, **for the function behind it**, each part
separately, and its record says which. A reader then knows what can be relied
on today and what is still open, without asking.

## 6. One master, derived copies

Anything used in more than one place is kept once and derived everywhere else.
The clearest case is wording:

- Each fixed text of an interface has an identifier. The wording is kept in one
  place under that identifier, for each language. The product and the design
  files take it from there; nobody edits it where it is shown.
- **Fixed text changes with a release.** It is part of the product's version.
- **Content changes without a release.** It comes from a data source and is
  edited there.

Deciding which of the two a piece of wording is, is a decision about the
product, and is recorded on the unit. The same holds for icons, components and
data fields. This is the specification's rule of one authoritative source (Principle 30)
with permitted copies (§20.2), applied to the parts of a product.

## 7. Document along the way

Documentation written afterwards, "when there is time", is not written, or is
written from memory. What one person records while working is the input for
the next person's step. So recording is part of the work, not a report on it. The specification
arranges this for decisions, owners' statements and finished work (§17.1); the
practice extends the same habit to the working detail.

A question that had to be answered because the record did not answer it is the
signal: after answering, the record is updated, so the question is not asked
twice.

## 8. Working states of an item

An item that is being worked on carries one of six states, so a reader knows
whether it is still changing:

| State | Meaning |
| --- | --- |
| Draft | A placeholder for something identified as needed. Ideas welcome; not in active work. |
| Backlog | Decided to be worked on; not started. |
| In progress | An active working item; details are still being added. |
| Final checks | Details are being confirmed before it is locked. |
| Approved | Final; other work still uses it. No further changes. |
| Locked | All work that uses it is finished for this version. New work starts a new version of the item. |

These are states of work, not levels of credibility. "Approved" here is not an
owner's confirmation and not a decision of the entity. Who added or confirmed
an item is shown separately (spec §20.2), and each kind of object keeps its own
lifecycle (spec §30).

## 9. Build stages of an app

An app or service passes through stages, and each stage states what its users
may expect. Naming the stage prevents the most common misunderstanding between
those who build and those who use: what was promised.

| Stage | What exists | What users may expect |
| --- | --- | --- |
| Design | Designs and requirements for the chosen units; perhaps a clickable model | Nothing runs |
| First build | A first running version; only part of it works | For internal trial; quality varies |
| First complete version | Everything in the agreed scope is present for the first time | Internal testing; quality starts to matter from here |
| Working version | The version under active development, holding everything built so far | Changes often; not stable |
| Demo copy | A frozen copy of the working version with presentable content | Stable enough to show and to test |
| Release candidate | Meets the quality rules, on production-grade hosting | Final internal testing; a limited outside audience |
| Limited release | A snapshot of the release candidate for named users, or for a wider group | Real use and feedback; no promise on stability, data or support |
| Production | The commercial service | Stability, no loss of data, support |

Not every app needs every stage, and some stages occur once in its life.

**Build stage is not readiness.** The stage says what the makers promise.
Readiness, in the companion document, says what the behaviour of users shows.
An app can be in production and not ready, and the two are reported side by
side. In the specification's product lifecycle (§30) these stages run from
validation and development through launch.

## 10. Linking has to be easy

Kept by hand, the practice has a cost: every new item must be connected to the
existing ones, and people experience that as extra work. The team that used it
named the remedy at the time: the system should propose the connection while
the item is being written, so that connecting is a confirmation, not a search.

With agents this is expected to be the normal case. An agent that records an item also
proposes its links, and an item without an upward link is flagged, not refused
(spec §8.6). Any interface for people on top of the Keel should do the same:
suggest links at entry.

**Reuse grows.** At the start nothing exists and everything must be created.
Later, documenting a new unit is mostly connecting it to texts, components and
data fields that are already there. In that team's experience the cost per
unit fell as the record grew.

## 11. Questions to check a set-up against

1. From one unit, can a reader reach its texts, data, components, tasks and
   decisions without searching?
2. Is any wording, icon or data field kept in two places that can disagree?
3. Does every unit say for which parts it is complete?
4. Can a newcomer do a piece of work from the record alone, without asking the
   one person who knows?
5. When a question had to be asked, was the record updated afterwards?
6. Does every app state its build stage, separately from its readiness?

## 12. Not specified here

Object types and attributes for product knowledge (they belong to a product
domain blueprint, spec §27); how the parts of a unit are declared per kind of unit; how the
Keel reference implementation proposes links.

---

© 2026 Valto Loikkanen. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
attribution to Valto Loikkanen / Entity Core. On EIOS, the specification wins.
