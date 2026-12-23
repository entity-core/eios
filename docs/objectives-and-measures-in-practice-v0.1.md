# Objectives and Measures in Practice v0.1

`Status: draft v0.1 (2026-12-23) for maintainer review; not adopted`
`Concept by Valto Loikkanen, December 2026`
`Follows: specification v1.5` `Relates to: spec §8.5, §8.6, §21.5, §22, §23.8` `License: CC BY 4.0`

**Objectives say where the entity wants to be. Measures say, from what people
actually do, whether it is getting there.** This document describes how an
entity uses objectives, key results and measures day to day when agents keep
the records. It adds practice to the chain the specification already defines
(§8.6); it changes nothing in the specification.

Two skills carry the working method: [Objectives and key results](skills/okrs/SKILL.md)
and [Measuring value from behaviour](skills/measuring-value/SKILL.md).

## 1. Where this comes from

The practice was first used by a company for several years with people keeping
every record: objectives, key results, initiatives, milestones, the smallest
complete units of product, tasks, iterations and the ideas that came up along
the way, each a record linked to the next. Two things were learned.

- **The linked structure is sound.** It forces all information to be logically
  connected, so anything can be found and nothing floats free. Every part of it
  proved itself in use.
- **Keeping it by hand is too much for people.** Reporting competed with the
  work itself. One interface could not serve everyone: people deep in the
  detail valued the granularity, people steering at the top struggled with it.
  Getting information in, and getting it out again easily, was the limit, not
  the model.

With agents this limit largely goes away, and that is what makes the full
structure usable:

- Agents write the records as part of the work. Nobody reports separately.
- A few standing views are kept current for each kind of reader. For an owner:
  the objectives, the key result values, and what needs a decision.
- Everything deeper is asked for when it is needed, in whatever form helps.

## 2. The chain

The specification gives the levels: purpose, vision, mission, strategy, the
roadmap with its objectives and key results, projects and processes, their
measures, and the work with its evidence (§8.3, §8.6). In practice the lower
part reads:

**roadmap → objective → key result → initiative or project → app or service →
feature → task → iteration → result**

- The **roadmap** that matters most is the entity's apps and services, each by
  **version** and **readiness** (section 6).
- An **initiative** is the size of a project or a milestone, never the size of
  a key result.
- A **feature** is the smallest complete unit of what the entity offers: an
  ability that can be understood, used and judged by itself. Earlier practice
  used the user story for this. A capability documented as a Capability
  Requirements Document (CRD) is a more exact form of the same unit and suits
  software that agents build and change continuously.
- An **iteration** records what was made, what feedback is asked and who is
  next.
- A **discovery** is an idea that came up during the work. It is parked for
  assessment, not built at once.
- A **milestone** is a time-boxed target of ambition: how many features, in
  which apps, to which version and readiness, by when. It scopes the work. It
  is not the measure.

Direction runs from the roadmap to the objectives to the projects, not the
other way. Objectives are for what is new or changing; work that already flows
well needs none. They stay few enough to remember.

## 3. Three strands

An entity creates things (**what**), communicates about them effectively and
accurately (**to whom**), to make its customers successful (**why**).

The third strand is the measure of all the effort, and the reason the entity
earns its right to exist, together with everyone who makes it work, agents
included. When objectives are set, no strand is left out. In the earlier use
the objectives were written by one part of the organization and reflected that
part too much.

## 4. A key result is complete only with its definition

| Field | Note |
| --- | --- |
| What is measured | One measure |
| Start value, target value, by when | Without these three there is nothing to calculate |
| Source of the current value | A named system or person; not the agent or person whose work is being measured |
| What moves it | The measured value only; or completed work also counts; or learning is the result. It depends on the work and is decided when the key result is defined |
| How the result is judged | The written rule, and who gives the final judgment |
| Lead | One person or agent |

Three rules follow.

- **No key result on a measure without a source.** Until the source is
  connected, the key result is to connect it and take a baseline. Otherwise the
  values stay empty, as they did in the earlier use.
- **Progress** is (current − start) ÷ (target − start), kept between 0% and
  100%. It also works for a measure that should go down. Linked work is shown
  beside the value and moves it only where the key result says so.
- **The "how" may be written at more than one level:** on the key result as
  example initiatives, and in the work beneath it.

## 5. Customer success, measured from behaviour

Customer success is, in the end: **usage** (how often, how much), **continuing
to pay**, and the value people experience, **seen in what they do**.

**Measure behaviour. Do not ask opinions.** How people react to what is
promised, how they move through the steps, their usage and their paying are
measures. Likes, comments and what people say are **signals**: worth
collecting, never reported as measures.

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

**Sharing is the highest sign of value.** A share is recorded with three things:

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

- **Version** counts what an app holds: its features.
- **Readiness** says how well those features deliver: how far people move
  through the steps, and how well promise and experience match. A feature whose
  users keep using it, pay and share it is at its most ready.

Version plus readiness is the roadmap measure. **Ending or repackaging an app**
is a normal outcome of a review when high readiness is not worth pursuing
against other opportunities. The owners decide it.

## 7. Who decides, who judges

Owners decide objectives, key results, targets and the measures that count
(the entity's decision rules, spec §23.8). A result may be judged from
documentation or a skill that says how such results are judged, so owners are
not the only ones who judge; the **final judgment is itself a decision** under
the entity's decision rules. Tracking, taking a baseline and laying out views
are working choices of whoever does the work.

## 8. Words for people outside

The internal words of this practice are not used with customers. An entity
keeps a short table and every text for outside follows it. For example:

| Internal | Said outside |
| --- | --- |
| capability, CRD | feature |
| value proposition | benefit: what is in it for them |
| maturity | readiness |
| funnel | the steps: heard of it, tried it, uses it, pays for it |

## 9. Conformance questions

1. Can every key result name its source, and is that source someone other than
   the one whose work it measures?
2. Is there a key result whose current value has never been filled? Why?
3. Is anything reported as a measure that is only what people said?
4. Can an owner see objectives, values and open decisions on one screen without
   asking?
5. Does every app list its features, its version and its readiness?
6. Do the objectives cover all three strands?

## 10. Not specified here

How readiness levels are calculated from the steps; how sharing by word of
mouth is counted when it leaves no trace; item types for objectives, key
results and measured values in the Keel reference implementation. These follow
from use.
