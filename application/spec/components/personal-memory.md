# EOS — Personal memory and retrospectives

[Product entry point](../../../product/README.md) · [Decision index](../decisions.md)

## Component boundary

The [session backend](web-flow.md) submits the current account and its source text for extraction. Keep the current entities and links traceable to that account; [retrieval](retrieval.md) reads this model, and the editable view writes corrections back. Never turn a recommendation into a decision until the person accepts it. Retrospectives use the same history later, rather than a second diary. Apply the [data lifecycle](privacy-identity.md) to all these representations.

<a id="d01"></a>

## 01 · Who maintains a user's personal knowledge base?

**Decision — EOS maintains it automatically.** With personal memory enabled, a person speaks or writes normally. EOS extracts concerns, thoughts, tasks, commitments, goals, values and relationships. The person need not know that a knowledge base exists, review each extraction, or maintain a second planner. They encounter their information through exercises, editable views and suggestions; they can correct or delete it there.

**Why not ask for confirmation every time?** The intended user often arrives with little energy. Requiring them to curate a database would recreate the problem EOS is meant to solve. Automatic capture does not make every inference a fact. “I work late” and “I want to spend evenings with my family” are statements; “work conflicts with family time” is a hypothesis. Keep the distinction and the supporting source so an interpretation can be challenged without discarding the user's words.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.

<a id="d02"></a>

## 02 · When should EOS bring back a past intention?

**Decision — use context-aware proactive recall.** Retain long-term intentions even when the user has not mentioned them for months. Periodically reconsider neglected goals and bring one up when it fits the person's current circumstances and intentions. Neither wait for the person to repeat the topic nor resurface old commitments simply because a timer expired.

**Why:** frequency of mention measures attention, not importance. A month spent talking about work does not mean playing guitar stopped mattering. If the person says an evening has opened up, EOS can ask whether they want to revisit guitar, not add practice to their to-do list. If the person needs rest, the same remembered goal need not appear. Cadence and relevance thresholds were not chosen.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.

<a id="d03"></a>

## 03 · Keep a current snapshot, a history, or both?

**Decision — keep both current knowledge and its evolution.** A new statement updates the current picture without silently replacing the history of what the person wanted, deferred or decided. Preserve source text and the context of changes, subject to deletion (decision 13). For example, “I have no energy to look for a job now” may postpone a search; it does not retract the original career goal.

**Why:** a snapshot cannot explain why a decision changed. A transcript archive alone makes it hard to establish what is current. **MVP:** accumulate history and support return visits. **Later:** a Personal Retrospective Engine can examine sequences of changes for recurring situations, revisited goals and shifts in priorities. A digest might point to several occasions when work intruded on family time and invite reflection. Such a pattern must be grounded in prior entries, not presented as a psychological diagnosis. Expanded digests are a candidate for Premium, not a gate on basic recall or a billing feature for the demo.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.

<a id="d04"></a>

## 04 · Which representation supports that memory?

**Decision — a hybrid personal knowledge base from the start.** Keep source documents (entered text and transcripts), structured entities and explicit relationships, their history, and a semantic index for retrieving relevant material. A suggested priority can refer back to a source; several visualizations can use the same entities without becoming separate stores of truth.

**Alternatives:** document-only retrieval preserves wording but makes editing a commitment and tracking its relationships awkward. A graph alone does not replace the original wording or semantic retrieval. A graph-shaped model does not require a separate graph database. **Implementation direction:** one PostgreSQL database, with records for entities, relationships and history; JSONB and pgvector were proposed for documents and vectors. The logical approach is settled; the schema, indexing strategy and embedding model are not.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.
