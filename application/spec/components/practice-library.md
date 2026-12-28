# EOS — Practice definitions, research and publication

[Product entry point](../../../product/README.md) · [Decision index](../decisions.md)

## Component boundary

Two collections share a publication boundary: psychology supplies exercises to the practice page; coaching supplies methods to the visualization and recommendation pages. A versioned card ties sources and limits to inputs, steps, outputs and supported UI. The [retrieval layer](retrieval.md) consumes published versions only. Research drafts cannot enter a session through semantic search. [Practice feedback](web-flow.md) can affect personal selection immediately; aggregate product signals can inform editorial work without granting researchers access to personal memory.

<a id="d06"></a>

## 06 · Is a practice a reference text or an executable instruction?

**Decision — it is both, but its MVP interface is written by hand.** The knowledge part describes purpose, source, applicability and limits. The execution part describes required inputs, steps, allowed presentation, expected output and completion. For a breathing exercise the result is a guided interaction; for the Wheel of Life it is a view based on the user's own assessment. The LLM should not improvise either a new exercise or a satisfaction score.

**MVP:** manually prepare the cards, code the sequence and build the interface for each practice. No generic execution engine. **Mature product:** at authoring time, a model may compose a scenario once from available UI components. Review it, publish a version, and reuse it across sessions. This differs from generating a new exercise or arbitrary UI code while a person is using it. Card IDs, JSON schemas and a configuration language were discussion examples, not adopted contracts.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.

<a id="d07"></a>

## 07 · What drives research and updates to the libraries?

**Decision — combine regular editorial work with a user feedback loop.** The team keeps adding and reassessing practices independently of user requests. Periodically ask whether current practices suit the person and whether they want to try something new. Personal feedback can improve that user's next selection. Aggregated product feedback can identify gaps for targeted research alongside regular discovery and reassessment of sources.

**Why:** repeated skips can justify investigating alternatives, not concluding a method is ineffective or unsafe. The research process uses public sources and aggregated signals, not personal reflections, transcripts or direct access to personal memory. **MVP:** simple practice feedback; no automated research pipeline. **Later:** discover sources, collect references, extract candidate cards, assess limitations and duplicates, then submit to review. A shared implementation for psychological and coaching research was suggested; separate deployment units were not decided.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.

<a id="d08"></a>

## 08 · When does a practice become available to users?

**MVP decision (28 December 2026).** Use exercises from published international guidance and adapt them without adding new techniques. Each card names its source. The expert workflow below applies from the Growing MVP.

**Growing MVP decision — expert acceptance precedes implementation; validate the actual implementation again.** The sequence is: candidate with sources → domain expert review → team feasibility assessment → implementation → expert and technical validation of the implemented experience → publication. A professionally approved card is a candidate for development, not a published practice. If the interface cannot faithfully deliver it, leave it unpublished or revise it and review again.

**Why not a single approval?** A sound method can be translated into a misleading exercise, while a polished interface cannot establish professional validity. Only published versions are available for selection. **Later tooling:** an expert portal can support separate psychology and coaching workspaces, source inspection, revision, rejection, approval, versioning and archival. The MVP's manual workflow does not require building that portal.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.

<a id="mvp-practices"></a>

## MVP practices

| | Calm breathing | Grounding |
|---|---|---|
| Offered when | The user chooses to calm down first | Thoughts keep pulling the user away |
| Steps | Sit, stand or lie comfortably. Breathe in gently through the nose, counting up to 5 if comfortable. Breathe out through the mouth, counting the same way. Do not force the breath. | Notice how you feel and what you are thinking. Breathe out slowly, stretch, press your feet into the floor. Notice what you can see, hear, smell and touch. |
| Length | The source suggests at least 5 minutes. The user can stop at any point. | No fixed length in this version |
| Screen | A circle expands and contracts with the count | One instruction at a time |
| If it feels worse | Slow down or stop. WHO notes that breathing too hard or too fast can cause dizziness or panic. | Stop and go to the next screen |
| Source | [NHS, Breathing exercises for stress](https://www.nhs.uk/mental-health/self-help/guides-tools-and-activities/breathing-exercises-for-stress/) | [WHO, Doing What Matters in Times of Stress](https://www.who.int/publications/i/item/9789240003927), Part 1 |

Sound is optional background audio. It is off until the user turns it on, has its own volume control and never carries an instruction that is missing from the screen. Tracks must have a license that allows use in the product.

The WHO guide is licensed CC BY-NC-SA 3.0 IGO. Write our own instructions and do not copy its text or illustrations into a commercial product without checking the terms.
