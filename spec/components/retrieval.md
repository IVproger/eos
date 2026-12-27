# EOS — Retrieval and context assembly

[Product entry point](../../product/README.md) · [Decision index](../decisions.md)

## Component boundary

The backend, not the browser or model, assembles each request. At check-in, combine available approved practices with relevant personal preferences; during the exercise, serve the selected instructions directly. For context input, retrieve relevant personal records; for visualization and the next step, combine personal records with the selected coaching method. Send this bounded context to [local inference](local-inference.md); validate the response before updating [memory](personal-memory.md) or presenting it. Missing knowledge is not permission to invent a rating, deadline or practice.

<a id="d05"></a>

## 05 · Who controls retrieval from the three knowledge sources?

**Decision — deterministic retrieval in MVP; hybrid retrieval later.** The application backend selects the sources and retrieval rules for each stage. The psychological library answers which approved exercise can be offered; the coaching library supplies a method; personal memory supplies context about this person. These are separate responsibilities even if storage is shared. In MVP the expert materials can be a handful of manually prepared cards: deterministic retrieval does not require three vector databases.

For example, the check-in can use available practices and personal preferences; a priority view can use a coaching method and current commitments. **Growing MVP:** the local LLM may request more context through bounded backend operations. The backend still enforces user isolation, source permissions and access to published practices only. We ruled out autonomous search during an MVP user session: predictable inputs, latency and failure behavior matter more for the demo.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.
