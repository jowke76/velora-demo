# Velora Insurance — AI Claims Platform (Demo)

A single-file, client-side HTML prototype of an AI-assisted health-claims platform for a fictional Swiss insurer. Built for executive demos. Everything runs in the browser — no backend, no install.

> **⚠️ Demo environment — synthetic data only.** All claims, claimants, policies, providers, and invoices are fictional. No real personal or health data.

---

## Open the demo

| Version | Best for | Link |
|---|---|---|
| **Desktop** | Laptop / external monitor · 1400 px wide · dense layouts | [velora_claims_demo.html](./velora_claims_demo.html) |
| **Mobile-friendly** | Phone / tablet · hamburger nav · stacked grids | [velora_claims_demo_mobile.html](./velora_claims_demo_mobile.html) |

Once GitHub Pages is enabled on this repo, the live URLs will be:

```
https://<your-username>.github.io/<repo-name>/velora_claims_demo.html
https://<your-username>.github.io/<repo-name>/velora_claims_demo_mobile.html
```

---

## What's inside

Four user surfaces, one continuous state model, full regulatory provenance on every AI decision.

**Claimant portal** — Guided 6-step submission flow, live AI ingestion animation on submit.

**Operator console** — Queue of four scenarios showing the spectrum of AI/human collaboration:
- *Hero* (Elena Vogt): HITL review required — AI recommends, human approves
- *STP* (Markus Brenner): 14-second fully automatic settlement
- *Fraud* (R. Delacroix): AI flags a duplicate invoice; SIU-eyes review
- *Edge* (Sofia Rinaldi): Low OCR confidence → RFI issued to claimant in Italian

Every scenario exposes the full AI processing pipeline — each step opens to show digest, actions taken, evidence artefacts (clickable JSON/XML), and the specific control citations (ISO 42001, EU AI Act, SOC 2, GDPR, etc.).

**Leader control surface** — Interactive team-performance view with 9 live controls: high-value payout approval (>CHF 50k · four-eyes), provider pause (48h kill-switch), model lifecycle (promote/keep/rollback), drift response, operator calibration, SLA escalation, FINMA watchlist review, and a re-reviewable four-eyes register. Every action writes a tone-coded audit entry with the applicable regulatory authority.

**C-Level dashboard** — KPI ribbon, cycle-time / STP-rate chart, outcome mix donut, compliance posture cards, 90-day strategic outlook. Cross-links to leader actions (e.g. a provider pause set on the Leader page shows up here as a compliance alert).

## Technical notes

- Single HTML file per version, ~3 000 lines each
- Tailwind via CDN, Chart.js via CDN, Google Fonts (Inter + Playfair Display)
- No build step, no dependencies to install
- In-memory state machine with a central `render()` loop
- Four-language UI (EN/DE/FR/IT) via translation map
- All evidence artefacts (JSON / XML / email / text) are synthetic but structurally realistic (e.g. ISO 20022 pain.001 payment XML, drift monitoring JSON, FINMA watchlist delta)

## Regulatory framing cited in the demo

ISO/IEC 42001:2023 · SOC 2 Type II · EU AI Act (Reg. 2024/1689) Arts. 9, 13, 14, 15, 22, 72 · GDPR / revFADP · FINMA Circ. 2023/1 · DORA Art. 6 · VVG Art. 46 · Solvency II Arts. 44, 77 · IDD Art. 20 · Swiss StGB Art. 146

## License / usage

Internal demo material. Do not reuse branding, regulatory citations, or claim scenarios without adaptation to your own context.
