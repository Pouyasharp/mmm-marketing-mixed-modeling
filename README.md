# MMM — Marketing Mixed Modeling

> **An anonymized portfolio writeup of a per-city Marketing Mixed Model built for a
> multi-city experiential tour. Workbook shows the full statistical
> methodology, the decomposition framework, and the decision outputs — with all
> client-identifying information redacted.**

---

## TL;DR

This is the working artifact of a Marketing Mixed Model built to optimize
ticket sales for a touring immersive-show product across ~20 markets. For
each market the model produces:

1. **Variable importance** via NCA (Non-linear Component Analysis) and PCA
2. **Time-series forecasting** via SARIMA (with log-likelihood, p-values,
   seasonal strength, weekday/weekend seasonality)
3. **Price-elasticity curves** with quantified incremental ticket impact
4. **Decay rate** of marketing effectiveness over time post-launch
5. **Geotargeting efficiency** by income-cluster ZIP codes
6. **Three owner-bucketed recommendations** (Renewals / Media Buying / Systems)

The 19-sheet workbook is the canonical deliverable; this repo ships a fully
**anonymized copy** with the methodology, structure, and decision logic intact.

---

## The methodology — five techniques, one workbook

| # | Technique | Where it lives | What it answers |
|---|-----------|----------------|-----------------|
| 1 | **NCA** (Non-linear Component Analysis) | Per-city sheets, "NCA" column | Which input variables have a *necessary* contribution to the outcome? Reports sign + magnitude. |
| 2 | **PCA** (Principal Component Analysis) | Per-city sheets, PC1/PC2/PC3 | Reduces correlated demographic factors (income, education, retiree %, etc.) into orthogonal components with coefficients. |
| 3 | **SARIMA** (Seasonal ARIMA) | Per-city sheets, "Log Likelihood / p-value / seasonal strength" block | What's the forecasted 90-day outlook? How strong is weekly seasonality? Which day is peak? |
| 4 | **Hierarchical Bayesian** | Cross-city creative-test sheet | Across markets, which creative variant wins per income tier? Bayesian shrinkage pools information from low-data cells. |
| 5 | **Latent-class + Difference-in-differences** | CRM + UGC attribution cells | Segments customers by price sensitivity; isolates incremental ROAS from UGC distribution. |

Plus **price elasticity** (5% price cut → +1.2 incremental tickets) and
**decay rate** (post-launch ROAS over weeks).

---

## Workbook structure (19 sheets, fully anonymized)

### 14 per-city analysis sheets — `City_01` through `City_14`

Each city sheet follows a **6-section template**:

| Section | What it contains |
|---------|------------------|
| **Tactics to Try** | 3-5 concrete actions bucketed by owner (Renewals / Media Buying / Systems / Marketing) |
| **Executive Summary** | 90-day forecast · ROAS impact · elasticity curve · optimum ad spend range · decay rate · pricing read · risk assessment |
| **PCA Components** | PC1, PC2, PC3 with coefficients, plus the qualitative interpretation (e.g., "PC1: Overall Fit", "PC2: Search CPA, Age") |
| **NCA Importance** | New-customer-attributable drivers with sign (positive/negative coefficient) |
| **External Correlations** | Entertainment Spend, Household Income, Unemployment Rate, Median Income, Retiree %, etc. |
| **Model Fit Stats** | Log Likelihood · p-value · seasonal strength · high/low day · historical daily sales stats |

### 5 aggregator sheets

| Sheet | What |
|-------|------|
| **`Suggestions `** | All 22 markets × 3 owner buckets, with rationale notes |
| **`KPIs`** | Per-city summary: Geotargeting Efficiency, Occupancy Rate, ROAS, Decay Rate, Price Impact, Profitability, Net Income, Sales Projection |
| **`OctDec.24`** | Quarterly aggregate: 23-column model output with 71 live formulas (`=(O*0.1+O)` growth calcs, etc.) |
| **`Dashboard`** | 13-item roadmap for a Universal Analytics Dashboard (Lead / Support / Collaborator roles) |
| **`Sheet18`** | (placeholder) |

---

## The decision framework — three owner buckets

Every city ends with **3 categories of recommendations**, each owned by a
different team:

| Owner | Example recommendation |
|-------|------------------------|
| **Renewals** | "Reduce shows by 1 → +7% sales" / "Reduce shows by 2 → +8% sales" — capacity decisions |
| **Media Buying** | "Emphasize low-income segmentation" / "Shift budget to high-converting channels" — paid-media decisions |
| **Systems** | "Implement dynamic pricing (lower price range)" / "Midweek Specials for older demographic" — pricing & product decisions |

Plus a **fourth** category — `Owner TBC` — for items that need a
new/undetermined owner (e.g., "community-driven offline events").

---

## What was sanitized (and what wasn't)

This is a **public portfolio copy**. Client-identifying information has been
stripped:

| Sanitized | Replaced with |
|-----------|---------------|
| 22 real city names (Erie, Brussels, Vancouver, …) | `City_01`..`City_22` (consistent mapping) |
| Real financial values (ROAS 1.61, Net Income $35,682, Ad Spend $37,807) | `X.XX` / `$XX,XXX` placeholders (column structure preserved) |
| Author/collaborator names ("Pouya:", "Chris and Maisy") | `[Author]`, `[collaborator-A]`, `[collaborator-B]` |
| Specific budget thresholds ("$250-500", "CAC < $5") | Generic ranges ("low-mid 3-digit") |
| Google Sheets link (Dashboard F3) | `[redacted-link]` |

What was **kept intact**:

- All methodology text (NCA, PCA, SARIMA explanations)
- All qualitative labels (PC1: Overall Fit, PC2: Search CPA, Age, etc.)
- All owner-bucket labels (Renewals / Media Buying / Systems / Marketing)
- All column structure and the 71 live formulas
- The qualitative elasticity language (small price cut → +mid-single-digit %)

This means the workbook **demonstrates the framework** without
revealing the client's specific markets or actual financial performance.

---

## How to open this

The file is a standard `.xlsx`. Open in:

- **Microsoft Excel** (Windows / Mac)
- **LibreOffice Calc** (Linux / free)
- **Google Sheets** (File → Import)
- **Apple Numbers** (Mac)

The 71 formulas in the `OctDec.24` sheet will recompute live when you
change the input cells.

---

## What this demonstrates (for a portfolio reviewer)

If you're hiring for marketing analytics, marketing science, or
analytics-engineering, this workbook shows:

1. **Multi-method statistical fluency** — NCA, PCA, SARIMA, Hierarchical
   Bayesian, latent-class, diff-in-diff. Not just one technique used
   everywhere.
2. **Production-grade output design** — per-city template, owner-bucketed
   actions, qualitative + quantitative, decision-oriented.
3. **A real decomposition framework** — variable importance is signed
   (positive/negative), coefficients are reported, and recommendations
   are tied back to the model output explicitly.
4. **Decomposable, scalable design** — the per-city template is identical
   across 14 markets, so adding city #15 is a copy-paste + refit.
5. **Defensible anonymization** — the methodology is fully visible; only
   client-identifying data is stripped.

---

## What I'd do differently if I were rebuilding this in 2026

- **Move from spreadsheet to a SQL/Postgres-backed pipeline.** The current
  workbook is a great deliverable, but it doesn't scale to 50+ markets.
  Re-implementing in Python + Polars + DuckDB would let the same
  methodology produce a per-city PDF report automatically.
- **Add a CI/CA — confidence interval around the elasticity estimate.**
  A point estimate of "+1.2 incremental tickets" is useful; a 95% CI on
  that estimate is more honest.
- **Promote the diff-in-differences from a comment to a real analysis.**
  The Dearborn sheet has a "[Author]: Run a difference-in-differences
  model versus historical cohorts to isolate incremental ROAS from UGC
  distribution" — this was the next step but didn't ship.

---

## License & attribution

The methodology and workbook structure in this repository are MIT-licensed
and authored by **Pouya Zargar** in 2024.

The original analysis was performed for a confidential client engagement;
all client-identifying data has been removed. The methodology, framework,
and decision logic are the author's own work and are released publicly for
portfolio purposes.

```
MIT License — Copyright (c) 2024 Pouya Zargar
```

---

## File listing

| File | Description |
|------|-------------|
| `MMM_marketing_mixed_modeling_anonymized.xlsx` | The 19-sheet workbook (sanitized) |
| `README.md` | This file |
| `LICENSE` | MIT license |
| `.gitignore` | Standard Python + OS exclusions |
