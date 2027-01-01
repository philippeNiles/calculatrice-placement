# AGENTS.md — calculatrice-placement

Self-contained, offline-capable Canadian personal-finance calculator (`CELI, REER ou hypothèque` / `TFSA, RRSP or mortgage`) hosted as static files (GitHub Pages via `.nojekyll`).

## Architecture & Key Files

Zero dependencies, zero build step — everything lives in one HTML file.

- `calculatrice.html` — Entire application (markup, light/dark CSS, tax tables, financial calculations, retirement mode, bilingual FR/EN UI, and optional AES-GCM 256-bit password-encrypted local save/export).
- `index.html` — Minimal redirect to `calculatrice.html` preserving query parameters (such as `?lang=en`).
- `.nojekyll` — Keeps GitHub Pages serving static files directly.
- `README.md` — Bilingual (FR/EN) overview and disclaimer.

## Non-Negotiable Invariants

- **Single self-contained offline file**: Keep all CSS, JS, and data inline inside `calculatrice.html` with zero external libraries, fonts, CDNs, or build tooling so users can download and run `calculatrice.html` offline.
- **Strict zero-egress CSP**: Preserve the Content Security Policy `<meta>` tag in `calculatrice.html`:
  `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; connect-src 'none'; form-action 'none'; base-uri 'none'`.
  Never add external scripts, stylesheets, images, analytics, or network requests — all calculations and AES-GCM encryption must stay 100% client-side.
- **Bilingual parity (FR-CA & EN-CA)**: Every new label, help text, validation error, chart/table heading, and mode must be translated in both French (default, Québec/Canadian terminology: CELI, REER, REEE, FERR, SV, SRG) and English (`?lang=en`: TFSA, RRSP, RESP, RRIF, OAS, GIS).
- **All 13 provinces & territories + household modes**: Keep calculations working across all 13 Canadian jurisdictions, both single-person and couple modes (combined or separate accounts), and both accumulation and retirement modes (RRIF minimums, OAS, GIS, withdrawal order).
- **Tax rates & limits**: Tax brackets, contribution limits, and thresholds use 2026–2027 Canadian rates sourced from TaxTips.ca. When updating annual rates or rules, verify both federal and all provincial/territorial tables and update `README.md` accordingly.
- **Visual & accessibility support**: Preserve both light and `prefers-color-scheme: dark` palettes and keyboard focus styles.

## Verification & Git Workflow

- Because there is no automated test suite, verify UI/calculation changes in a browser (checking both French and `?lang=en`, light/dark mode, zero CSP console violations, and edge cases across accumulation and retirement modes).
- Work on a feature branch and open a pull request into `main` rather than pushing directly to `main`.
