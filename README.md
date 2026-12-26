# CertWatch

A zero-dependency, client-side certificate, domain, and credential lifecycle auditor built as a single `index.html` file. Designed for operational expiry triage, deterministic rotation-SLA readiness scoring, `.ics` reminder exports, portable JSON/CSV backups, and Markdown executive briefs without backend infrastructure.

- **Live Demo:** `https://xazarsamadli.github.io/certwatch/`
- **Architecture:** Single-file static `index.html` deployed on GitHub Pages
- **Persistence:** Browser `localStorage` with safe in-memory fallback, `activeDataset` sync, and no telemetry or remote API calls
- **Interface:** Slate dark operations-ledger layout (`6px` cards/panels, `3px` inputs/tags, `tabular-nums` telemetry, single-row horizontal mobile navigation)

## What It Evaluates & Supports

- **Lifecycle inventory:** Tracks `TLS Cert`, `Domain`, `API Key`, and `Signing Secret` metadata across `Prod`, `Staging`, and `Internal` environments (never stores secret values or private keys).
- **Deterministic readiness scoring (0–100):** Applies expiry penalties, rotation-SLA window penalties, and environment criticality weights (`Prod`: `1.00`, `Staging`: `0.78`, `Internal`: `0.58`), leaving empty inventories unassessed (`—`).
- **Priority triage queue:** Deduplicates per-asset triggers into a ranked review queue with search, environment, and status filters.
- **Import / Export & Safety:** Supports JSON and CSV import/export with strict CSV quoting/header/row validation, 2 MB / 1,000-record guards, and whitespace-aware CSV formula-injection escaping.
- **Workflow outputs:** Generates all-day `.ics` calendar reminders (with a `P1D` alarm) and copies a Markdown executive brief to the clipboard.

## Scope & Limitations (Honest Boundaries)

- **Not a live scanner:** Performs no TLS handshakes, certificate-chain verification, WHOIS/registrar lookups, DNS checks, key validation, or automated rotation.
- **Data accuracy:** Scores and reminders reflect only the metadata manually entered or imported.
- **Browser storage limits:** `localStorage` is not an encrypted vault; export JSON/CSV backups before clearing site data.
- 
