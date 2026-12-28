# EOS — Inference and language support

[Product entry point](../../../product/README.md) · [Decision index](../decisions.md)

## Component boundary

The [web client](web-flow.md) submits audio or text to the backend. Speech recognition returns a transcript; typed input bypasses recognition. The language model receives the transcript or input plus selected context, and returns structured proposals. The backend validates these, owns persistence and returns display data. Embeddings support semantic retrieval; they do not select session transitions. See [technology candidates](../stack.md) before choosing a provider and [data handling](privacy-identity.md) before designing temporary storage.

<a id="d09"></a>

## 09 · Where do the models run?

**Decision — an external provider, called through an API key.** The backend sends the transcript or typed text with the selected context and receives structured JSON. The key stays in the server environment and never reaches the browser or the repository. This replaces the earlier self-hosting decision (28 December 2026).

**Why:** the MVP should not depend on the owner’s hardware. The cost is that personal text leaves the machine. Before anyone enters real data, settle the provider’s retention and training terms, cross-border transfer rules and the consent text in the [contracts](../contracts.md#consent-and-deletion). Until then, use synthetic data. The provider and model are configuration, so they can change without affecting product behavior.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.

<a id="d10"></a>

## 10 · Which languages must work in the first release?

**Decision — Russian-first experience; accommodate Russian and English knowledge.** MVP users speak or type Russian and receive Russian instructions, visualizations and recommendations. Expert sources may already be in English. A manually prepared Russian practice may reference the original English source; there is no need to ship a second UI or translate sources live to demonstrate it.

**Why:** initial users are Russian-speaking, but limiting the methods library to Russian would exclude useful material. Longer term, support English interaction and cross-language retrieval: a Russian concern should be able to retrieve a relevant method sourced in English. Quality on actual Russian speech and bilingual material is a model selection criterion, not a measured result.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.
