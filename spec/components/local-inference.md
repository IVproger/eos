# EOS — Local inference and language support

[Product entry point](../../product/README.md) · [Decision index](../decisions.md)

## Component boundary

The [web client](web-flow.md) submits audio or text to the backend. Speech recognition returns a transcript; typed input bypasses recognition. The language model receives the transcript or input plus selected context, and returns structured proposals. The backend validates these, owns persistence and returns display data. Embeddings support semantic retrieval; they do not select session transitions. See [technology candidates](../stack.md) before choosing runtimes and [data handling](privacy-identity.md) before designing temporary storage.

<a id="d09"></a>

## 09 · What does “local inference” mean for EOS?

**Decision — self-hosted, not on the end user's device.** For the demonstration, the browser app, backend, PostgreSQL and inference workloads all run on the product owner's Mac. The browser records input and presents the experience; the backend calls EOS-controlled inference for speech recognition and language processing. Personal input is not sent to an external AI API.

**Why:** the demonstration needs one controlled installation, not runtime support on every phone. Later EOS can rent provider infrastructure and run its own inference there. The internal API separates the location of inference from product behavior; it does not imply a GPU cluster or a particular runtime today. Hardware sizing, model choice, memory usage and latency remain unverified.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.

<a id="d10"></a>

## 10 · Which languages must work in the first release?

**Decision — Russian-first experience; accommodate Russian and English knowledge.** MVP users speak or type Russian and receive Russian instructions, visualizations and recommendations. Expert sources may already be in English. A manually prepared Russian practice may reference the original English source; there is no need to ship a second UI or translate sources live to demonstrate it.

**Why:** initial users are Russian-speaking, but limiting the methods library to Russian would exclude useful material. Longer term, support English interaction and cross-language retrieval: a Russian concern should be able to retrieve a relevant method sourced in English. Quality on actual Russian speech and bilingual material is a model selection criterion, not a measured result.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.
