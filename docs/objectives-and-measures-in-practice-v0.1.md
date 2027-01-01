# Objectives and Measures in Practice v0.2

`Status: draft v0.2 (2026-12-30; v0.1 2026-12-23) for maintainer review; not adopted. The file name keeps v0.1 so that existing links hold.`
`Concept by Valto Loikkanen, December 2026`
`Follows: specification v1.7` `Relates to: spec §8.5, §8.6, §21.5, §22, §23.8, §23.9, §26` `License: CC BY 4.0`

**Objectives say where the entity wants to be. Measures say, from what people
actually do, whether it is getting there.** This document describes how an
entity uses objectives, key results and measures day to day when agents keep
the records. It adds practice to the chain the specification already defines
(§8.3, §8.6); it changes nothing in the specification, and where the two
differ the specification wins. The records described here are part of the
entity's Performance Context (§21.5), and the owner's standing view is the
recognized OKRs view (§22). The parts on customers assume an entity that offers
apps or services to people who can choose to use, pay for and share them.

Two skills carry the working method: [Objectives and key results](skills/okrs/SKILL.md)
and [Measuring value from behaviour](skills/measuring-value/SKILL.md). The lower part of the chain, how
features and the work on them are kept as connected items, is in
[Relational Documentation in Practice](relational-documentation-in-practice-v0.1.md).

## 1. Where this comes from

The practice was first used by a company for several years with people keeping
every record: objectives, key results, initiatives, milestones, the smallest
complete units of product, tasks, iterations and the ideas that came up along
the way, each a record linked to the next. Two things were learned.

- **The linked structure is sound.** It forces all information to be logically
  connected, so anything can be found and nothing floats free. Every level was
  used and proved its worth to those who worked at it.
- **Keeping it by hand is too much for people.** Reporting competed with the
  work itself. One interface could not serve everyone: people deep in the
  detail valued the granularity, people steering at the top struggled with it.
  Getting information in, and getting it out again easily, was the limit, not
  the model.

With agents this limit is expected to largely go away, and that is what makes
the full structure usable again. This is the working assumption the practice
now tests:

- Agents write the records as part of the work. Nobody reports separately.
  The value of a measure still comes from its source (section 4), not from the
  agent that records it.
- A few standing views are kept current for each kind of reader. For an owner:
  the objectives, the key result values, and what needs a decision.
- Everything deeper is asked for when it is needed, in whatever form helps.

## 2. The chain

The specification gives the levels: purpose, vision, mission, strategy, the
roadmap with its objectives and key results, projects and processes, their
measures, and the work with its evidence (§8.3, §8.6). This practice keeps
that chain and adds detail inside "the work" for an entity that builds apps or
services:

**objective → key result → initiative or project → app or service → feature →
task → iteration → result**

Processes and their measures stay as the specification has them.

- Among the roadmap's items (§8.3), the product part is the entity's apps and
  services, each by **version** and **readiness** (section 6).
- An **initiative** is the size of a project or a milestone, never the size of
  a key result.
- A **feature** is the smallest complete unit of what the entity offers: an
  ability that can be understood, used and judged by itself. Earlier practice
  used the user story as this unit. A written definition of the ability, what
  it requires and how success is seen, is a more exact form of the same unit
  and suits software that agents build and change continuously.
- An **iteration** records what was made, what feedback is asked and who is
  next.
- A **parked idea** is one that came up during the work. It is kept for
  assessment, not built at once (section 9). The word is used in its everyday
  sense, not as the specification's `parked` state of a source.
- A **milestone** is a dated target: how many features, in
  which apps, to which version and readiness, by when. It scopes the work. It
  is not the measure. A milestone or project is worked in three phases, each
  written down: **scope** (what will exist or improve, and how that is seen),
  **work plan** (the tasks, so that others can join, pause or take over), and
  **delivery**.

Projects follow from objectives, not the other way. New objectives are set for
what is new or changing. Work that already flows well gets no objective of its
own: it keeps its existing path to the top (§8.6) and is watched by its process
measures. Objectives stay few enough to remember.

## 3. Three strands

An entity creates things (**what**), communicates about them effectively and
accurately (**to whom**), to make its customers successful (**why**).

Making customers successful is the measure of all the effort, and the reason the entity
earns its right to exist, together with everyone who makes it work, agents
included. When objectives are set, no strand is left out. The communicating
strand is kept as records like the others: each piece of communication names
the step it is meant to move (section 5) and the outcome expected of it. In the earlier use
the objectives were written by one part of the organization and reflected that
part too much.

## 4. A key result is complete only with its definition

| Field | Note |
| --- | --- |
| What is measured | One measure |
| Start value, target value, by when | Without these three there is nothing to calculate |
| Source of the current value | A named system or person; not the agent or person whose work is being measured. An agent may fetch and record the value; it does not produce it |
| What moves it | The measured value only; or completed work also counts; or learning is the result. It depends on the work and is decided when the key result is defined, including how work or learning is counted |
| How the result is judged | The written rule, and who gives the final judgment |
| Lead | One person or agent |

Three rules follow.

- **No key result on a measure without a source.** Until the source is
  connected, the key result is to have it connected and a baseline taken: a
  preparation result, accepted knowingly. Otherwise the values stay empty, as
  they often did in the earlier use.
- **Progress** is (current − start) ÷ (target − start), kept between 0% and
  100%. It also works for a measure that should go down. A target equal to the
  start value is not a key result. Linked work is shown
  beside the value and moves it only where the key result says so.
- **The "how" may be written at more than one level:** on the key result as
  example initiatives, and in the work beneath it.

## 5. Customer success, measured from behaviour

Customer success is, in the end: **usage** (how often, how much), **continuing
to pay**, and the value people experience, **seen in what they do**.

**Measure value from behaviour, not from opinions.** How people react to what
is promised, how they move through the steps, their usage and their paying are
measures. Likes, comments and what people say are **signals**: valuable
information to collect and act on (the customer signal loop, spec §26), never
reported as measures of value.

Value is experienced per feature, so the steps are counted per feature or group
of features and summed per app:

1. **Reached:** people new to the feature who saw it, by channel.
2. **Tried:** those who used it a first time.
3. **Keeps using:** those who come back by their own choice.
4. **Paying:** for it, or for a related paid offering when the feature itself is free.
5. **Keeps paying:** renewals, and those who stop.
6. **Shares it.**

Across features: the number of users, the number of features in use per user,
and the speed of both. Growth is more people gaining value from more features.

**Sharing is the highest sign of value** where an offering can be shared. Where
it cannot be shared in public, a recommendation that can be counted takes its
place. A share is recorded with three things:

| What | Levels, highest first |
| --- | --- |
| Why | No incentive at all. For more use of the same feature only. For the value of another feature the person already values. |
| Effort | Own content to their audience (a video, podcast or newsletter mention). A repost with their own comment. A plain repost. |
| Who | How notable the person is, and how large their audience. |

An incentive for sharing is only ever more of the offering's own value, never
money or anything outside it; otherwise sharing stops being a sign of value.

**Promise and experience.** People judge the value they experience by how well
it matches what they were promised along the way. The channel, the message and
the stated benefit are cheap to change; the app or feature itself is expensive
to change. A message that raises the first steps by promising too much lowers
the later ones, so a communication measure is read together with the steps
after it.

## 6. Version and readiness

- An app's **version** counts what it holds: its features.
- **Readiness** says how well those features deliver: how far people move
  through the steps, and how well promise and experience match. A feature whose
  users keep using it, pay and share it is at its most ready.

Version plus readiness is the roadmap measure. **Ending or repackaging an app**
is a normal outcome of a review when high readiness is not worth pursuing
against other opportunities. The owners decide it.

Readiness is not the build stage. The stage of an app (design, first build,
working version, release candidate, production) says what its makers promise;
readiness says what the behaviour of its users shows. The two are reported
side by side ([Relational Documentation in Practice](relational-documentation-in-practice-v0.1.md), section 9).

## 7. Who decides, who judges

Who decides objectives, key results, targets and the measures that count is
set by the entity's decision rules (spec §23.8); normally its owners. A result may be judged from
documentation or a skill that says how such results are judged, so owners are
not the only ones who judge; the **final judgment is itself a decision** under
the entity's decision rules. Tracking, taking a baseline from sources already
connected and laying out views are working choices of whoever does the work.
Connecting a new source is a change of access and is decided as such.

## 8. Words for people outside

Internal words are not used with customers. An entity keeps a short table and
every text for outside follows it. This document already uses the outside
words. For example (a longer table is in the measuring skill):

| Internal | Said outside |
| --- | --- |
| capability, requirements document | feature |
| value proposition | benefit: what is in it for them |
| maturity | readiness |
| funnel | the steps: heard of it, tried it, uses it, pays for it |

## 9. Parked ideas: the assessment flow

Ideas, defects, customer insight and possible new projects come up while other
work is going on. Acting on them at once pulls the work away from what was
assessed, prioritized and planned toward the current key results. Losing them
is worse. So each is recorded where it arises and assessed separately:

1. **Is it clear enough to assess?** If not, it goes back to whoever raised it
   with a question.
2. **Does it contribute to a current key result?** If so, it is taken into
   work: it becomes a task in an existing project or milestone, or starts a
   new one. The idea and the new work stay linked.
3. **If not, but it matters:** it is passed to whoever is responsible for the
   key results it would serve, with a date by which to assess it.
4. **If not now, but perhaps later:** it gets a date to be looked at again,
   usually before the next period's objectives are set.
5. **If not relevant or out of date:** it is closed with that status and stays
   in the record.

Ideas that belong together are bundled as a main item with sub-items; ideas
that should be read together are linked as peers (spec §8.6). Each idea names
where it is to be assessed: the regular meeting or review of section 10 that
fits its weight.

## 10. Rhythm

A small set of recurring activities carries the practice, each with a stated
purpose, cadence and usual participants:

| Activity | Cadence | What it is for |
| --- | --- | --- |
| Progress update | as work is done | Sharing an iteration and asking for feedback |
| Team call | weekly | What moved, what is in the way; parked ideas of small weight |
| Check-in on key results | weekly or every two weeks | Current values from their sources, confidence |
| Management review | monthly | Parked ideas of larger weight; projects and milestones |
| Period review | each quarter | What was reached, what continues, what stops; next objectives |
| Half-year and annual review | twice and once a year | Direction, strategy, the roadmap |
| Retrospective | after a period or milestone | How the process itself worked |

With agents, the preparation for each of these is done before it starts:
values fetched, open items listed, parked ideas due for assessment collected.
Where an agent is set up to do this preparation on a schedule, that
arrangement is a routine in the specification's sense (§23.9); the meeting
itself is not.

## 11. Questions to check a set-up against

1. Can every key result name its source, and is that source someone other than
   the one whose work it measures?
2. Is there a key result whose current value has never been filled? Why?
3. Is anything reported as a measure that is only what people said?
4. Can an owner see objectives, values and open decisions on one screen without
   asking?
5. Does every app list its features, its version and its readiness?
6. Do the objectives cover creating, communicating and customer success?
7. Is there an idea raised during the work that was neither taken into work,
   passed on, dated for later nor closed?

## 12. Not specified here

How readiness levels are calculated from the steps; the order of the second and
third reasons for sharing; how sharing by word of
mouth is counted when it leaves no trace; item types for objectives, key
results and measured values in the Keel reference implementation. These follow
from use.

---

© 2026 Valto Loikkanen. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
attribution to Valto Loikkanen / Entity Core. On EIOS, the specification wins.
