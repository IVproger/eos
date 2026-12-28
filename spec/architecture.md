# EOS — Overall System Architecture

**Status:** Initial discussion draft (v0.1).

```text
                    KNOWLEDGE MANAGEMENT
┌───────────────────────────────────────────────────────────┐
│                                                           │
│                  Public Knowledge Sources                 │
│          Publications, Research, Books, Websites          │
│                            │                              │
│             ┌──────────────┴──────────────┐               │
│             ▼                             ▼               │
│    Psychological Research        Coaching Research       │
│           Engine                       Engine            │
│             │                             │               │
│             ▼                             ▼               │
│    Psychological Expert           Coaching Expert        │
│           Portal                       Portal            │
│             │                             │               │
│             ▼                             ▼               │
│    Psychological KB                Coaching KB           │
│         + RAG                         + RAG               │
└─────────────┬─────────────────────────────┬───────────────┘
              │                             │
              ▼                             ▼
┌───────────────────────────────────────────────────────────┐
│                    APPLICATION CORE                       │
│                                                           │
│              User Session Orchestrator                    │
│                                                           │
│   Practice Selection           Recommendation Engine      │
│   Context Processing           Screen Composition         │
│   User Management              Session Management         │
└──────────┬──────────────────┬──────────────────┬──────────┘
           │                  │                  │
           ▼                  ▼                  ▼
┌─────────────────┐ ┌──────────────────┐ ┌─────────────────┐
│ PERSONAL        │ │ MODEL PROVIDER   │ │ PRESENTATION    │
│ INTELLIGENCE    │ │                  │ │                 │
│                 │ │ LLM              │ │ UI Components   │
│ Personal KB     │ │ Speech-to-Text   │ │ Flow Renderer   │
│ Personal RAG    │ │ Embedding Model  │ │ Visualizations  │
│ Session History │ │ Vision (future)  │ │ Animations      │
└─────────────────┘ └──────────────────┘ └────────┬────────┘
                                                 │
                                                 ▼
┌───────────────────────────────────────────────────────────┐
│                 RESPONSIVE WEB APPLICATION                │
│                                                           │
│              Desktop · Tablet · Mobile                    │
│                                                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ 01. Main Page / State Check-in                       │  │
│  │     State assessment · Voice input · Visual survey  │  │
│  └─────────────────────────┬───────────────────────────┘  │
│                            ▼                              │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ 02. Psychological Practice Page                     │  │
│  │     Guided breathing · Visual focus · Grounding     │  │
│  └─────────────────────────┬───────────────────────────┘  │
│                            ▼                              │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ 03. Context Input Page                               │  │
│  │     Voice recording · Text input · Clarifications   │  │
│  └─────────────────────────┬───────────────────────────┘  │
│                            ▼                              │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ 04. Personal Context Visualization Page             │  │
│  │     Life wheel · Priority list · Knowledge maps     │  │
│  └─────────────────────────┬───────────────────────────┘  │
│                            ▼                              │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ 05. Next Step Recommendation Page                   │  │
│  │     Suggested action · Explanation · Feedback       │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                           │
│     Authentication · User Profile · Session Navigation    │
└───────────────────────────────────────────────────────────┘
```

The diagram represents the target logical architecture, not a mandated microservice topology or the full MVP scope. The backend calls an external model provider with a server-side API key ([decision 09](components/inference.md#d09)). The research engines and expert portals are future functionality. The MVP uses manually prepared practices and five predefined pages with personalized content. Users may skip practices or end a session at any stage.

For responsibilities, interactions and decisions within each block, follow the [component guide](components/README.md). For implementation candidates, see the [stack](stack.md).
