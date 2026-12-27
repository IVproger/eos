# EOS — Decision index

Start at [product/README.md](../product/README.md) for product intent. The topic specifications below own the agreed decisions; the historical Russian transcript (not included in this repository) preserves the proposals, alternatives, examples and corrections that led to them. The [roadmap](roadmap.md) owns phase boundaries; the [stack](stack.md) lists candidates, not benchmarks.

| ID | Question and agreed decision | Archive (historical only) |
|---|---|---|
| 01 | [Who maintains a user's personal knowledge base?](components/personal-memory.md#d01) | Exchange 06 |
| 02 | [When should EOS bring back a past intention?](components/personal-memory.md#d02) | Exchange 07 |
| 03 | [Keep a current snapshot, a history, or both?](components/personal-memory.md#d03) | Exchange 08 |
| 04 | [Which representation supports that memory?](components/personal-memory.md#d04) | Exchange 09 |
| 05 | [Who controls retrieval from the three knowledge sources?](components/retrieval.md#d05) | Exchange 10 |
| 06 | [Is a practice a reference text or an executable instruction?](components/practice-library.md#d06) | Exchange 11 |
| 07 | [What drives research and updates to the libraries?](components/practice-library.md#d07) | Exchange 12 |
| 08 | [When does a practice become available to users?](components/practice-library.md#d08) | Exchange 13 |
| 09 | [What does “local inference” mean for EOS?](components/local-inference.md#d09) | Exchange 14 |
| 10 | [Which languages must work in the first release?](components/local-inference.md#d10) | Exchange 15 |
| 11 | [Who controls the route through a session?](components/web-flow.md#d11) | Exchange 16 |
| 12 | [Are screens generated dynamically?](components/web-flow.md#d12) | Exchange 17 |
| 13 | [Which original data should survive transcription?](components/privacy-identity.md#d13) | Exchange 18 |
| 14 | [Does a local demonstration need accounts and authorization?](components/privacy-identity.md#d14) | Exchange 19 |

## Archive — historical source index (not included)

- 01–05: architecture
- 06–10: memory and retrieval
- 11–13: practices and review
- 14–17: runtime and experience
- 18–21: privacy scope and records

## Handoff for technical specification work

- Use the [roadmap](roadmap.md) for phase boundaries. Research engines, an expert portal and retrospective digests are not dependencies of the local demonstration.
- Size and evaluate self-hosted speech, LLM and embedding candidates on the actual Mac. No runtime, model weights, latency target or benchmark result was approved in this discussion.
- Research and validate the specific 2–3 psychological exercises and 1–2 coaching methods. Breathing flower, moving focus points and sensory grounding were candidates, not an expert-reviewed catalog. Ikigai was discussed as a possible later view, not an MVP commitment.
- Specify the practice cards, personal data and retrieval contracts, consent and deletion behavior, and error paths. Use the decisions above as constraints; do not treat illustrative payloads or entity names from the discussion as final APIs.
