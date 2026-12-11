# Tests — pending live execution
Positive 1: LFP recycling using deep eutectic solvents; Process Integration; 5 papers.
Positive 2: Find papers on CO2 solubility in aqueous MEA; Data Gap Search; 5 papers.
Near miss 1: Explain how LFP batteries work.
Near miss 2: How do I configure RSTOIC in Aspen Plus?
Additional: Find papers on biomass gasification for hydrogen production; Full Process; 5 papers.
Run each in a fresh chat without explicit skill invocation to test auto-trigger. Then explicitly invoke if needed to test functionality separately. Verify DOI/title, dates, MDPI exclusion, metrics provenance, no software filter, stage coverage, access links, and no fabricated results. Record actual outputs and pass/fail; no live tests claimed yet.

## v0.2 regression tests
- 논문검색할래 → four-field form and four mode notes; no search yet.
- Submit all four fields → fixed ranked table, C IDs, E notes, metrics table.
- Request more papers than can be verified → Not available rows; no fabricated entries.
- Compare explicit @ invocation with automatic invocation in fresh chats; record actual UI evidence, not assumed invocation.
