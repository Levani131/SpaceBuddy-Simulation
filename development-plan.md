# Development plan: Planet exploration simulation

> **Draft proposal for review.** The project brief is the source of truth for stated ideas. Product scope, technology, sequencing, and suggested practices below are proposals, not approved requirements. No scientific values are asserted here.

## What the brief says

### Stated facts and ideas

- **Subject:** Solar System planets and their characteristics, including density, mass, constituent resources/materials, core, atmosphere pressure/thickness/composition, and distance from the Sun.
- **Interactions and views:** Split a planet to inspect its core; view spin speed and orbit; see positions on a chosen date; compare daytime differences and sizes; sort planets by size; customize an orbit and see differences.
- **Learning:** Add a quiz for students to check their knowledge.
- **Spaceflight:** Simulate a spacecraft trip to a selected planet, estimate travel time, and let users build a spacecraft with a fuel capacity.
- **Gravity and composition ideas:** Model mutual planetary gravity and allow users to move planets to observe effects on orbits and system behavior. Let users adjust core material percentages that total 100% and update density, radius, surface gravity, and visuals.
- **Travel-time ideas:** Show live distance between selected planets and estimate travel time with Hohmann-transfer and constant-thrust modes.
- **Proof/verification ideas:** Include checks for composition totals, momentum conservation in collisions, and orbital stability over time.
- **References and platform question:** Universe Sandbox and SpaceEngine are named as similar projects; “Browser run?” is an open platform question.

### Assumptions for this proposal

- The initial product is a browser-based educational experience, because the brief asks “Browser run?” and mentions students. This is a recommendation, not a confirmed requirement.
- The first audience to design for is students exploring planets, with an educator/teacher as a possible secondary audience. Age range, curriculum, and classroom use are not specified.
- The first release should prioritize accurate planet information and a comprehensible comparison over a full physics sandbox or spacecraft builder.
- A two-planet vertical slice is a practical way to validate the learning interaction and data/source workflow before adding the rest of the Solar System.

### Open questions

- Should the product run in a browser, and must it work offline or on mobile/tablets?
- Who is the primary audience (age/grade, prior knowledge, educators, or general public), and what learning outcomes matter?
- Which planets and bodies are in scope? Is the Sun or any non-planet object included?
- What should “resources” mean in the planet descriptions? What level of detail is appropriate for core and atmosphere data?
- What does “atmosphere thickness” mean for this product, given that its definition and measurement may need to be explained?
- Should the first comparison be user-selected, or use a fixed pair? Which pair should the two-planet slice use?
- What date range and time standard should date-based positions support?
- Is the goal educational visualization or physically predictive simulation? What accuracy and performance trade-offs are acceptable?
- Should gravity, orbit editing, spacecraft travel, and ship construction be included in the first release, and how should idealized models be labeled?
- Which sources, citation format, accessibility requirements, languages, and content licensing rules are required?
- What are the intended schedule, team, budget, and deployment/hosting constraints?

## Problem, audience, and proposed journey

**Problem (proposal):** Learners need a way to explore and compare planetary characteristics and motion, with clear explanations and trustworthy, traceable information. The brief identifies these topics and interactions but does not state a specific user problem or learning objective; validate this framing with the project owner and intended learners.

**Audience (proposal):** Start with students. Design for self-guided exploration, while keeping explanations and sources usable by educators. The brief explicitly mentions students for the quiz but does not specify their age or whether teachers are users.

**Proposed user journey:**

1. Open a browser experience and choose two planets to compare.
2. View a simple, clearly labeled orbit/position visualization and select a planet for its sourced characteristics.
3. Switch between the two planets and compare a small set of fields using consistent units and definitions.
4. Open a cutaway view to explore the core, with material breakdown shown only if its data and interpretation have been verified.
5. Try a short quiz based on the displayed information and review explanations and sources for answers.

This journey deliberately leaves custom orbits, full n-body gravity, and spacecraft design out of the first slice.

## Proposed MVP scope

**MVP goal:** Validate that learners can explore and compare two planets through a sourced information view and a basic visual representation.

**Include (proposal):**

- Browser-based, responsive interface for the agreed two-planet pair.
- Planet selection and side-by-side comparison for a small, reviewed set of characteristics.
- A simple orbit/position view with scale and model limitations clearly communicated; no claim of precision until its model is defined and checked.
- A basic cutaway illustration only if its layers and labels can be supported by approved sources. Do not imply unknown interior details are measured facts.
- Source attribution alongside factual values, including units, definitions, and source date/version where available.
- A small quiz based only on reviewed content, with answer feedback.
- Automated checks for required fields, valid units/source references, and comparison behavior.

**Not in MVP (deferred):**

- Editable planetary orbits, mutual n-body gravity, collision simulation, and stability experiments.
- User-editable core composition percentages and derived density, radius, gravity, or visual changes.
- Date-specific ephemeris positions unless an approved data source, time handling, and accuracy target are selected.
- Daylight/duration comparisons unless definitions and suitable data are agreed.
- Live interplanetary distance and Hohmann-transfer or constant-thrust travel-time estimates.
- Spaceship construction and fuel-capacity simulation.
- Full Solar System coverage, advanced 3D rendering, accounts, classroom management, and localization.

These are ideas in the brief, not rejected requirements; revisit them after the MVP and audience feedback.

## Smallest two-planet slice

**Proposed first vertical slice:** Choose one planet pair with the project owner; the pair is intentionally not assumed here. Display a compact comparison card for each with only a few agreed, sourced characteristics. Let the learner switch between a comparison view and a simple, labeled two-orbit visualization. Include one short quiz using only those displayed facts and a source link or citation for each fact.

**Keep this slice small:** Use fixed, curated data; no user-authored values, full physics engine, travel simulation, or generated scientific claims. A cutaway can be a later increment unless verified interior data is ready.

**Slice acceptance checks:**

- Both planets’ displayed values have approved sources, definitions, and units; missing or disputed data is visibly identified rather than guessed.
- Learners can compare the same fields for both planets and can identify which planet each value belongs to.
- The visualization identifies what is schematic versus data-driven and does not imply unsupported scale or accuracy.
- Quiz answers and feedback match the reviewed content and cite or point back to it.
- The interface remains usable at the agreed target viewport sizes and with keyboard navigation.

## Suggested starting technology and trade-offs

**Proposal:** Start as a static, client-side web application using **TypeScript**, **Vite**, semantic HTML/CSS, and **SVG** for the initial orbit and cutaway visuals. Store the small curated dataset as version-controlled JSON with source metadata. Add a test runner such as **Vitest** if the repository does not already provide one.

**Why this starting point:** A browser app directly tests the open “Browser run?” idea; TypeScript supports explicit data shapes; SVG is lightweight and accessible for a small number of labeled objects; static data avoids a backend before accounts or live services are justified.

**Trade-offs:** SVG is well suited to a schematic two-planet slice, not a high-fidelity 3D sandbox. A static dataset needs a deliberate update/review process. A date-aware orbit view or many moving bodies may later justify a dedicated astronomy-data source and/or a rendering/physics library, but choosing those now would add complexity before accuracy and interaction requirements are known.

**Decision gate:** Confirm browser/platform, expected visual fidelity, supported devices, and accuracy needs before committing to this stack. The stack is a proposal only; inspect the project’s existing files and tooling before implementation.

## Ordered milestones

| # | Milestone and deliverables | Dependencies | Acceptance checks |
|---|---|---|---|
| 1 | **Resolve product and data decisions:** confirm audience, learning outcome, planet pair, MVP fields, platform, sources, units, and accuracy labels; produce an approved data/source checklist. | None | Each MVP field has an agreed definition and a candidate authoritative source; unresolved items are recorded rather than filled with assumptions. |
| 2 | **Build the two-planet data and comparison slice:** create typed, sourced records and a responsive comparison view. | 1 | Both records pass completeness/source checks; fields use consistent definitions/units; missing data is handled explicitly; comparison works by keyboard and at target viewports. |
| 3 | **Add schematic visualization and quiz:** show the agreed two-orbit view, explain whether it is schematic, and add a short fact-based quiz with feedback. | 2 | Visualization labels its limitations; quiz content is traceable to approved facts; automated and manual checks pass. |
| 4 | **Pilot and revise MVP:** run learner/educator feedback sessions, address comprehension and accessibility findings, and publish an internally approved MVP build. | 3 | Reviewers can complete the proposed journey; critical factual, usability, and accessibility issues are resolved or explicitly accepted; data and review ownership are documented. |
| 5 | **Evaluate next feature:** select one deferred idea (for example date-based positions, editable composition, or spacecraft travel) and define its model, data, and validation before implementation. | 4 and relevant owner decisions | A feature-specific specification states assumptions, source/model, accuracy limits, tests, and an acceptance target; owner approves before work begins. |

## Small first-task backlog

1. **Confirm the audience and learning outcome.** Deliverable: one-sentence target learner and one testable learning goal. Depends on: none.
2. **Choose the two-planet pair and comparison fields.** Deliverable: approved pair and short field list with definitions and units. Depends on: audience decision.
3. **Approve sources and attribution rules.** Deliverable: source list and a rule for recording citations, dates, uncertainty, and missing values. Depends on: field list.
4. **Inspect existing project structure and tooling.** Deliverable: recommendation to reuse or introduce a frontend/test setup. Depends on: none; do not overwrite existing work.
5. **Prototype one comparison screen with sample approved data.** Deliverable: reviewed low-fidelity browser prototype. Depends on: pair, fields, and source rules.
6. **Agree MVP validation and pilot participants.** Deliverable: acceptance checklist and feedback plan. Depends on: audience and prototype.

## Risks and mitigations

- **Unclear audience and learning goal:** Could make explanations and quiz difficulty inappropriate. Confirm age/grade and outcomes before content production.
- **Scientific concepts may be ambiguous or model-dependent:** In particular, interior composition, atmosphere thickness, “resources,” date-based positions, and derived values need explicit definitions. Define terms and distinguish observations, estimates, and simplifications.
- **False precision in visualizations or simulations:** Label schematic scales and model assumptions; do not present a visualization as predictive without validating it against an approved reference.
- **Data quality and provenance:** Keep citations attached to individual facts, record units and dates, and require review for edits.
- **Scope growth:** The brief includes several substantial simulation ideas. Use milestone 1 and the MVP boundary to defer physics and spacecraft work until its assumptions and acceptance checks are agreed.
- **Accessibility and device constraints unknown:** Include keyboard and viewport checks in the first slice; confirm target devices and accessibility expectations.
- **Performance/model complexity:** Start with a two-planet schematic; benchmark and reconsider rendering/physics technology only when a validated feature requires it.

## Sources and accuracy requirements

- Treat `project.brief.md` as the sole source for the product ideas summarized here. No planet measurements or scientific claims have been added to this plan.
- Before entering scientific data, agree on acceptable sources with the project owner. Prefer primary mission/institutional datasets or clearly documented scientific references appropriate to each field; record the exact source, access/version date, units, definition, and any stated uncertainty.
- Preserve original units and conversion method in the data workflow. Display units consistently and explain non-obvious definitions.
- Keep evidence and model-derived outputs distinguishable. Label assumptions, idealizations, estimates, and schematic visuals in the interface.
- Never infer missing data from appearance or silently substitute a value. Show unavailable/uncertain data as such and request review.
- For calculations and simulations, document equations, input provenance, units, integration/model assumptions, expected limits, and independent reference cases before presenting results as accurate.

## Testing and feedback approach

- **Data checks:** Validate schema, required metadata, units, source references, and allowed missing/uncertain values. If composition sliders are added later, test that permitted inputs total 100% and that invalid states are surfaced.
- **UI checks:** Test planet selection, comparison consistency, quiz feedback, keyboard navigation, responsive layouts, and source access.
- **Model checks (later milestones only):** Add tests against independently sourced reference cases and declared tolerances before shipping date positions, gravity, collisions, orbital stability, or travel-time estimates. The brief’s proposed momentum-conservation and stability checks should be translated into explicit, model-appropriate tolerances; do not assume those tests alone prove scientific accuracy.
- **Manual review:** Have a subject-matter reviewer verify terminology, values, units, citations, and simplifications.
- **User feedback:** Conduct short sessions with representative learners and, if relevant, educators. Ask users to complete the proposed journey, observe where they hesitate, and check whether they understand what is factual versus schematic. Revise based on observed comprehension and accessibility issues.
- **Release gate:** Do not call the MVP scientifically verified until its chosen fields, sources, calculations (if any), and limitations have been reviewed against agreed acceptance criteria.

## Decisions requested

1. Confirm or correct the proposed student-first audience and identify the age/grade range.
2. Confirm browser as the initial platform and identify required devices/offline behavior.
3. Choose the first two planets and the small set of comparison fields.
4. Approve source types, citation format, scientific reviewer, and accuracy/uncertainty expectations.
5. Confirm whether the MVP should include a schematic orbit view, cutaway, quiz, or only some of these.
6. Decide whether the MVP is an educational visualization (recommended) or must already make predictive simulation claims.
7. Set accessibility, language, timeline, deployment, and ownership expectations.
