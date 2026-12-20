# Contributing to ARA 2650 — Mountaineer · Plains

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions of field knowledge about plains — grasslands, steppes, pampas, savannas — are especially welcome: water logic, soil reading, wind and storm behaviour, grazing and fire ecology.

## Ground rules
- **Local-first:** the agent must keep working offline from `index.html`, with no accounts, trackers, analytics or network calls. User notes stay in browser storage.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. A change that adds or edits text in one language must update the other two in the same pull request, keeping meaning — not just words — equivalent.
- **Safety honesty:** guidance must state its limits. Never present estimates as forecasts, and keep hazard advice (lightning, flash floods, wildfire, heat) conservative.
- **No build step:** plain HTML, CSS and JavaScript only. If it needs a bundler, it does not belong here.

## Running the tests
```bash
node tests/run.mjs
```
The suite checks that the page, the three READMEs, the banner and the workflows exist and stay consistent. It must pass before and after your change; CI runs the same command on every push and pull request.

## Making a change
1. Fork and branch from `main` with a descriptive name, e.g. `fix/pan-persistence-wording`.
2. Keep each commit focused and write messages in the imperative: "Add dry-season water guidance".
3. Update `docs/guide.md` and `examples/scenarios.md` when behaviour or advice changes.
4. Add a line to `CHANGELOG.md` under Unreleased.
5. Open a pull request describing what changed, why, and how you tested it, in any of the three languages.

## Style
- Short paragraphs, concrete nouns, units in metric with imperial in parentheses where helpful.
- Prefer observed signs ("cracking clay", "bird flight lines at dawn") over abstract claims.
- Markdown files wrap naturally; do not hard-wrap at a fixed column.

## Reporting problems
Open an issue with the language, browser, what you entered, what the agent answered, and what you expected. For wrong field advice, cite the region and season — plains differ enormously, and local detail is exactly what makes this agent better.
