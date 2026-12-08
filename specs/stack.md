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
| Semantic retrieval | pgvector, if needed |
| Deployment | Docker Compose (initial candidate) |

## Local AI inference

All AI inference must be self-hosted. External AI APIs are out of scope for personal data processing.

| Capability | Candidates | Scope |
|---|---|---|
| LLM inference runtime | Ollama, llama.cpp, vLLM | MVP |
| Speech recognition | Whisper, faster-whisper, whisper.cpp | MVP |
| Embedding models | Sentence Transformers | MVP or later |
| Inference service API | Python, FastAPI | MVP |
| Image processing / vision models | To be determined | Future |

Exact models, runtimes and hardware requirements remain open. Selection will depend on language support, structured output quality, available hardware and latency.

## Knowledge management

- Manually prepared, structured practice definitions for the MVP.
- Future: psychological and coaching knowledge bases with RAG, research engines and an expert review portal.
- Personal knowledge base and expert knowledge bases must remain logically isolated.
- A single PostgreSQL instance is an initial storage candidate; graph storage and retrieval design are not yet decided.

## Deferred infrastructure

No Kubernetes, dedicated graph database, separate vector database, message broker, general-purpose agent framework or universal UI builder is required by default for the MVP.

See [Overall System Architecture](architecture.md) for the logical component boundaries.

For how these technologies are used, see the [component guide](components/README.md).
