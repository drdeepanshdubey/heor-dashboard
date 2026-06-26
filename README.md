# NEXUS — Cardiozem-X HEOR Analysis & Dashboard

A complete health-economic analysis of a cardiometabolic agent (Cardiozem-X)
built from a 2,500-patient, 4-arm Phase III dataset. Two deliverables:

- **`HEOR_Dossier_CardiozemX.md`** — the written analysis (executive summary,
  clinical effectiveness, ICER, PSA, budget impact, lifetime model, value-based
  price, payer-objection handling, recommendation).
- **`dashboard/index.html`** — an interactive dashboard. No build step; open in
  any browser.

## The one-line conclusion
Cardiozem-X is **clinically differentiated but not cost-effective at its
$18,500/yr list price** (ICER **$459,408/QALY**, ~3x the US threshold). The
lever is **price, not evidence** — a value-based price near **$7,000–$8,600/yr**
(~62% cut) clears the US threshold. Recommendation: value-based price + a
managed-entry / outcomes-based agreement.

## Dashboard contents
Efficacy bars · MACE forest plot · safety profile · cost stack · offset
waterfall · ICER-vs-threshold · 5-year budget impact · 4-arm summary cards ·
clinical NNT tiles · value-based-price cards · payer-objection table · a 4-step
value narrative.

## Key numbers (10 mg vs sitagliptin)
- HbA1c: additional −0.51; responder NNT 11.2
- 3-point MACE: 39.9% relative reduction (NNT 51); stroke −68.7%; MI −45.2%
- ≥10% weight loss: 49.1% vs 4.4%
- 1-yr ICER: $459,408/QALY (payer); PSA mean $462,518 (95% CrI $380k–$565k); 0% below any threshold
- Value-based price (US $150k threshold): ~$8,590 (1-yr) / ~$7,047 (lifetime)
- 5-yr net budget impact: ~$46.1M per 10,000 eligible patients

## Honesty & scope
This is an **analytical demonstration of HEOR method** on a workshop dataset,
not regulatory or reimbursement advice. Trial-horizon figures stand on the data;
the 20-year lifetime model is **explicitly illustrative** and labelled as such —
its assumptions (QALY per MACE averted, offset per event, benefit waning) would
need validation against a published natural-history model before any real
decision. Counter-signals in the data (numerically higher heart-failure
hospitalisation and all-cause death) are reported transparently rather than
suppressed.

## Deploy the dashboard on GitHub Pages
The dashboard is static HTML. Push the repo and enable Pages
(**Settings -> Pages -> Deploy from branch -> main -> / (root)**); the dashboard
will be served at `.../dashboard/`. Or drag the `dashboard` folder onto
https://app.netlify.com/drop.

## Stack
Hand-authored HTML/CSS + **Chart.js** (CDN). Fonts: Fraunces / Inter / IBM Plex
Mono. All analysis values are embedded in the file.
