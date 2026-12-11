# ResearchLens AI

Chemical engineering literature discovery and modeling readiness.

[Open dashboard](https://kobk09-oss.github.io/ResearchLens_AI/) · [Install Skill ZIP](downloads/research-lens-ai.zip) · [Roadmap](phases/README.md) · [Disclosure](docs/disclosure.md)

## Phase 1 — v0.8.2
Disable old skill and install the ZIP. Open dashboard, generate request, execute in AI, import JSON. Google Drive is optional; existing OAuth setup unchanged. Filename: `Keywords-Search-Mode-YYYYMMDD.json`; known collisions append `-02`, `-03`. Demo is synthetic. Phase 2–4 planned, not implemented.

## Validation
Gemini supplied JSON passes format validation with C02 grade corrected from 아주 높음 to 높음 (88 points). No independent paper verification. Live provider and browser tests pending.

Version 0.8.2: filename display, immediate local file import, no drag/drop, legacy comparison fallback, separate journal metric source checks.
