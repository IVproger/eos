# EOS — Product Description

[One-page vision](strategy/vision.md) · [Strategy and metrics](strategy/strategy.md) · [Lean Canvas](strategy/lean-canvas.xlsx) · [JTBD](strategy/jtbd.md) · [Alternatives](strategy/alternatives.md)

## Product overview

EOS is a personal web app for people who carry several responsibilities at once and sometimes lose sight of what deserves their attention. It gives them a place to pause, put what is on their mind into words, and decide what they feel ready to do. Across visits, EOS maintains a personal record of their concerns, commitments, and goals, so they can return to an important thought without having to reconstruct the conversation that led to it.

## Target users and segments

The working audience is professionals roughly **25–50 years old** who have established careers and commitments outside work. Colleagues rely on their decisions, several projects compete for their attention, and much of what they are responsible for is difficult to delegate. Outside work, they may be raising a family, caring for relatives, pursuing personal projects, or trying to protect time for interests they value.

The initial segments are drawn from large technology companies that develop their own products.

| Segment | What they are responsible for | Where demands compete |
|---|---|---|
| **Engineering team leads** | Technical decisions and the work of a team of 5–12 developers | They write or review code while guiding colleagues and coordinating with at least two other teams or departments. |
| **Mid-level and senior product managers** | A digital product or product area supported by a development team | They set priorities and reconcile requests from engineering, design, analytics, and business stakeholders. |
| **Mid-level and senior IT project managers** | Delivery across two or more teams or departments | They manage deadlines, dependencies, and changes while keeping teams, clients, and leadership aligned. |

Engineering team leads are the first segment identified for problem interviews. The broader audience includes experienced specialists and managers in fields such as finance, accounting, law, and construction who face a similar combination of professional and personal demands.

## Problems EOS addresses

The product focuses on three recurring situations identified in the Lean Canvas. Each has a different cost to the person experiencing it.

- **Working beyond the planned end of the day.** A person could leave a task until tomorrow, yet keeps working because an unfinished commitment feels risky. They may fear forgetting a detail, disappointing someone, or losing control of a deadline. An evening intended for rest or family becomes an extension of the workday.
- **Leaving work physically while remaining there mentally.** The laptop is closed, but a pending decision keeps resurfacing over dinner, during a conversation, or while reading. The person loses attention even though they have set aside time for something they care about.
- **Having time for a personal goal but too little energy to start.** Someone has already decided they want to play an instrument, exercise, or work on a personal project. After a demanding day, even that chosen activity feels like one more obligation. Repeated postponement gradually pushes it out of their life.

Competing deadlines, frequent changes of focus, uncertainty about priorities, fatigue, and fear of letting others down can all contribute. A further difficulty cuts across the three situations: keeping a journal or planner useful takes regular effort. After a difficult week, catching up on entries, reviewing old tasks, and deciding what still matters can feel like a project in itself.

## Solution

EOS supports three activities. Each offers value on its own, and the user can skip a stage or end a session whenever they choose.

1. **Regain focus.** Someone who finds it hard to explain how they feel can select a simple visual option. Someone ready to talk can describe their state directly. EOS then offers a short, prepared practice, such as following a visual breathing cue or directing attention to the immediate surroundings.
2. **Make sense of the situation.** The user speaks or writes freely. EOS turns the account into an editable visual map of areas such as work, family, health, and personal interests. The map shows commitments alongside the reasons they matter. Where two priorities conflict, EOS asks a focused question to clarify what is urgent, what can wait, and what the user wants to protect.
3. **Agree on one manageable step.** EOS suggests an action using the user’s account and a curated set of coaching and prioritization methods. The user can accept it, change it, or explain what the suggestion missed. Sometimes the useful decision is to do something now. Sometimes it is to record a commitment and give the rest of the evening to something else.

For example, a user wants to spend dinner with their daughter but keeps thinking about a promised document revision. EOS might ask, *“What would happen if you made the edit tomorrow?”* If the user is mainly afraid of forgetting a correction, saving a one-line note may be enough to let them enjoy dinner. If someone genuinely needs the document tonight, the user can choose a time to return to it. The answer changes the recommendation.

**On a return visit**, EOS briefly recalls where the last conversation ended and asks what matters today. The user can give a short voice or text update. Once the current situation is clear, EOS can bring back an earlier idea, explain why it mattered at the time, and ask whether to continue, postpone, or let it go.

## User value

The immediate value is relief: a person has somewhere to put what is weighing on them, even on a day when they have little energy to act. The practical value is a decision they understand and own. At dinner, that could mean knowing the correction is safely recorded and being able to listen to their daughter.

Over time, EOS aims to make personal organization easier to sustain. A brief conversation can update the person’s picture of their life, preserve a long-term goal through a busy period, and help them resume after a pause. The intended outcome is a stronger sense of control over where their attention goes, at work and outside it.

## How EOS differs from existing tools

Reflection and meditation apps offer familiar ways to pause and process an experience. Planners and task trackers give people a structure for managing commitments. EOS connects the two through **shared personal context**. A concern expressed during reflection can inform a practical decision, and the reason behind that decision remains available later. The user can move from “this is bothering me” to “this is what I want to do about it” without translating a journal entry into a separate task system or maintaining both histories.

## Architecture and proposed technology stack

**Start here:** this product description defines the user experience. Read the [overall architecture](../application/spec/architecture.md) for system boundaries, then the [technology stack](../application/spec/stack.md) for implementation choices and candidates. The architecture is a target, not a deployment checklist for the demo.

**Next level:** use the [component guide](../application/spec/components/README.md) for responsibilities and interactions, the [decision index](../application/spec/decisions.md) for rationale, and the [roadmap](../application/spec/roadmap.md) for delivery stages. Archived discussions are historical evidence, not implementation instructions.

### MVP component responsibilities

EOS is designed as a **responsive web application** for phones and computers. A modular backend connects the practice library, voice and text processing, and user-controlled memory.

| Component | Responsibility | Proposed MVP technology |
|---|---|---|
| Web interface | Presents the visual check-in and guided practices, accepts speech or text, and displays the editable map and suggested step. | React and TypeScript |
| Application backend | Manages sessions, retrieves prepared exercises and coaching methods, and coordinates updates to the user’s record. | Python and FastAPI |
| Speech and language processing | Transcribes speech. A language model applies the selected method to the user’s account and returns structured data for the map, clarifying questions, and suggested step. | Speech recognition and LLM from an external provider, called by the backend; validated JSON output |
| Personal memory | Stores user-specific reflections, priorities, decisions, and their relationships across visits. Supports review, correction, and deletion. | PostgreSQL with records scoped to one persistent local identity; no user login in the demo |

The practice library uses exercises prepared in advance from published professional guidance and research. The language model helps select and apply that material. The user remains the authority on what a reflection means and whether a suggested priority fits.

## First iteration (MVP)

The first version covers one complete session and a return visit. It includes a small library of visual practices, voice and text input, one editable map of life areas, one negotiable next step, and a brief follow-up using saved context.

The MVP should make it possible to observe three things: whether a user feels some relief or clarity after a session, whether a suggested step feels manageable when they want one, and whether returning after a pause takes less effort because EOS remembers what matters. A session that ends after a useful grounding exercise is a successful use of the product in its own right.
