# Contributing to ARA 2893 — Time Chronicler · Old Photography

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** `index.html` must work offline, with no account, server, tracking or required network calls. Timelines stay on the device.
- **Dates as ranges:** chronological guidance must separate scene, print, copy and inscription dates, state confidence, and investigate anachronisms.
- **Anchors before sequence:** undated photographs are placed between firmly dated anchors, never assigned invented exact years.
- **i18n parity:** every user-facing string, guide section and scenario summary must exist in English, Portuguese (pt-BR) and Spanish. Update the three READMEs together.

## Before you commit
1. Open `index.html` locally and check the Time Chronicler workflows in EN, PT and ES.
2. Run:

   ```sh
   node tests/run.mjs
   ```

3. Confirm required files exist: `index.html`, the three READMEs, `docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`, `CHANGELOG.md` and `LICENSE`.
4. Keep commits small and specific, e.g. `Add rephotography timeline checklist`.

## Content guidelines
- Prefer specific chronological clues: process, fashion, vehicles, signage, shadows, vegetation, calendars, newspapers and studio activity.
- Distinguish copies from originals and captions from evidence.
- Do not add copyrighted photograph collections or private family dates; describe sources in general terms.

## Pull requests
Describe what changed, which languages were updated, and the output of `node tests/run.mjs`. Never include private photographs without permission.
