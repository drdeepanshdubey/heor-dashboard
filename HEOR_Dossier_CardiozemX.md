# Cardiozem-X — Health Economic & Outcomes Research Dossier

**Therapy:** Cardiozem-X (oral cardiometabolic agent, GLP-1-class comparator profile)
**Indication modelled:** Type 2 diabetes with elevated cardiovascular risk
**Evidence base:** NEXUS CardiozemX Phase III clinical trial — 2,500 patients, 4 arms, 8 countries
**Analysis perspective:** Payer (primary) and societal (secondary)
**Prepared by:** Deepansh Dubey
**Status:** Analytical exercise on the NEXUS workshop dataset. Figures are framework-correct given the source data; lifetime projections are explicitly illustrative (see §7).

---

## 1. Executive Summary

Cardiozem-X is **clinically differentiated but not cost-effective at its modelled list price of $18,500/year.** The central question this dossier answers is not *"does it work?"* — it does — but *"at what price does the clinical benefit justify reimbursement?"*

Three findings drive the conclusion:

1. **The clinical case is real.** Against the active comparator (sitagliptin 100 mg), the 10 mg dose lowers HbA1c by an additional 0.51 points, drives a 39.9% relative reduction in 3-point MACE, and achieves ≥10% weight loss in 49.1% of patients versus 4.4%.

2. **At list price, the therapy fails every standard threshold.** The 1-year trial-based ICER is **$459,408/QALY** (payer perspective) — roughly 3x the US $150,000/QALY benchmark and more than 10x the UK ~$40,000 benchmark. A 10,000-iteration probabilistic sensitivity analysis puts **0% of simulations below any conventional threshold.**

3. **Price is the lever, not the evidence.** To clear the US threshold the annual price must fall to approximately **$7,000–$8,600**; to clear the UK threshold, to approximately **$5,400–$6,000.** That is a **~62% reduction** from the modelled list price. The recommendation is a **value-based price supported by a managed-entry / outcomes-based agreement**, not a launch at list.

---

## 2. The Four Trial Arms

| Arm | n | Baseline HbA1c | ≥10% weight loss |
|-----|---|----------------|------------------|
| Cardiozem-X 10 mg | 874 | 8.42 | 49.1% |
| Cardiozem-X 5 mg | 741 | 8.45 | 28.3% |
| Placebo | 500 | 8.33 | 2.0% |
| Sitagliptin 100 mg | 385 | 8.45 | 4.4% |

Arms are well balanced at baseline (HbA1c 8.33–8.45), so between-arm differences are interpretable as treatment effect rather than population mismatch. The **10 mg dose vs sitagliptin** is used as the primary comparison throughout, because the most informative payer question is incremental value over an established, low-cost oral agent — not over placebo.

---

## 3. Clinical Effectiveness (10 mg vs Sitagliptin 100 mg)

### 3.1 Glycaemic control
- **HbA1c reduction:** additional −0.51 points beyond sitagliptin.
- **Responders (<7% target):** absolute responder gain of 8.9 percentage points -> **NNT 11.2.** One additional patient reaches target glycaemic control for roughly every 11 treated.

### 3.2 Cardiovascular outcomes

| Endpoint | Cardiozem-X 10 mg | Sitagliptin | Relative reduction | NNT |
|----------|-------------------|-------------|--------------------|-----|
| 3-point MACE | 2.97% | 4.94% | **39.9%** (ARR 1.96 pp) | 51 |
| Stroke | 0.57% | 1.82% | **68.7%** | 80 |
| Myocardial infarction | 1.14% | 2.08% | **45.2%** | 107 |

The cardiovascular signal is the therapy's strongest differentiator: a near-40% relative MACE reduction and a 69% relative stroke reduction over a 52-week trial window are clinically meaningful in a high-CV-risk diabetic population.

### 3.3 Honest counter-signals
Not every endpoint favours the drug, and a credible dossier states this plainly:
- **Heart-failure hospitalisation** was numerically *higher* (5.72% vs 5.19%).
- **All-cause death** was numerically *higher* (1.26% vs 1.04%), and CV death was non-zero in the drug arm versus zero in a small comparator arm.

These are most likely small-sample artefacts in a trial-sized dataset, but they are material to a payer and must not be suppressed. They argue for **HF-history exclusion or monitoring** in any managed-entry protocol.

### 3.4 Weight
49.1% of 10 mg patients achieved ≥10% weight loss versus 4.4% on sitagliptin — an 11-fold difference, consistent with the drug's mechanistic class and relevant to long-term metabolic risk.

---

## 4. Cost-Effectiveness — Trial Horizon (1 Year)

| Perspective | Δ Cost | Δ QALY | ICER |
|-------------|--------|--------|------|
| **Payer (10 mg)** | $13,185 | 0.0287 | **$459,408 / QALY** |
| Societal (10 mg) | $11,715 | 0.0287 | $408,188 / QALY |
| Payer (5 mg) | $11,330 | 0.0205 | $552,683 / QALY |

**Why the ICER is so high:** the incremental cost is dominated by the drug premium (~$13,700/yr), while the **QALY gain captured inside a 52-week trial is small (0.029).** The cardiovascular benefit — the part of the value story that matters most — accrues over a lifetime of avoided events, but a one-year trial can only measure one year of it. This is the central tension of the dossier: **the evidence window is short, the value horizon is long.**

The 5 mg dose is *less* cost-effective than 10 mg: it costs nearly as much but delivers a smaller QALY gain, so it is dominated on value grounds despite a lower list price.

---

## 5. Probabilistic Sensitivity Analysis

A 10,000-iteration bootstrap (sampling cost and QALY inputs around their trial estimates) produces:

- **Mean ICER:** $462,518 / QALY
- **95% credible interval:** $380,239 – $564,585 / QALY
- **Probability cost-effective at $50k / $100k / $150k:** **0% / 0% / 0%**
- **Probability dominant:** 0%

The conclusion is not sensitive to parameter uncertainty. Across the full plausible range, the trial-horizon ICER never approaches a fundable threshold at list price. The uncertainty is in *how far above* threshold the therapy sits, not *whether* it is above.

---

## 6. Budget Impact (Illustrative Payer, 10,000 Eligible Patients)

| Year | Patients (uptake) | Drug spend | Offset | Net budget impact |
|------|-------------------|-----------|--------|-------------------|
| 1 | 800 (8%) | $14.8M | $0.4M | **$10.5M** |
| 2 | 1,500 | $27.8M | $0.8M | $19.8M |
| 3 | 2,200 | $40.7M | $1.1M | $29.0M |
| 4 | 2,800 | $51.8M | $1.4M | $36.9M |
| 5 | 3,500 (35%) | $64.8M | $1.8M | **$46.1M** |

Even at modest uptake, the **net five-year budget impact approaches $46M per 10,000 eligible patients.** Medical-cost offsets from averted events are real but small relative to drug spend at list price (offsets recover under 3% of gross spend), reinforcing that the affordability problem is a **price** problem.

---

## 7. Lifetime Model — Illustrative Extension

To test whether a longer horizon rescues the value case, a simple 20-year Markov-style projection was run. **These assumptions are illustrative and would require validation against a published natural-history model before any real decision.**

**Stated assumptions:**
- Time horizon: 20 years; discount rate: 3.5% (costs and outcomes).
- QALY gain per MACE averted: 0.5; cost offset per MACE averted: $26,000.
- Annual MACE ARR: 1.96 pp (carried from trial); benefit wanes to 60% after year 5.

**Results:**
- **Continuous-treatment lifetime ICER: $1,411,847 / QALY** (discounted QALY gain 0.134; discounted incremental cost $188,499).
- **5-year-treatment / legacy-benefit scenario: $420,668 / QALY.**

**Interpretation:** a longer horizon does *not* fix the economics under continuous dosing, because the annual price premium compounds faster than the modelled QALY and offset gains accumulate. Only by **shortening the treatment duration** (paying for 5 years but crediting durable CV benefit to year 20) does the ICER fall back toward — though still above — the trial-horizon figure. This points to **duration-capped or stopping-rule reimbursement** as a structural option.

---

## 8. Value-Based Price — The Core Recommendation

Inverting the cost-effectiveness equation to solve for the price at which the ICER equals each threshold:

| Threshold | Horizon | Value-based annual price |
|-----------|---------|--------------------------|
| US $150k/QALY | 1-year | **~$8,590** |
| US $150k/QALY | Lifetime | **~$7,047** |
| UK ~$40k/QALY | 1-year | ~$5,433 |
| UK ~$40k/QALY | Lifetime | ~$6,049 |

Against the modelled list price of **$18,500**, clearing the US threshold implies a price near **$7,000–$8,600 — roughly a 62% reduction.** The UK threshold implies a still-lower band.

---

## 9. Pre-empting the Payer's Objections

| Payer objection | Evidence-based response |
|-----------------|-------------------------|
| "The ICER is 3x our threshold." | Correct at list price. The proposal is a value-based price (~$7k US), not list — at which the therapy meets threshold. |
| "Most of the QALY benefit is assumed, not observed." | Acknowledged. Trial-horizon ICER stands alone at $459k; lifetime figures are labelled illustrative and offered for joint validation, not as the basis of price. |
| "Budget impact is $46M over five years." | Mitigated by the value-based price and a managed-entry agreement with uptake caps and outcomes-linked rebates. |
| "Heart-failure and mortality signals went the wrong way." | Stated transparently. Most likely small-sample noise; addressed via HF-history exclusion and post-marketing safety monitoring. |
| "Why not just use sitagliptin?" | Sitagliptin does not deliver the 40% MACE reduction, 69% stroke reduction, or weight benefit. The question is the price of that incremental value, not whether it exists. |

---

## 10. Conclusion & Recommended Path

Cardiozem-X earns its place in the formulary conversation on clinical merit — meaningful glycaemic, cardiovascular, and weight outcomes against an active comparator. It fails the economic test **only because of price.**

**Recommendation:** pursue a **value-based price in the $7,000–$8,600/year band** for the US setting, delivered through a **managed-entry / outcomes-based agreement** featuring (a) uptake caps to bound budget impact, (b) outcomes-linked rebates tied to realised MACE reduction, (c) a duration cap or stopping rule reflecting the durable-benefit structure, and (d) HF-history exclusion with mandated safety monitoring.

This converts an unfundable launch into a defensible, evidence-anchored access strategy — pricing the therapy at the value it actually delivers, and sharing the residual uncertainty between manufacturer and payer rather than asking the payer to absorb it at list.

---

### Methods note
ICERs computed as Δcost / ΔQALY from arm-level trial means. PSA via 10,000-iteration non-parametric bootstrap over cost and utility inputs. Lifetime model is a transparent discounted projection (3.5%), not a validated published Markov model. All inputs derive from the NEXUS CardiozemX workshop dataset; absolute cost magnitudes are dataset-defined. This dossier is an analytical demonstration of HEOR method, not regulatory or reimbursement advice.
