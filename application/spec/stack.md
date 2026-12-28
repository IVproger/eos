# EOS — Proposed Technology Stack

**Status:** Preliminary discussion draft (v0.1). Technologies are candidates unless explicitly stated as requirements.

## Frontend

| Component | Proposed technology |
|---|---|
| Web application | React, TypeScript, Vite |
| Page navigation | React Router |
| Responsive layout | CSS / Tailwind CSS |
| Practice animations | CSS / SVG |
| Visualizations | Recharts |
| Voice recording | Browser MediaRecorder API |
| Screen configuration validation | Zod |
| Session state | React Context |

## Backend and storage

| Component | Proposed technology |
|---|---|
| Application backend | Python, FastAPI |
| API contracts | REST, JSON, HTTPS |
| Structured output validation | Pydantic, JSON Schema |
| Primary database | PostgreSQL |
| Database access and migrations | SQLAlchemy, Alembic |
| Semantic retrieval | pgvector |
| Deployment | Docker Compose (initial candidate) |

## AI inference

Models are called through a provider API with a key held on the server. Self-hosting is outside the MVP.

| Capability | Candidates | Scope |
|---|---|---|
| Language model | Provider API, structured JSON output | MVP |
| Speech recognition | Provider API | MVP |
| Embedding models | Provider API | MVP, after the text scenario works |
| Image processing / vision models | To be determined | Future |

The provider and models remain open. Selection depends on Russian language quality, valid structured output, latency, price and data-processing terms.

## Knowledge management

- Manually prepared, structured practice definitions for the MVP.
- Future: psychological and coaching knowledge bases with RAG, research engines and an expert review portal.
- Personal knowledge base and expert knowledge bases must remain logically isolated.
- A single PostgreSQL instance is an initial storage candidate; graph storage and retrieval design are not yet decided.

## Deferred infrastructure

No Kubernetes, dedicated graph database, separate vector database, message broker, general-purpose agent framework or universal UI builder is required by default for the MVP.

See [Overall System Architecture](architecture.md) for the logical component boundaries.

For how these technologies are used, see the [component guide](components/README.md).
