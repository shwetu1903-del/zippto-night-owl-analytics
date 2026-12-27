# Zippto Night Owl — Unit Economics & Free-Delivery Experiment Analysis

AccioJob India AI Open (Round 2) submission evaluating night-versus-day unit economics, operational performance, and the `free_delivery` vs. `control` experiment for **Zippto Night Owl**.

## Project Summary

This project audits, cleans, and analyzes multi-table operational and financial data (`orders.csv`, `customers.csv`, `stores.csv`, `riders.csv`, `cost_rider_by_hour.csv`, `experiment_assignment.csv`, and `cost_sheet.json`) to produce reconciled unit economics, experiment lift metrics, and executive recommendations.

- **Data Engineering & Auditing:** Cleaned raw orders, quarantined test rows, verified zero unmatched foreign keys, and assembled a unified `orders_master.csv` dataset (**335,647 rows × 29 columns**).
- **Analytics & Deliverables:** Completed requirements **M1–M7** and answered **12 core business questions**, covering unit economics, weekly experiment novelty/trend effects, city & hour-band profitability, and store-level drilldowns.
- **Executive Communication:** Synthesized analytical decisions, supporting evidence, and key operational risks into a 1-page CFO Memo (`Zippto_Night_Owl_CFO_Memo_M6.pdf`).

## Interactive Dashboard (Tableau Public)

- **Live Dashboard:** [View Zippto Night Owl Dashboard on Tableau Public](https://public.tableau.com/views/ZipptoNightOwlDashboard/ZipptoNightOwlDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
- **Views Included:**
  1. **KPIs:** Orders, GMV, Net Revenue, Margin Ex Store Sum, and On-Time Rate (%)
  2. **Experiment Lift:** `control` vs. `free_delivery` comparison
  3. **Weekly Trend:** `Week Since Launch` segmented by `Experiment Group`
  4. **City & Hour Band:** Margin Ex Store Sum and On-Time Rate (%) across cities and hour bands
  5. **Store Drilldown:** Store-level table sorted descending by Margin Ex Store Sum

## Repository Contents

| File | Description |
| :--- | :--- |
| `Zippto_Night_Owl_CFO_Memo_M6.pdf` | 1-page CFO Memo detailing recommendations, evidence, and risks |
| `answers_12_questions.md` / `.csv` | Answers to the 12 core business questions |
| `city_night_unit_economics.csv` | Aggregated night unit economics by city |
| `experiment_m4_summary.csv` | Summary results for the M4 `free_delivery` vs. `control` experiment |
| `experiment_weekly_novelty.csv` | Weekly experiment trend and novelty analysis |
| `orders_master.zip`, `orders_clean.zip`, `orders_delivered_clean.zip` | Zipped datasets (compressed to stay within GitHub's 25 MB browser upload limit) |
| `orders_refunds_clean.csv` | Cleaned refunds dataset |
| `Analysis.ipynb` | End-to-end Jupyter Notebook *(upload if not yet added)* |

## M7: AI-Judgment & Verification Note

AI assistance was used during this project for debugging, syntax troubleshooting, structuring documentation, and guiding dashboard setup. Every analytical decision, data reconciliation step, and metric was independently verified:

- **Reconciliation & Data Quality:** Manually verified row counts, deduplication, test-row quarantine, and foreign-key integrity (zero unmatched keys) before finalizing `orders_master.csv`.
- **Debugging & Edge-Case Fixes:** Resolved environment and code issues directly in VS Code / Python—including `ModuleNotFoundError` / `pip` errors, missing `tabulate` during table export, and an `experiment_group` `KeyError` during the M4 experiment analysis.
- **Weighted Metrics in Tableau:** Used weighted calculated fields (`On-Time Rate (%)`, `Net Margin Rate (%)`, and `AOV`) rather than averaging pre-aggregated row percentages.
- **Tooling Adaptation:** Transitioned from Streamlit to **Tableau Public** after encountering local `pip` environment errors so reviewers could access a reliable, login-free interactive dashboard.
