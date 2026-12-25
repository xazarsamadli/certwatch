# CertWatch

A zero-dependency, client-side certificate, domain, and credential lifecycle auditor built as a single `index.html` file. Designed for operational expiry triage, deterministic SLA readiness scoring, calendar reminder exports (`.ics`), and concise executive briefs without backend infrastructure.

## Live Demo & Architecture

- **Deployment:** GitHub Pages (static `index.html`)
- **Storage:** Browser `localStorage` with safe fallback handling (no remote API calls or server-side persistence)
- **UI Direction:** Swiss-Cyber dark interface with monospace telemetry labels and restrained status indicators

## What It Evaluates

- **Remaining time:** Day delta between an asset's expiry date and the active date
- **Lifecycle status:** Expired, review-horizon attention, or ready state
- **Environment & type weighting:** Risk context across `Prod`, `Staging`, and `Internal` assets (`TLS Cert`, `Domain`, `API Key`, `Signing Secret`)
- **Readiness index (0-100):** Deterministic summary score (unassigned / `—` when the inventory is empty)
- **Priority queue & exports:** Triage ordering, JSON/CSV import and export, Markdown brief copy, and `.ics` calendar reminders

## Scope & Limitations (Honest Boundaries)

CertWatch is a **planning and inventory triage tool**, not an automated security scanner:

- **No live TLS/SSL handshakes:** Does not inspect live certificate chains from remote hosts.
- **No live WHOIS/DNS or secret verification:** Does not check domain registrar state, token validity, or exposed credentials.
- **No intrusion or port auditing:** Does not replace vulnerability scanners, SIEMs, or automated rotation pipelines.

## Local Usage

1. Open `index.html` directly in a browser, or host it via GitHub Pages.
2. Load a sample dataset or add/import JSON/CSV asset records.
3. Export a Markdown brief or download `.ics` reminders for upcoming renewals.

## Validation & Iteration Notes

- Verified empty-inventory handling so unassessed states do not report a misleading `100/100` score.
- Tracked layout and table-density refinements across AI-assisted iterations before publishing.
