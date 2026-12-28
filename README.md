![EOS — Find clarity. Reclaim your focus.](product/design/assets/dawn.svg)

<h1 align="center">EOS · A quieter way to move forward</h1>

<p align="center">
  <strong>Personal reflection · Intentional action · Private by design</strong><br>
  Planning stage · Web MVP · Russian-first experience
</p>

<p align="center">
  <a href="#the-experience">Experience</a> ·
  <a href="#personal-intelligence">Personal intelligence</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#documentation">Documentation</a>
</p>

## Explore EOS

Start with the [one-page vision](product/strategy/vision.md) or [open the MVP walkthrough](product/docs/README.md). The first screen [runs locally](product/prototype/README.md). The slides show the rest of the planned experience.

```text
eos/
├── product/           what we build and why
│   ├── strategy/      vision, strategy, jobs to be done, alternatives, Lean Canvas
│   ├── research/      interviews, segmentation, competitors
│   ├── design/        interaction research, visual references
│   ├── prototype/     first screen, runs locally
│   └── docs/          presentations, lectures, research instruments
└── application/       how we build it
    └── spec/          architecture, contracts, plan, components
```

| Area | What to open |
| --- | --- |
| [Product](product/README.md) | Audience, problems, solution and MVP |
| [Strategy](product/strategy/) | Vision, positioning, metrics, Lean Canvas and jobs to be done |
| [Research](product/research/README.md) | Three interview cases, segmentation and competitor analysis |
| [Design](product/design/README.md) | Interaction research, visual references and accessibility |
| [Prototype](product/prototype/README.md) | First screen, launch command and expected result |
| [Documents](product/docs/README.md) | Presentations, pitch, illustrations and research instruments |
| [Specification](application/spec/README.md) | Architecture, plan, decisions and component contracts |

## Vision

Named after the Greek goddess of dawn, EOS is a personal web application designed for moments when everything feels important at once. It gives you somewhere to pause, put your thoughts into words, and decide what deserves your attention.

The goal is not to help you do more. It is to help you make a decision you understand and own — whether that means taking a small step or protecting an evening for yourself.

### The problem

People with demanding careers and responsibilities outside work often face three related challenges:

| Situation | What EOS is designed to offer |
|---|---|
| Work continues beyond the planned end of the day. | Capture a commitment and decide what genuinely cannot wait. |
| Work is over, but the mind is still there. | Make space for an unresolved thought without keeping it in working memory. |
| There is time for a personal goal, but little energy to start. | Find one manageable action, or make a deliberate choice to rest. |

EOS bridges reflection and planning through shared personal context, instead of asking users to maintain a separate diary and task manager.

## The experience

A session consists of five planned screens. Users can skip a practice or stop whenever they have received enough value.

```mermaid
flowchart LR
    A["01 · Check in"] --> B["02 · Regain focus"] --> C["03 · Reflect"] --> D["04 · Explore priorities"] --> E["05 · Choose a step"]
    A -. Skip practice .-> C
    E -. Return visit .-> A
    classDef dawn fill:#302b48,color:#fff5ee,stroke:#b8a4d3,stroke-width:2px;
    class A,B,C,D,E dawn;
```

| Screen | Planned interaction |
|---|---|
| **01 · Check in** | Show how ready you are to talk, using a short question or a simple visual. |
| **02 · Regain focus** | Follow an optional, prepared grounding or focus exercise. |
| **03 · Reflect** | Speak or write freely; clarify the situation when needed. |
| **04 · Explore priorities** | Review and edit a visual overview of life areas and commitments. |
| **05 · Choose a step** | Consider one suggested action, revise it, accept it, or stop. |

For example, an unfinished document can keep someone mentally at work during dinner. EOS might ask what would happen if the revision waited until tomorrow. If the concern is forgetting, recording one note may be enough. If the deadline is real, the user can choose when to return to it.

### Planned core capabilities

- **Guided practices:** a small, manually prepared library of exercises, with optional feedback.
- **Voice and text:** speech transcription, editable input and focused clarifying questions.
- **Visual priorities:** a Wheel of Life and priority list populated from structured, editable context.
- **Action recommendations:** one manageable suggestion supported by a selected coaching method and the user's own account.
- **Continuity:** recall the previous stopping point, then ask what matters today before resurfacing earlier goals.

## Personal intelligence

EOS is designed to remember the reasons behind a decision, not just the decision itself. The user remains the authority on what their reflection means.

```mermaid
flowchart TD
    A["Voice or text reflection"] --> B["Validated structured context"]
    B --> C["Personal memory: current state + history"]
    C --> D["Relevant context on a return visit"]
    D --> E["User reviews, corrects or updates"]
    E --> C
    classDef dawn fill:#302b48,color:#fff5ee,stroke:#b8a4d3,stroke-width:2px;
    class A,B,C,D,E dawn;
```

The target memory model preserves original text, structured personal knowledge and its evolution over time. Corrections and deletions must propagate to derived records and retrieval. A suggested action is not a user decision until accepted.

See [Personal memory](application/spec/components/personal-memory.md) and [Retrieval](application/spec/components/retrieval.md).

## Architecture

The MVP is a responsive web application with a modular backend, model access through a provider API and a persistent personal record. The following diagram shows intended responsibilities, not deployed services or a mandatory microservice topology.

```mermaid
flowchart TB
    UI["Responsive web app · React"] --> API["Application core · FastAPI"]
    API --> FLOW["Session flow and validation"]
    FLOW --> RET["Context retrieval"]
    RET --> KB["Prepared practice and coaching library"]
    RET <--> DB["Personal memory · PostgreSQL"]
    FLOW <--> AI["Model provider API"]
    AI --> STT["Speech recognition"]
    AI --> LLM["Language model"]
    classDef dawn fill:#302b48,color:#fff5ee,stroke:#b8a4d3,stroke-width:2px;
    class UI,API,FLOW,RET,KB,DB,AI,STT,LLM dawn;
```

The application controls navigation, selects available methods, assembles context and validates model output. Models produce structured proposals rather than controlling the UI or writing directly to storage. Future research engines and expert portals are outside the initial implementation.

See the [overall architecture](application/spec/architecture.md) and [component guide](application/spec/components/README.md).

## Privacy by design

These are **design requirements**, not yet verified implementations:

- Speech and text go to an external model provider through the backend. The API key stays on the server, and the user is told before the first request.
- Until the provider terms and consent are settled, demonstrations use synthetic data only.
- Audio is transient and deleted after successful transcription.
- Personal records belong to one persistent local identity in the MVP.
- The user can review, correct and delete personal information.
- The unauthenticated demo is local-only. Hosted multi-user access needs authentication and isolation.

The public repository contains project documentation, not private user sessions. See [Privacy and identity](application/spec/components/privacy-identity.md).

## Technology stack

| Layer | Proposed tools | Purpose |
|---|---|---|
| Frontend | React · TypeScript · Vite | Responsive, predefined screens |
| Visual experience | CSS/SVG · Recharts | Exercises and priority views |
| Backend | Python · FastAPI · Pydantic | Session orchestration and validated contracts |
| Persistence | PostgreSQL · SQLAlchemy · Alembic | Personal context and history |
| Language model | Provider API, model to be chosen | Structured interpretation and suggestions |
| Speech recognition | Provider API, model to be chosen | Transcription |
| Retrieval | Deterministic retrieval; pgvector if needed | Relevant personal and method context |

These are proposed technologies; the provider and exact models remain open. See the [technology stack](application/spec/stack.md).

## Roadmap

| Stage | Focus | Status |
|---|---|---|
| 01 · MVP | One local user, five screens, reflection and return visit | Planned |
| 02 · Growing MVP | Authenticated users, expanded knowledge and personalization | Future |
| 03 · Mature product | Expert knowledge, richer personal intelligence and scalable infrastructure | Future |

The initial milestone should validate whether a session helps users find clarity, whether a suggested step feels manageable, and whether returning takes less effort because context survives.

See the [detailed capability roadmap](application/spec/roadmap.md).

## Documentation

| Document | What it covers |
|---|---|
| [Product description](product/README.md) | Vision, audience, user problems and MVP |
| [Architecture](application/spec/architecture.md) | Logical system design |
| [Technology stack](application/spec/stack.md) | Technology candidates and open choices |
| [Roadmap](application/spec/roadmap.md) | Scope and development stages |
| [MVP plan](application/spec/plan.md) | Scenario, key dependency and first steps (in Russian) |
| [Contracts](application/spec/contracts.md) | Data, model output, errors and safety |
| [Decision index](application/spec/decisions.md) | Agreed design decisions and rationale |
| [Component guide](application/spec/components/README.md) | Navigation across system boundaries |
| [Personal memory](application/spec/components/personal-memory.md) | Recall, history and structured knowledge |
| [Retrieval](application/spec/components/retrieval.md) | Context assembly and source selection |
| [Practice library](application/spec/components/practice-library.md) | Prepared methods and publication boundaries |
| [Inference](application/spec/components/inference.md) | Speech, language and model processing |
| [Web flow](application/spec/components/web-flow.md) | Screen responsibilities and session transitions |
| [Privacy and identity](application/spec/components/privacy-identity.md) | Data lifecycle and local access |

## Project status

EOS is in the planning stage. The repository contains a [runnable first screen](product/prototype/README.md) without a model or saved data. The initial experience will be in Russian; the technical documentation is in English.

EOS is a reflection and personal organization tool, not a substitute for professional mental health care.

---

<p align="center"><em>Make space for what matters.</em></p>
