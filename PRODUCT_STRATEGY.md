# EOS Product Strategy

## 1. Product vision

EOS reduces the mental effort of self-reflection and planning so that both can become a habit, even on an overloaded day. The point is not to get more done. It is to help people regain a sense of control without giving them another system to maintain.

### Target customers

People with demanding careers, responsibilities to others, and commitments and goals outside work. The initial segments are engineering team leads, product managers, and project managers in product technology companies. Engineering team leads are the first audience identified in the [Lean Canvas](docs/Lean%20Canvas.xlsx). The defining trait is responsibility, not job title or number of direct reports.

### Market opportunity

Reflection, coaching, and time management already have established formats, from courses and guided practices to dedicated apps. The opportunity is to make the benefits easier to access when people have the least capacity to maintain separate routines. Overload can show up as working late for fear of forgetting something, staying mentally at work after signing off, or having time for a personal goal but no energy left to start. These are different reasons to use EOS, not one required scenario.

### Positioning

EOS sits between mindfulness apps and planners. It helps people pause and notice how they are doing, get unfinished business out of their head, and keep the tasks and goals they bring to EOS up to date. They can see how an urgent commitment fits with longer-term goals and choose a manageable next step, defer it, or let it go. The user owns the decision.

Other products already combine elements of self-regulation and planning. The [comparison of alternatives](docs/research/Фактура%20EOS%20—%20аналоги.md) documents that overlap. Our hypothesis is that people will find it easier to go from overload to a decision, and to pick up where they left off without reconstructing the context. **10–15 minutes a day is a design budget, not a usage quota.**

**Decision rule for future features:** Does this make reflection or planning easier on a difficult day, or does it give the user more work to do?

## 2. Product goals and metrics

### Goal 1 — Build a regular practice

**Goal.** People return to EOS and to the parts of the practice they find useful. A session can include one, two, or all three stages; completing all three is not a goal in itself.

#### Cohort retention: what share came back?

EOS uses **Return On** (retention in a specific period). **Retention = distinct members of the starting cohort who performed the return action during the period ÷ all members of that cohort × 100%.** Any qualifying return in the period counts, not just the first one. Five visits by one person still count as one returning person. A return only *after* the period does not count; including it would answer a different question (*Return On or After*).

For EOS, a return means a **later session**: completing two stages in one visit is not a return to practice. Each view has its own starting event:

| View | Day 0: what puts a user in the cohort | What counts as a return | Illustrative D1 calculation |
|---|---|---|---|
| Overall retention | First opening of EOS | Opens EOS again | 30 of the 100 first-time openers return the next day: 30 ÷ 100 × 100% = **30%**. |
| Practice retention | First completion of any practice stage | Completes any stage again; it need not be the same one | 12 of the 40 first-time practitioners practise again the next day: 12 ÷ 40 × 100% = **30%**. |
| Stage retention | First completion of the specific stage | Completes that same stage again | 5 of the 20 first-time users of the review stage review again the next day: 5 ÷ 20 × 100% = **25%**. |

**EOS reporting windows.** Group users by the calendar date of their first qualifying event (Day 0), using the same reporting time zone for all events. D1 is the next calendar date, not necessarily 24 hours later. W1 and W4 are seven-day windows on days 7–13 and 28–34 after Day 0, not named calendar weeks. Include only cohorts whose full window has elapsed. When combining cohorts, divide the sum of returning users by the sum of eligible users; do not average cohort percentages.

#### Individual use: how long until the next visit?

For one person, report **elapsed time and frequency**, not a personal retention percentage. For the view being measured, take the timestamp of the first qualifying action in each distinct session. **Time to first return** is the second timestamp minus the first. **Return intervals** are the gaps between consecutive timestamps; their median describes the person's typical interval. With only one qualifying visit, report “no return observed yet,” not zero elapsed time.

*Illustrative practice history:* Monday 09:00 → Tuesday 11:00 → the following Monday 09:00. That is **three practice visits, two returns**. Time to first return: **26 hours**. The next interval is **142 hours**; the median of the two gaps is **84 hours**. In the cohort calculation above, this person counts once in **D1** (Tuesday) and once in **W1** (the following Monday, day 7). The 26 hours describe one person's timing; the **12 out of 40 = 30%** example describes the group's retention.

**Method references:** Amplitude documents [Return On vs. Return On or After and cohort denominators](https://amplitude.com/docs/analytics/charts/retention-analysis/retention-analysis-calculation), [calendar vs. elapsed-time windows](https://amplitude.com/docs/analytics/charts/retention-analysis/retention-analysis-time), and [usage intervals between successive events](https://amplitude.com/docs/analytics/charts/retention-analysis/retention-analysis-interpret-usage). EOS defines the qualifying events, session boundary for a return, and reporting windows above; these are product choices, not vendor defaults.

#### Frequency: practice days, stages, and combinations

A practice session includes at least one completed stage: **check in** (record how you are doing or complete an exercise), **review** (save a thought or task, or confirm or change a priority on the map), or **decide** (choose to act, defer, or decline). Track capture and map use separately within review. Count a stage at most once per session.

| Metric | Calculation |
|---|---|
| Practice days (0–7) | For each user, count distinct days with at least one completed stage in W4 after their first app opening. Report the distribution for the first-open cohort, including zero days. |
| Share of sessions containing a stage (%) | Sessions containing the stage ÷ all practice sessions in the same week × 100%. Calculate per user; the highest share identifies their most-used stage or stages. |
| Share of sessions with an exact combination (%) | Sessions with the exact set of stages ÷ all practice sessions in the same week × 100%. For a group, pool session counts: this describes a typical session, not a typical person. If there are no practice sessions, the share is undefined. |

*Example:* A person has five practice sessions on two days in W4. Three sessions include review, and two of those contain exactly review and decide. This is **2 practice days out of 7**, **60% review frequency** (3 ÷ 5), and **40% review + decide frequency** (2 ÷ 5). A session that also included a check-in would count for the review stage, but not for that exact combination.

### Goal 2 — Restore a sense of control over commitments

**Goal.** People see where a commitment fits among their priorities, judge its urgency, and feel able to decide whether to act, defer, or decline.

**Session Success Rate (%) = sessions with a “More control” response ÷ all sessions with a survey response × 100%.**

After a practice session, ask: “Compared with the start of this session, do you feel more in control of what to act on, what to put off, and what to let go?” Accept one optional response per session: *More control / No change / Less control*. Exclude unanswered prompts. Report the rate overall and by stage combination, alongside the number of prompts shown and answers received.

*Example:* The prompt is shown in 30 sessions, answered in 20, and 14 answers are “More control.” The success rate is **70% among responding sessions** (14 ÷ 20 × 100%), not 70% of all 30 prompted sessions.
