# Tata Consumer–Mrs. Bectors hypothetical M&A case study

A completed investment-banking project evaluating a **hypothetical 100% acquisition of Mrs. Bectors Food Specialities by Tata Consumer Products**. Financial data is updated through **H1 FY2027 (30 September 2026)**, and the valuation date is **27 November 2026**.

> This is an educational case study. It is not an announced transaction, fairness opinion, investment recommendation or investment advice.

## Updated headline conclusion

The modeled offer is **INR 274.51 per share**, representing a 20% premium to the target's 27 November 2026 share price. The model now uses FY2027E as the DCF, comparable-company, synergy and EPS base.

| Method | Implied value per share |
|---|---:|
| DCF | INR 156.92 |
| Median comparable companies | INR 261.49 |
| Modeled offer | INR 274.51 |

All three modeled synergy cases remain dilutive to Tata Consumer EPS:

| Scenario | Synergy as % of FY2027E target revenue | EPS accretion / (dilution) |
|---|---:|---:|
| Low | 2.0% | (2.6%) |
| Base | 3.0% | (1.7%) |
| High | 4.0% | (0.7%) |

The estimated EPS-breakeven synergy declined to approximately **4.8% of FY2027E target revenue**, but remains above the modeled range. The recommendation is therefore **not to proceed at the modeled price and funding mix** without a lower purchase price, reduced debt funding or validated recurring synergies above breakeven.

## Latest operating data

| Company | Period | Revenue | EBITDA | PAT / group net profit |
|---|---|---:|---:|---:|
| Tata Consumer | H1 FY2027 actual | 11,010 | 1,524 | 897 |
| Tata Consumer | FY2027E | 22,824 | 3,282 | 1,829 |
| Mrs. Bectors | H1 FY2027 actual | 1,179.3 | 154.6 | 84.5 |
| Mrs. Bectors | FY2027E | 2,320.8 | 310.7 | 169.0 |

Currency: INR crore. FY2027E values are analyst estimates, not reported full-year results.

## Deliverables

| File | Purpose |
|---|---|
| [`deliverables/tata_consumer_mrs_bectors_model.xlsx`](deliverables/tata_consumer_mrs_bectors_model.xlsx) | Seven-sheet formula-driven valuation and deal model |
| [`deliverables/tata_consumer_mrs_bectors_pitchbook.pptx`](deliverables/tata_consumer_mrs_bectors_pitchbook.pptx) | Editable eight-slide investment-banking pitchbook |
| [`deliverables/tata_consumer_mrs_bectors_pitchbook.pdf`](deliverables/tata_consumer_mrs_bectors_pitchbook.pdf) | Eight-page shareable pitchbook |
| [`deliverables/executive_summary.pdf`](deliverables/executive_summary.pdf) | One-page transaction summary |
| [`docs/EXECUTIVE_SUMMARY.md`](docs/EXECUTIVE_SUMMARY.md) | Reviewable text conclusion |
| [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md) | Valuation and accretion/dilution formulas |
| [`docs/SOURCES.md`](docs/SOURCES.md) | Source register and fact/assumption classification |

## Workbook structure

1. **Cover** — scope, dates, currency and recommendation.
2. **Historical Financials** — FY2024-FY2026 actuals, H1 FY2027 actuals and FY2027E.
3. **DCF** — FY2028-FY2032 forecast, free cash flow, terminal value and equity bridge.
4. **Comparable Companies** — illustrative peer multiples applied to FY2027E EBITDA.
5. **Deal Model** — offer premium, funding, synergies and EPS impact.
6. **Sensitivity** — WACC and terminal-growth valuation matrix.
7. **Sources** — data classification and limitations.

Blue cells represent editable assumptions. Green cells highlight key outputs. The workbook is formula-driven and configured for recalculation when opened.

## Pitchbook structure

The eight slides cover transaction overview, strategic rationale, latest interim data, historical performance, valuation, funding, EPS impact, recommendation and risks.

## Source highlights

Tata Consumer H1 FY2027 values combine its [Q1 FY2027 results](https://www.tataconsumer.com/news/results-quarter-ended-30th-june-2026) and [Q2 FY2027 press release](https://www.tataconsumer.com/sites/g/files/gfwrlq316/files/2026-10/102626_TCPL_Q2FY27%20Press%20Release.pdf). Mrs. Bectors H1 FY2027 values use the [NSE-filed Q2 FY2027 release](https://nsearchives.nseindia.in/corporate/BECTORFOOD_04112026184705_MBFSL_Q2FY27_PressRelease.pdf) and Q1 result coverage documented in [`docs/SOURCES.md`](docs/SOURCES.md). The target's share-price reference comes from the [Upstox market page](https://upstox.com/stocks/mrs-bectors-food-spe-ltd-share-price/).

Source descriptions are paraphrased for licensing compliance. See the source register for approximations and assumptions.

## Regenerate and validate

Requires Python 3.11 or later. No third-party packages are required.

```bash
cd tata-consumer-mrs-bectors-ma
python scripts/model.py
python scripts/generate_artifacts.py
python scripts/validate_deliverables.py
```

The validator checks model reconciliation, funding percentages, input/output consistency, XLSX/PPTX package integrity, workbook formulas, slide count and PDF page count.

## Key limitations

- The transaction is fictional.
- FY2027E values are analyst estimates built from H1 FY2027 actuals and estimated H2 results.
- Target cash, debt and acquirer share count contain documented approximations.
- Peer multiples are illustrative and should be refreshed before real use.
- The merger screen excludes purchase-accounting amortization, transaction fees, integration costs and foregone interest on cash.
- The model should not be used for a real transaction or investment decision.

## Resume description

**Hypothetical M&A Valuation and Deal Analysis — Tata Consumer / Mrs. Bectors**

- Built a formula-driven DCF and comparable-company valuation model using audited FY2024-FY2026 results and H1 FY2027 interim data.
- Modeled acquisition premium, cash/debt funding, recurring synergies and EPS accretion/dilution across three scenarios.
- Prepared an eight-slide investment-banking pitchbook presenting strategic rationale, updated valuation, transaction impact, breakeven synergies and key risks.
