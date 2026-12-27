# EOS — Product Roadmap

## Development stages

| Stage | Objective | Deployment |
|---|---|---|
| MVP | Validate the complete personal reflection and recommendation journey | Local application on the founder's computer, self-hosted inference, one local account |
| Growing MVP | Validate the product with multiple users and expand its knowledge and personalization capabilities | Provider-hosted infrastructure with self-hosted inference and authenticated accounts |
| Mature Product | Expand expert knowledge, personal intelligence and adaptive experiences | Independently scalable application, storage and inference infrastructure |

## Capability roadmap

A checkmark indicates planned availability by that stage, not completed implementation.

| Capability | MVP | Growing MVP | Mature Product |
|---|:---:|:---:|:---:|
| Five core user pages | ✓ | ✓ | ✓ |
| Responsive web interface | ✓ | ✓ | ✓ |
| Russian-language interface | ✓ | ✓ | ✓ |
| English-language interface | — | ✓ | ✓ |
| Self-hosted LLM inference | ✓ | ✓ | ✓ |
| Self-hosted speech recognition | ✓ | ✓ | ✓ |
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
- Application, database and inference run on the founder's computer. No external AI APIs process personal information.
- Russian is the initial user-facing language; the architecture accommodates English-language sources and future bilingual interaction.
- Five predefined pages, application-driven navigation, manually implemented exercises and visualizations, and deterministic context retrieval.
- Preserve structured personal knowledge, source text and its evolution across visits. Delete audio after successful transcription.
- Automated research, expert portals, retrospective analytics and dynamic interface generation remain outside the initial implementation.

See [Architecture](architecture.md) and [Proposed Technology Stack](stack.md).
