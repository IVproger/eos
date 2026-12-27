# EOS — Component specifications

Read the [product](../../product/README.md), [architecture](../architecture.md) and [stack](../stack.md) first. Use the table to follow a responsibility across component boundaries. For decision rationale, use the [decision index](../decisions.md); the [roadmap](../roadmap.md) defines delivery stages.

| If the question is about… | Start here | Related boundary |
|---|---|---|
| What EOS remembers, how it changes, and when old intentions return | [Personal memory](personal-memory.md) | Retrieval reads it; user corrections and deletions must reach derived records. |
| Which sources the model sees at each stage | [Retrieval](retrieval.md) | The backend combines private context and published methods; the model has no unrestricted database access. |
| How a method becomes an exercise, view or recommendation | [Practice library and publication](practice-library.md) | Expert approval precedes implementation; validation of the implemented experience precedes publication. |
| Where speech, language and embeddings are processed | [Local inference and languages](local-inference.md) | The backend calls self-hosted models; the first user-facing experience is in Russian. |
| What the five pages do and who controls transitions | [Web flow and presentation](web-flow.md) | In MVP the app controls navigation and renders hand-built views from personal data. |
| Whose data is stored, what is deleted and how the demo is accessed | [Privacy and local identity](privacy-identity.md) | One local identity across visits; authentication is deferred, not implied by a user identifier. |
