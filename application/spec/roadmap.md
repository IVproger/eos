# EOS — Product Roadmap

## Development stages

| Stage | Objective | Deployment |
|---|---|---|
| MVP | Validate the complete personal reflection and recommendation journey | Local application, external model provider API, one local account |
| Growing MVP | Validate the product with multiple users and expand its knowledge and personalization capabilities | Provider-hosted application, external model provider API and authenticated accounts |
| Mature Product | Expand expert knowledge, personal intelligence and adaptive experiences | Independently scalable application and storage; inference hosting reviewed against cost and privacy |

## Capability roadmap

A checkmark indicates planned availability by that stage, not completed implementation.

| Capability | MVP | Growing MVP | Mature Product |
|---|:---:|:---:|:---:|
| Five core user pages | ✓ | ✓ | ✓ |
| Responsive web interface | ✓ | ✓ | ✓ |
| Russian-language interface | ✓ | ✓ | ✓ |
| English-language interface | — | ✓ | ✓ |
| LLM through a provider API | ✓ | ✓ | ✓ |
| Speech recognition through a provider API | ✓ | ✓ | ✓ |
| Hybrid personal knowledge base | ✓ | ✓ | ✓ |
| Automatic knowledge accumulation | ✓ | ✓ | ✓ |
| Temporal knowledge history | ✓ | ✓ | ✓ |
| Deterministic RAG | ✓ | ✓ | ✓ |
| Context-aware recall of past goals | ✓ | ✓ | ✓ |
| 2–3 manually implemented psychological practices | ✓ | ✓ | ✓ |
| 1–2 manually implemented coaching methods | ✓ | ✓ | ✓ |
| Wheel of Life and priority list | ✓ | ✓ | ✓ |
| Personalized next-step recommendation | ✓ | ✓ | ✓ |
| Practice feedback | ✓ | ✓ | ✓ |
| Persistent local user identity | ✓ | ✓ | ✓ |
| Multi-user authentication and account isolation | — | ✓ | ✓ |
| Hybrid RAG orchestration | — | ✓ | ✓ |
| Hybrid user flow orchestration | — | ✓ | ✓ |
| Research engines | — | ✓ | ✓ |
| Expert review portal | — | ✓ | ✓ |
| Expert knowledge bases with RAG | — | ✓ | ✓ |
| Product feedback-driven research | — | ✓ | ✓ |
| Personal retrospective engine | — | ✓ | ✓ |
| Premium personal digests | — | ✓ | ✓ |
| Experimental dynamic UI generation | — | — | ✓ |
| Image processing | — | — | ✓ |

## MVP boundaries

- One persistent local demonstration account; all personal records are associated with a user identifier to prepare for future multi-user support.
- No registration, login, password recovery or multi-user functionality. The unauthenticated application is accessible only locally.
- The application and database run locally. Models are called through a provider API, with synthetic data only until provider terms and consent are settled.
- Russian is the initial user-facing language; the architecture accommodates English-language sources and future bilingual interaction.
- Five predefined pages, application-driven navigation, manually implemented exercises and visualizations, and deterministic context retrieval.
- Preserve structured personal knowledge, source text and its evolution across visits. Delete audio after successful transcription.
- Automated research, expert portals, retrospective analytics and dynamic interface generation remain outside the initial implementation.

Build order within the MVP is in the [plan](plan.md). See [Architecture](architecture.md) and [Proposed Technology Stack](stack.md).
