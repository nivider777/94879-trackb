# B3 — Healthy but Wrong?

**Bottom line:** The current data has one change: the bid-ask spread is exactly 4× larger on every row. Prediction quality did not change in a measurable way, but the model now raises fewer alerts (24 of 653 alerts suppressed). We recommend **no retraining**. Instead: investigate the data source, monitor the spread feature, and collect labels.

## 1. Baseline
- **Reference:** `data/challenges/b3_reference_features.csv` (653 rows). This is the same data the featurizer produces from `data/sample/sample_ticks.jsonl`, so it is also the data the model was trained on.
- **Current:** `data/challenges/b3_current_features.csv` (653 rows).
- The scorer stays healthy throughout (`/health` and `/score` both work). Infrastructure is not the problem.

## 2. Diagnosis — what changed
Tools:
- `monitoring/drift_report.py` (Evidently; HTML in `reports/`)
- our `monitoring/b3_analysis.py` (output in `results/b3/`)

| Feature | KS stat (p) | PSI | Reference median | Current median | Drift? |
|---|---|---|---|---|---|
| midprice_returns | 0 (1.0) | 0 | 0 | 0 | No |
| **spread_normalized** | **0.956 (≈0)** | **8.2** | **9.8e-08** | **3.9e-07** | **Yes** |
| order_book_imbalance | 0 (1.0) | 0 | -0.60 | -0.60 | No |
| trade_intensity | 0 (1.0) | 0 | 237 | 237 | No |

Evidently also flags 1 of 4 features (25%).

**Structural check:**
- Both files have the **same timestamps**.
- Price, midprice, returns, imbalance and trade intensity are **identical** on every row.
- `spread_normalized` is **exactly ×4.0 on every row**.
- 100% of current rows are above the reference p95; 2% are above the reference maximum.
- In dollars, the spread went from a median of **$0.01 to $0.04** (p95: $0.02 → $0.08).

**Domain meaning:** a wider spread means thinner liquidity and higher trading costs. But real liquidity shocks are uneven and also move other features (order-book quantities, activity, price moves). A perfectly uniform ×4 with nothing else changing looks more like a **data-source or pipeline change** (quote source, tick size, or units) than a market event.

## 3. Interpretation and falsifier
- **What drift shows:** the model's inputs changed.
- **What drift cannot show by itself:** that predictions got worse. That needs outcome labels.
- **Our interpretation:** the spread change shifts the model's alerts, but it does not measurably reduce prediction quality.
- **Falsified if:** on labelled current data, PR-AUC or ROC-AUC clearly drops compared with the reference.

## 4. Validation — does the change hurt the model?
Here we *can* check quality, because the starter kit's label (`label_spikes`: forward 20-tick std of `midprice_returns` ≥ 90th percentile) depends only on `midprice_returns`. That column is identical in both files, so the labels are identical too.

Model: replica of `train_baseline.py` trained on the reference data (`b3_analysis.py --model none`).

| | Reference | Current |
|---|---|---|
| PR-AUC | 0.118 | 0.117 |
| ROC-AUC | 0.541 | 0.537 |
| Label base rate | 0.103 | 0.103 |
| Mean score | 0.538 | 0.522 |
| Alert rate (score ≥ 0.5) | 63.6% | 59.9% |
| Alert decisions changed | — | **24 of 653** (all alert → no alert) |

- **Quality:** no measurable change.
- **Behaviour:** the model raises fewer alerts. Spread has its largest weight (standardized coefficient −1.40, negative), so a wider spread lowers the score.

Where the score changes come from (see `results/b3/b3_spread_and_scores.png`):
- **Typical rows** ($0.01 → $0.04): the score falls by only about 0.013. That is still enough to push the 24 borderline alerts (reference score 0.50–0.535) just below the 0.5 threshold.
- **13 rows (2%)** whose spread was already wide ($0.6–$1.75 → $2.4–$7.0) are pushed above the reference maximum, and their score collapses to about 0. None of these 13 had been alerts.

## 5. Response (operational, not code)
1. **Do not retrain now.** There is no evidence of lower quality. If the ×4 is a pipeline bug, retraining would build the bug into the model.
2. **Investigate and escalate the source.** Ask the data owner, and compare raw `best_bid`/`best_ask` in `ticks.raw` against the feature output.
3. **Monitor and alert:**
   - PSI/KS on `spread_normalized` against the reference
   - flag requests above the training maximum
   - track the alert rate
4. **Collect labels.** Labels become available 20 ticks later, so track live PR-AUC. Retrain only if (a) the shift is confirmed real **and** (b) labelled current data shows a quality drop.

## 6. Tradeoffs, risks and limitations
- **Muted alerts:** while we investigate, about 6% of alerts (24 of ~415) stay suppressed. If the wider spread is real, the model mutes alerts exactly when liquidity is thin.
- **Alert fatigue:** with 653 rows, KS/PSI flag even small changes on a heavy-tailed feature. A drift alert should trigger a review, not automatic action.
- **Weak model:**
  - ROC-AUC ≈ 0.54, measured in-sample on 653 rows.
  - The alert rate is about 6× the base rate.
  - "No degradation" only means "no worse than an already weak model".
- **Same-data labels:** the labels come from the same price data, not independent outcomes. They work here only because the drifted feature is not part of the label.
- **Reproducibility:** the numbers above come from the replica model. If the team uses its deployed `models/artifacts/model.pkl` instead (`python monitoring/b3_analysis.py`), report those numbers instead. The conclusion should stay the same, but the flip count may differ.

## Reproduce
```bash
python monitoring/drift_report.py --reference data/challenges/b3_reference_features.csv --current data/challenges/b3_current_features.csv --out results/b3/drift_report.html
python monitoring/b3_analysis.py --model none
```
Evidence (all in `results/b3/`):
- `drift_report.html`: Evidently report, reference vs. current
- `evidently_summary.txt`: text summary of the Evidently result (1 of 4 drifted, per-feature K-S p-values)
- `b3_analysis_output.txt`, `b3_drift_stats.csv`, `b3_scores.csv`: team analysis output
- `b3_spread_and_scores.png`: figure
