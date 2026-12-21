# Contributing to ARA 2807 — Archivist · Empires

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** works from `index.html` with no account, build step, tracking or required network calls. Cataloguing notes stay on the device unless exported.
- **i18n parity:** every user-facing string, prompt and guide section exists in English, Portuguese (pt-BR) and Spanish.
- **Provenance and original order:** never rearrange records silently; document gaps, copies and restrictions.
- **Privacy:** restrict sensitive personal data in census, tax and correspondence examples.
- **Accessibility:** keyboard navigation, visible focus, contrast and readable zoom.

## Before you commit
1. Open `index.html` locally and check EN, PT and ES.
2. Run:

   ```bash
   node tests/run.mjs
   ```

3. Update `docs/guide.md` and `examples/scenarios.md` in all three languages when behavior changes.
4. Keep commits small and specific, e.g. `Add treaty archive scenario`.
