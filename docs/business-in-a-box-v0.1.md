# Business in a Box v0.1

`Status: draft v0.1 (2026-12-18) for maintainer review; not adopted`
`Concept by Valto Loikkanen, December 2026`
`Follows: specification v1.5` `Relates to: spec §13, §15, §20, §23, §24, §32, §33, §34, §35` `License: CC BY 4.0`

**One entity, many participants, one history.** An entity that runs on EIOS is to
keep its record in its Keel. Humans and Pals take part through dated memberships
and assignments. Their human-facing communication is to form one chronological
history that belongs to the entity and continues when people, tools and providers
change.

Business in a Box is PAL's name for Staff in a Box combined with EIOS (PAL:
Portable Agent Layer). It is a composition, not a product. The EIOS specification
governs the Keel, the PAL document governs Pals, and the Unified Communication
History document ("the history document") governs the history and its terms. They
are referenced by name; links follow on publication.

This document follows specification v1.5 and is published with it. Section
numbers refer to that version.

**Words.** This document uses the history document's words.

| History document | Entity Core |
| --- | --- |
| history owner | the entity |
| Pal | agent identity with a role |
| channel (topic tag) | topic |
| surface, tool | communication channel (spec §24.6) |

The entity is the history owner in the sense of the history document. In Entity
Core, "owner" means only a human holding the matching decision right (spec §13.3).

## 1. The three parts

| Part | What it contributes |
| --- | --- |
| **EIOS and the Keel** | The entity's record and single source of truth: foundation records, knowledge items with levels of credibility, decision records, grants, guarded actions. |
| **PAL** | Lasting identities for the entity's agents, outside any application, model or session. |
| **The unified communication history** | One chronological history of human-facing communication, with views, connection points, boundaries and perspectives. |

## 2. The entity comes first

What endures is the entity: its identity, its foundation records, its decisions,
what it has learned, and its communication history. The Keel is kept so that if
every other system were deleted, what the Keel holds is what the entity knows
(Principle 30). A change of role holder, model, tool or provider starts no new
record and no new history (spec §13.5, §24.9).

## 3. Participants

Humans and Pals are recorded in the same way (spec §13.6):

- A **membership** is the dated relation between a participant, human or Pal, and
  the entity or one of its teams.
- An **assignment** is the dated relation between a role and its holder, human or
  Pal, with the revision of the role in force. A human may hold any role.

A Pal is either **the entity's own**, with its definition in the entity's record,
or **a person's own Pal assigned to an entity role**, which remains that person's
Pal and acts under the entity's mandate and grants (spec §15.6, §34.6).

- A role or its holder can change without rewriting the past. Earlier messages
  keep the sender and the assignment then in force.
- Organization is flat by default. Pals are peers; a coordinator routes work and
  does not rule. Agents recommend; owners decide (Principle 27).
- Permanence is a design choice, not immortality. A Pal is kept so that it can
  outlast sessions, models and people; it can also be retired.
- The agent roster, role definitions, skills, routines and working rules are
  foundation records (spec §13.5). The Keel is to hold the full
  text in use, without secrets; a change in a working copy is to be recorded at
  once; a text governed outside the entity is held as a marked copy. A rule that
  exists only in a tool's configuration is not part of the record.

## 4. One history, authorized views

The history document's "Views" and "Boundaries" apply. For an entity:

- **The main view differs per viewer.** General, as it is usually named (the name
  is not fixed), shows each viewer the history that viewer may see, with the same
  message identities and order.
- **Reorganizations change relationships, not messages.** Renaming a team or
  reassigning a role changes associations and views, never a message.
- **Further tags.** The history may carry further kinds of tags for filtering;
  see the history document, "Views", rule 8.
- **Non-revelation** follows the history document. The rule that may deliberately
  make an item's existence discoverable is the visibility axis (spec §15.5).

## 5. Communication and working records

What enters the history is defined in the history document, "What enters the
history". For an entity:

- The communication history is one domain of the entity's record in the Keel
  (spec §24.9). The event log remains the canonical timeline of
  what happened (Principle 9).
- Exchanges between Pals stay in working records by default, at their own level
  of detail. An entity may choose, in the channel rules of a communication
  channel (spec §24.6), to include those shown to humans.
- Spoken communication enters as messages only where it can be captured reliably.
  Detail and accuracy are the entity's decision, stated in the channel rules.
  What is captured is marked as captured speech.
- Tasks, completion reports and outcomes keep their own homes and link to the
  messages that communicated them.
- A message that mentions a decision is not the decision. Decisions follow the
  entity's decision rules (spec §23.8) and get their own records, which link back
  to the messages as evidence.
- A message carries no level of credibility of its own. Credibility can come from
  what is related to it and separately assessed, such as knowledge items drawn
  from it (spec §20.2); from what it mentions; or from the authority of who said
  it, for example an owner holding the decision right.

## 6. Hard and soft boundaries

Access, use and disclosure are defined in the history document, "Boundaries". In
an entity they are set by grants, by the purpose of a grant, and by need-to-know
sharing (spec §15.1–15.6). Taking or authorizing an action is a separate matter,
governed by mandate, decision rights and guarded actions (spec §23, §32.2).

**Shared by default, with a catch.** Information, skills and tools are shared
inside the entity by default, with soft boundaries (spec §15.7).
The default is one declared default internal grant, not an assumption from
membership. Hard boundaries are added where needed. Outside declared grants,
absence or ambiguity still fails closed.

**Partial sharing is an organizational capability.** A customer's concern puts a
renewal at risk. The account's responsible people see it in full; Product is told
it without the customer's name; the whole entity is told that reliability is a
priority. An authorized role approves each generalized telling, or a standing
rule permits it within the reach of whoever set the rule (spec §15.7);
otherwise the most restrictive source wins (spec §15.6).

## 7. Maintained perspectives

The table in the history document, "Time zoom and maintained perspectives",
applies unchanged. For an entity:

- The always-maintained perspective is the entity's. It is produced independently
  and is not a merge of Pal summaries.
- An individual human's perspective is produced on demand. A person's lasting
  perspective belongs to their own personal history.

**One event, four readings.** A human who holds the decision right for the launch
writes: "Launch the new service next week with a reduced scope. Two onboarding
issues remain. Marketing preparation may start now. The launch budget is at most
5,000."

| Role | Reading |
| --- | --- |
| Product | Reduced scope accepted; two onboarding issues to resolve. |
| Finance | Launch spending is capped at 5,000. |
| Coordinator | A date, two open issues and their dependencies to follow up. |
| Marketing | Preparation may begin. |

These are role-specific derived readings of one message, not copies and not
decisions. The decision has its own record under the entity's decision rules (spec
§23.8), with the message as evidence.

## 8. Teams

A team is a first-class record (spec §13.6): a named group with a
purpose and dated memberships of humans and Pals. It may have more than one human.
It is distinct from a channel, a thread and a project, has no history of its own,
and grants no access by membership alone (spec §15.6).

A team normally has an assigned human manager who decides how the team is set
up and run; a team adopted from a team package always has one. In an entity the manager acts within the decision rights the entity's rules
give them. Matters those rules reserve are decided by the holders of that right.

A team is the live group; the reusable thing is a team package, described in the
team package document published with PAL.

## 9. Person and entity

- **Participation is not ownership.** The history remains the entity's. A
  person's own history may hold a permitted record of their participation.
- **A personal Pal in an entity context** acts under the entity's mandate. It must
  not be given, and must not pass on, restricted information across the two scopes
  without authority (spec §33.3).
- **Leaving the entity.** The membership ends on a date. Access must end at once;
  the record stays (Principle 31).

## 10. Connecting tools and portability

Tools attach as the history document describes in "Connection points", which
includes bindings, and "Surfaces are clients". A filtered section (history
document, "Portability and forks") is the way to hand over or fork part of an
entity's history, for example when a team or product is spun out. This is decided
under the entity's decision rules and is subject to boundaries (spec §35.5).

## 11. Conformance questions

In addition to the questions in the history document:

1. Is the communication history one domain of the Keel, belonging to the entity?
2. Is every participant, human or Pal, covered by a dated membership, and every
   role holder by a dated assignment naming the role revision in force?
3. After a role, its holder or a team changes, does each earlier message still
   show its sender and the assignment, of a human or a Pal, then in force?
4. Does the Keel hold the full text in use of the roster, role definitions,
   skills, routines and working rules?
5. Is a decision always a decision record, never a message alone?
6. Is the internal default one declared grant, and does everything outside
   declared grants fail closed?

## 12. Not specified here

Storage technology, record formats, interfaces, retention periods and the form of
boundary rules: internal choices for each Keel. A technical reference case is to
be published separately after a first deployment.

---

© 2026 Valto Loikkanen. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
attribution to Valto Loikkanen / Entity Core. On EIOS, the specification wins.
