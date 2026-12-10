# Supply Chain Fragility Manager

**Can public news data warn us before shipping through the world's chokepoints is disrupted?**

This project tracks daily ship traffic through six maritime chokepoints (Suez, Bab el-Mandeb, Cape of Good Hope, Strait of Hormuz, Bosporus, Taiwan Strait). It links that traffic to geopolitical events from public news data and tests whether machine learning can predict how much traffic will change over the next 14 days. India is the main case study, because much of its crude oil passes through Hormuz and the Red Sea.

B.Tech Major Project, Jaypee University of Information Technology (JUIT), Waknaghat. Group RG55: Aryan Gupta, Nishant, Raghav Agarwal, Romendra Singh. Supervisor: Dr. Rakesh Kanji.

![Test-period error of the baselines and XGBoost models](reports/figures/step5_mae_results.png)

## Key results

Test period 15 Jul 2024 – 8 Nov 2026, never used for training or tuning. Error is MAE in percentage points of a chokepoint's normal traffic (lower is better).

| | No change (baseline) | Persistence | XGBoost, traffic only | XGBoost + news |
|---|---|---|---|---|
| All test days | 6.59 | 9.29 | 6.61 | **6.57** |
| Disruption days (actual change > 10%) | 17.75 | 18.52 | **15.88** (−10.5%) | 16.17 (−8.9%) |
| Israel–Iran war, June 2025 (Hormuz) | 6.48 | 8.65 | 6.54 | **5.38** (−17%) |
| Hormuz closure, March 2026 | **31.41** | 42.38 | 33.28 | 33.24 |

What this shows:

- **On ordinary days, "predict no change" is very hard to beat.** Most two-week movements are noise around zero.
- **On disruption days, XGBoost is about 10% more accurate.** Most of that gain comes from traffic history and seasonality (the month).
- **News features help when a conflict builds up visibly.** In the June 2025 Israel–Iran war, the model with news was 17% more accurate, while the traffic-only model did no better than the baseline.
- **Sudden shocks cannot be predicted from this data.** Before the 2026 Hormuz closure the Gulf news signal was *below* normal. It jumped only on the day of the strikes, and Hormuz traffic then fell to about 3% of normal. That situation was far outside anything in the training data.
- **The model does not know the shipping network.** In a backtest on the 2023–24 Red Sea crisis, it predicted traffic at the Cape of Good Hope would fall when it actually rose, because ships were rerouting around Africa. Nothing in the features says which route is the detour.

These limits are why the next stages add a trade dependency graph and what-if scenarios instead of relying on forecasting alone.

![Israel–Iran war 2025 and Hormuz closure 2026: traffic, predictions and news signals](reports/figures/step5_hormuz_cases.png)

## Data

All sources are public.

| Source | What it gives | Coverage |
|---|---|---|
| [IMF PortWatch](https://portwatch.imf.org) | Daily transit counts and cargo capacity for 28 chokepoints, from satellite ship-tracking (AIS) data | 2019-01-01 → 2026-11-22 |
| [GDELT 2.0 Events](https://www.gdeltproject.org) (Google BigQuery) | Daily counts, tone and conflict intensity of news events in five regions around the chokepoints | 2018-12 → 2026-11 |
| [Geopolitical Risk (GPR) index](https://www.matteoiacoviello.com/gpr.htm), Caldara & Iacoviello | Daily global geopolitical risk, split into threats and acts | 2018-12 → 2026-11 |

ACLED conflict data was considered but not used, because its licence restricts machine-learning training.

## Method

```mermaid
flowchart LR
    A[PortWatch<br/>daily traffic] --> D[Model panel<br/>1 row per chokepoint per day]
    B[GDELT events<br/>by region] --> D
    C[GPR index] --> D
    D --> E[Time-based split<br/>+ 14-day embargo]
    E --> F[Baselines vs XGBoost<br/>with / without news]
    F --> G[Error by event,<br/>feature importance]
```

- **Target:** the change in average traffic over the next 14 days compared with the last 28 days, as a % of that chokepoint's normal traffic. Negative means disruption.
- **Features (48):** 8 "core" features (the chokepoint's own traffic history, day of week, month) and 40 "news" features (regional GDELT conflict counts, shares, tone and surges, plus the GPR index).
- **No look-ahead:** every feature uses only data available on that day. Thresholds and caps are learned from training data only. A deliberate "poison test" confirmed that future values cannot leak into the target.
- **Split:** train up to 30 Jun 2024, then a 14-day gap (the target looks 14 days ahead), then test from 15 Jul 2024. Settings were chosen on a validation window inside the training period using a rule fixed in advance. The test set was used once.
- **Model:** XGBoost regressor (300 trees, depth 3, pseudo-Huber loss), averaged over 5 random seeds. It is compared with two baselines: *no change* and *persistence* (repeat the last observed change).

## Repository structure

```
├── data/
│   ├── raw/                     PortWatch, GDELT and GPR files as downloaded
│   └── processed/               cleaned features, model panel, test predictions
├── notebooks/
│   ├── 01_explore_chokepoints   traffic patterns, Red Sea event study
│   ├── 02_event_features        GDELT and GPR features, data-quality checks
│   ├── 03_features              feature engineering, target, leakage tests
│   └── 04_model                 baselines vs XGBoost, ablation, importance, case studies
├── src/
│   ├── fetch_chokepoints.py     downloads PortWatch data from the IMF API
│   └── gdelt_query.sql          BigQuery query for daily regional GDELT features
└── reports/
    ├── figures/                 all figures used in the report
    └── step5_mae_overall.csv    headline results
```

## How to run

Requires Python 3.12+ (developed on Python 3.14, Windows).

```bash
git clone https://github.com/RaghavAgarwa010/supply-chain-fragility-manager.git
cd supply-chain-fragility-manager
python -m venv venv
venv\Scripts\activate          # Windows; on macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

All the data is already in the repo, so the notebooks run in order without downloading anything: open `notebooks/` and run 01 → 04. To refresh the traffic data, run `python src/fetch_chokepoints.py` from the project folder. To refresh GDELT, run `src/gdelt_query.sql` in Google BigQuery.

`requirements.txt` was generated on Windows, so it includes a Windows-only package (`pywinpty`). On macOS/Linux, install the main libraries directly instead: `pip install pandas xgboost scikit-learn matplotlib jupyter python-calamine requests`.

## Roadmap

- [x] Traffic data, Red Sea event study
- [x] News event features (GDELT, GPR) with data-quality handling
- [x] Leak-free feature engineering and target
- [x] Baselines vs XGBoost, news ablation, case studies
- [ ] Trade dependency graph from UN Comtrade (which countries and sectors depend on which chokepoint)
- [ ] Fragility Index combining model output with structural exposure
- [ ] What-if simulator (for example: "Hormuz closes for 30 days, what happens to India's crude imports?")
- [ ] SHAP explanations and an interactive Streamlit dashboard

## Acknowledgements

Traffic data: IMF PortWatch. Event data: The GDELT Project. Geopolitical Risk index: Dario Caldara and Matteo Iacoviello. Use of these datasets follows their respective terms.
