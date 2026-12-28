# Graph Report - eos  (2026-12-28)

## Corpus Check
- 63 files · ~240,570 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: .pptx 5, (none) 1)

## Summary
- 369 nodes · 734 edges · 15 communities (10 shown, 5 thin omitted)
- Extraction: 83% EXTRACTED · 16% INFERRED · 0% AMBIGUOUS · INFERRED: 121 edges (avg confidence: 0.86)
- Token cost: 488,308 input · 0 output

## Community Hubs (Navigation)
- Technical Specs and Decisions
- Research Methods and Segment Canvas
- Customer Segmentation
- Design References and Competitors
- Product Strategy and Core Loop
- User Research and Interviews
- Pitch and Presentation
- Lean Canvas ARETE Iteration 3
- Lecture 6: Safe Changes
- Lecture 3: Design and UI
- Lecture 4: Agent Harness
- Lecture 5: Quality and Cost
- Lecture 1: Vision and Hypotheses
- Cognitive Overload Illustration

## God Nodes (most connected - your core abstractions)
1. `EOS` - 19 edges
2. `Lean Canvas ARETE (Iteration 3)` - 19 edges
3. `Lean Canvas ARETE (Iteration 3)` - 19 edges
4. `Волны и основания (S1–S3 первая, S4/S5/S7 вторая, S6/S8 резерв)` - 14 edges
5. `P1. Управляемость обязательствами` - 14 edges
6. `P2. Результативность и качество исполнения` - 10 edges
7. `Матрица 3 × 3 (последствия × домены)` - 10 edges
8. `S1. Техлиды команд разработки` - 10 edges
9. `P3. Устойчивая работоспособность и восстановление` - 8 edges
10. `Agree on one manageable step` - 6 edges

## Surprising Connections (you probably didn't know these)
- `Основной ритуал: выгрузка → разбор → один шаг → возвращение` --semantically_similar_to--> `Пользовательский путь: вход, запись контекста, разбор, выбор действия, прогресс и возврат`  [INFERRED] [semantically similar]
  graphify-out/converted/Lean Canvas_89f6d27b.md → docs/presentation/outline.md
- `Five-screen session experience` --semantically_similar_to--> `Responsive Web Application (five pages)`  [INFERRED] [semantically similar]
  README.md → application/spec/architecture.md
- `Специалисты интеллектуального труда 25–45 лет` --semantically_similar_to--> `Target Audience: tech leads, product managers, IT project managers (25-50)`  [INFERRED] [semantically similar]
  graphify-out/converted/Segments Description EOS_b4bd3453.md → docs/presentation/PITCH.md
- `Separation of concerns: frontend, backend, knowledge service, language model` --semantically_similar_to--> `Technical Architecture: React/TypeScript web app, Python backend, knowledge service, local language model`  [INFERRED] [semantically similar]
  graphify-out/converted/PITCH_939cb084.md → docs/presentation/PITCH.md
- `Five-screen session experience` --conceptually_related_to--> `Decision 11: application-driven session flow`  [INFERRED]
  README.md → application/spec/components/web-flow.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Первая волна разведки S1–S3** — product_research_segmentation_domains_s1, product_research_segmentation_domains_s2, product_research_segmentation_domains_s3 [EXTRACTED 1.00]
- **Три исследовательские гипотезы интервью** — product_research_interviews_guide_h1_next_step, product_research_interviews_guide_h2_self_regulation, product_research_interviews_guide_h3_long_term_goals [EXTRACTED 1.00]
- **P1–P3 и гипотезы для сегмента S1** — graphify_out_converted_lean_canvas_89f6d27b_s1, graphify_out_converted_lean_canvas_89f6d27b_h1, graphify_out_converted_lean_canvas_89f6d27b_h2, graphify_out_converted_lean_canvas_89f6d27b_h3, graphify_out_converted_lean_canvas_89f6d27b_p1, graphify_out_converted_lean_canvas_89f6d27b_p2, graphify_out_converted_lean_canvas_89f6d27b_p3 [EXTRACTED 1.00]
- **Три оси последствий P1–P3** — product_research_segmentation_overload_p1, product_research_segmentation_overload_p2, product_research_segmentation_overload_p3 [EXTRACTED 1.00]
- **Three recurring overload situations** — product_readme_working_beyond_day, product_readme_mentally_at_work, product_readme_no_energy_to_start [EXTRACTED 1.00]
- **Personal memory design (decisions 01-04)** — application_spec_components_personal_memory_d01, application_spec_components_personal_memory_d02, application_spec_components_personal_memory_d03, application_spec_components_personal_memory_d04 [EXTRACTED 1.00]
- **Начальный порядок проверки ячеек и контрастная ячейка** — product_research_segmentation_overload_c_p1, product_research_segmentation_overload_l_p2, product_research_segmentation_overload_i_p1, product_research_segmentation_overload_i_p3 [EXTRACTED 1.00]
- **Regain focus, make sense, agree on one step** — product_readme_regain_focus, product_readme_make_sense, product_readme_one_manageable_step [EXTRACTED 1.00]
- **Защита от чужого текста в харнесе** — docs_lectures_lecture_04_harness_три_условия_атаки_личные_данные_чужой_текст_выход_наружу, docs_lectures_lecture_04_harness_ограждения_разрешение_хук_подтверждение, docs_lectures_lecture_04_harness_инструмент_интерфейс_для_модели [INFERRED 0.75]
- **Визуальный набор презентации EOS** — docs_presentation_исходники_иллюстрация_eos_tired_professional, docs_presentation_исходники_рассвет_eos_greek_dawn, docs_presentation_исходники_четыре_этапа_eos_four_stages [INFERRED 0.85]
- **Цикл проверки и безопасной правки** — docs_lectures_lecture_05_quality_3_набор_проверок_запрос_и_условие_хорошо, docs_lectures_lecture_05_quality_3_проверяющие_код_модель_судья_человек, docs_lectures_lecture_05_quality_3_след_обращения, docs_lectures_lecture_05_quality_3_цикл_проверки_одна_поправка_за_оборот, docs_lectures_lecture_06_changes_красный_пример_до_правки, docs_lectures_lecture_06_changes_пять_шагов_правки [INFERRED 0.85]
- **Правила для агента, превращённые в проверки** — docs_lectures_lecture_02_правило_без_исключений_делают_проверкой, docs_lectures_lecture_03_два_сорта_правил_в_дизайне, docs_lectures_lecture_04_harness_ограждения_разрешение_хук_подтверждение, docs_lectures_lecture_06_changes_карта_проекта_agents_md [INFERRED 0.85]
- **Five-page session flow** — application_spec_components_web_flow_d11, application_spec_contracts_session, application_spec_plan_scenario, readme_experience [INFERRED 0.85]

## Communities (15 total, 5 thin omitted)

### Community 0 - "Technical Specs and Decisions"
Cohesion: 0.06
Nodes (29): State choice buttons and next-screen preview, Первый экран: оценка состояния, Application Core: User Session Orchestrator, Knowledge Management (research engines, expert portals, KB + RAG), Model Provider: LLM, Speech-to-Text, Embedding, Vision (future), Personal Intelligence: Personal KB, Personal RAG, Session History, Presentation: UI Components, Flow Renderer, Visualizations, Responsive Web Application (five pages) (+21 more)

### Community 1 - "Research Methods and Segment Canvas"
Cohesion: 0.08
Nodes (33): Аналоги: Finch, Wysa, DeeDee, Ishi, Tiimo, Onefold, Sunsama, MVP: три макета (выбор практики, свободная запись, итог разбора), Критерий теста: 4 из 5 техлидов сохраняют шаг за 5 минут, Пользовательские сегменты: техлиды, продакт-менеджеры, руководители IT-проектов, Target Audience: tech leads, product managers, IT project managers (25-50), Гипотеза H2: переключение с работы на личные занятия, План на три недели и пилот, Сценарий разговора (лимит 30 минут) (+25 more)

### Community 2 - "Customer Segmentation"
Cohesion: 0.15
Nodes (12): S1. Бухгалтерское обслуживание клиентов, S2. Строительство: руководители проектов, S3. Агентства, S4. Юристы, S5. Финансы, S6. Консалтинг, S7. IT-менеджмент, S8. Бухгалтерия внутри компании (+4 more)

### Community 3 - "Design References and Competitors"
Cohesion: 0.10
Nodes (18): Daylio, DeeDee, Матрица Эйзенхауэра, How We Feel, LifeWheel, My Ikigai, Remente, Rootd (+10 more)

### Community 4 - "Product Strategy and Core Loop"
Cohesion: 0.09
Nodes (25): Application backend, EOS, Leaving work physically while remaining there mentally, First iteration (MVP), Personal memory, Practice library, Return visit, Speech and language processing (+17 more)

### Community 5 - "User Research and Interviews"
Cohesion: 0.11
Nodes (16): Engineering team leads, Personal goal but too little energy to start, Target users and segments, Working beyond the planned end of the day, Тарифы Basic / Pro / Elite, SingularityApp, Шпаргалка уточняющих вопросов, Сценарий интервью 30–40 минут (+8 more)

### Community 6 - "Pitch and Presentation"
Cohesion: 0.10
Nodes (12): Technical Architecture: React/TypeScript web app, Python backend, knowledge service, local language model, EOS, Рассвет EOS (промпт), Четыре этапа EOS (промпт), Греческий портик на рассвете над морем, Гипотеза: долгосрочные ориентиры, Гипотеза: выбор следующего посильного шага, Шпаргалка: уточняющие вопросы (+4 more)

### Community 7 - "Lean Canvas ARETE Iteration 3"
Cohesion: 0.24
Nodes (15): Lean Canvas ARETE (Iteration 3), Channels: ручной набор 30–50 пользователей, Cost Structure, Hypothesis #1: продолжение работы из-за переживаний, Hypothesis #2: мысленное возвращение к работе во время личных занятий, Hypothesis #3: отказ от занятий из-за усталости, Key Metrics: активация ≤5 минут, D7/W4 retention, ограничители, P1. Регулярные переработки из-за рабочей тревожности (+7 more)

### Community 11 - "Lecture 4: Agent Harness"
Cohesion: 0.25
Nodes (5): 152-ФЗ и передача персональных данных провайдеру, harness.md, Провод к провайдеру: напрямую, шлюз, облако, своя модель, Семь частей харнеса, Харнесс (Агент = Модель + Харнесс)

### Community 14 - "Cognitive Overload Illustration"
Cohesion: 0.40
Nodes (3): Когнитивный перегруз, Промпт ImageGen: портрет для слайда о когнитивном перегрузе, Задумчивая уставшая специалистка у окна после работы

## Ambiguous Edges - Review These
- `domains.md` → `lean-canvas_3cdf1dab.md`  [AMBIGUOUS]
  product/research/segmentation/domains.md · relation: references
- `overload.md` → `lean-canvas_3cdf1dab.md`  [AMBIGUOUS]
  product/research/segmentation/overload.md · relation: references

## Knowledge Gaps
- **23 isolated node(s):** `Overload: work continues in the mind after the day ends`, `EOS personal web application`, `Knowledge Management (research engines, expert portals, KB + RAG)`, `Presentation: UI Components, Flow Renderer, Visualizations`, `Error handling` (+18 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 59 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `EOS` connect `Product Strategy and Core Loop` to `Technical Specs and Decisions`, `User Research and Interviews`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `Волны и основания (S1–S3 первая, S4/S5/S7 вторая, S6/S8 резерв)` (e.g. with `Матрица 3 × 3 (последствия × домены)` and `Критерии приоритизации (шесть качественных критериев)`) actually correct?**
  _`Волны и основания (S1–S3 первая, S4/S5/S7 вторая, S6/S8 резерв)` has 3 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Overload: work continues in the mind after the day ends`, `EOS personal web application`, `Knowledge Management (research engines, expert portals, KB + RAG)` to the rest of the system?**
  _23 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Technical Specs and Decisions` be split into smaller, more focused modules?**
  _Cohesion score 0.06202435312024353 - nodes in this community are weakly interconnected._
- **Why does `Пользовательский путь: вход, запись контекста, разбор, выбор действия, прогресс и возврат` connect `Pitch and Presentation` to `Research Methods and Segment Canvas`?**
  _High betweenness centrality (0.023) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `domains.md` and `lean-canvas_3cdf1dab.md`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._
- **What is the exact relationship between `overload.md` and `lean-canvas_3cdf1dab.md`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._