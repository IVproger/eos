# EOS — Application flow and presentation

[Product entry point](../../../product/README.md) · [Decision index](../decisions.md)

## Component boundary

The application backend owns the session; the responsive client owns rendering, recording and interactions. Check-in yields a suggested practice ID or a skip. The practice page runs the hand-written exercise and accepts optional feedback or exit. Context input yields editable text or a transcript and, when needed, a clarification. The overview reads structured personal data and returns corrections; the next-step page offers one action with its reason and records the user’s response. On return, recall the prior stopping point and ask what matters now before resurfacing a goal. [Retrieval](retrieval.md) and [memory](personal-memory.md) serve these pages, not the reverse.

<a id="d11"></a>

## 11 · Who controls the route through a session?

**Decision — application-driven flow first; hybrid orchestration second.** The backend owns session state and allowed transitions. The five predefined pages are: (1) state check-in by a short question or visual choice, (2) optional psychological practice, (3) context input by text or voice, (4) editable visualization, and (5) one next step to accept, change, defer or decline. The session always opens with the check-in. It finds out whether the person wants to calm down first or is ready to talk, then opens the practice or goes straight to input. They describe a typical journey, not five mandatory gates. Finishing after a helpful exercise counts as a successful session.

**Why not an AI-driven route?** Interpreting a free-form account needs a model; moving between known pages or running a fixed exercise does not. Later the LLM may suggest a clarification, return to input or alternate route. The backend checks the transition; the user decides whether to take it.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.

<a id="d12"></a>

## 12 · Are screens generated dynamically?

**Decision — hand-built pages and visualizations through Growing MVP.** Personalize the **data**, not the layout. The Wheel of Life and priority list are the first proposed views; changes to goals, commitments or user-supplied ratings update their contents. An application-driven route can become more adaptive without generating UI.

**Correction made in discussion:** early automatic component composition was proposed but deferred by the product owner. Dynamic UI is a low-priority **mature-product experiment**: invite the user to try it, make participation optional and collect feedback. Do not design an MVP low-code builder or interpret the target diagram's “Screen Composition” as a requirement for one. The final default view and switching behavior were not settled.

**Archive (historical wording only):** proposal and alternatives · product owner response and follow-up.


## Responsive layout

Every screen works from 320 px phones to large monitors, in portrait and landscape. Text and spacing scale with the window. Nothing is cut off or scrolls sideways, and choices stack in one column on narrow screens. Text contrast is at least 4.5:1, every action works from the keyboard, and animation stops when the system asks for reduced motion.

Before accepting a screen, check it at 320×568, 375×812, 844×390, 768×1024, 1366×768 and 1920×1080. The [first screen](../../../product/prototype/README.md) is the reference.
