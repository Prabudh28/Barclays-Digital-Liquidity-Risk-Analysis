# Barclays: Basel III Liquidity Risk & Digital Transformation

MSc FinTech project (Banking Technology module, University of Westminster, 2025). It models Barclays PLC's short-term liquidity under Basel III from the 2023 and 2024 annual reports, stress-tests it, and recommends where AI, cloud and blockchain could strengthen liquidity risk management and regulatory reporting.

![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Basel III](https://img.shields.io/badge/Basel%20III-LCR%20%7C%20HQLA-1f4e79?style=for-the-badge)

## Problem

Is Barclays holding enough high-quality liquid assets to survive a 30-day stress period, how sensitive is that buffer to a deposit run, and which technology investments would make liquidity monitoring faster and more reliable?

## Approach

1. **Lagged Reserve Accounting (LRA):** reserve requirement from average daily balances, base reserve and final reserve for each year.
2. **Liquidity Coverage Ratio (LCR):** built HQLA from balance-sheet items with Basel III haircuts (Level 1 at 100%, Level 2A at 85%, Level 2B at 50%) and checked the 40% / 15% caps. Net outflows use deposit run-off rates by depositor type (banks, commercial, UK and international consumers), with inflows capped at 75% of outflows.
3. **Stress test:** shocked cash outflows by +15% with HQLA held constant.
4. **Strategy:** mapped the results to mitigation options and a digital roadmap.

## Results

| Metric | 2023 | 2024 |
|---|---|---|
| Average daily balance (LRA) | £53.9bn | £56.1bn |
| Base reserve | £8.09bn | £8.42bn |
| Final reserve | £7.09bn | £6.42bn |
| Base-case LCR (own model) | 102% | 111% |
| LCR reported by Barclays | 161% | 172% |
| LCR under +15% outflow shock | n/a | ≈96.8% (below the 100% floor) |

LCR figures are reproduced exactly by `models/lcr-model-2023-2024.xlsx`. LRA figures are worked in the report appendix.

- The gap between the modelled and reported LCR comes from items the public balance sheet cannot show: regulatory HQLA eligibility and off-balance-sheet treatment.
- The bank meets the Basel III minimum in the base case, but a moderate outflow shock pushes it below 100%, so the buffer is thinner than the headline ratio suggests.

## Recommendations

- **ML-driven liquidity forecasting** and cloud-based, real-time reserve monitoring.
- **Blockchain** for AML checks and inter-bank payments, to cut reconciliation time and improve auditability.
- **Automated regulatory reporting** aligned with the Basel III end-game standards.
- **Stronger contingency funding plans**, with more frequent stress testing and more diversified funding.

## Files

| Path | Contents |
|---|---|
| `report/barclays-liquidity-risk-report.pdf` | Full report (23 pages), including LRA workings |
| `models/lcr-model-2023-2024.xlsx` | HQLA, run-off, inflow and LCR workings for both years |

**Source data:** [Barclays PLC Annual Reports 2023 and 2024](https://home.barclays/investor-relations/reports-and-events/annual-reports/) (not stored in this repo).

## Skills

Basel III liquidity regulation (LCR, HQLA, run-off rates) · Lagged Reserve Accounting · stress testing · financial modelling in Excel · reading bank annual reports · fintech strategy
