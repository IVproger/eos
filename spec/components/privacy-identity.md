# EOS — Data lifecycle and local identity

[Product entry point](../../product/README.md) · [Decision index](../decisions.md)

## Component boundary

One stable local owner spans sessions. Scope source text, entities, links, history, feedback and search results to that owner. Audio is transient input to [speech recognition](local-inference.md), not a permanent source record. A correction or deletion must be reflected in downstream views and retrieval, not merely hidden on screen. The future research portal reads editorial material and aggregate signals, never raw personal records. Local-only access is a deployment constraint, not authentication suitable for a hosted pilot.

<a id="d13"></a>

## 13 · Which original data should survive transcription?

**Decision — keep the transcript, delete the audio after successful transcription.** Compared with keeping both or adding an audio-retention setting, text supplies the source required by personal memory without creating a permanent voice archive. Speech is an input method; emotion or intonation analysis is not an MVP feature.

**Consequence:** deleting personal data has to account for linked derivatives, including extracted knowledge, relationships, vectors and history; the research subsystem must not retain a private copy. Transcription failure, temporary file expiry, backup expiry and detailed retention periods still need a technical policy. “Keep history” does not override a deletion request.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.

<a id="d14"></a>

## 14 · Does a local demonstration need accounts and authorization?

**Decision — one persistent local identity; multi-user-ready data, not a multi-user product.** Associate personal records with a user identifier and keep context between visits. Run the demonstration locally only. Do not implement registration, login, password recovery, account switching or public access.

**Why:** the demo validates the journey and memory, not account management. Explicit ownership prepares the data model for more users without pretending an identifier enforces access control. **Growing MVP:** authenticate users and enforce isolation before opening the service to multiple people. The diagram's authentication label describes that later system.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.
