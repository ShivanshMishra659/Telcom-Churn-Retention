# 📉 Telecom Customer Churn: Who to Retain, and Is It Worth It?

**GCI World 2026 Final Assignment** · Shivansh Mishra

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-HistGradientBoosting-F7931E?logo=scikitlearn&logoColor=white)
![ROC-AUC](https://img.shields.io/badge/test%20ROC--AUC-0.695-1B365D)

[Results](#-results-at-a-glance) · [Revenue](#-where-the-revenue-is) · [Drivers](#-churn-drivers) · [Model](#-model) · [Impact](#-targeting-and-financial-impact) · [Limitations](#%EF%B8%8F-limitations) · [Run it](#-run-it)

## 🎯 Results at a glance

| Question | Answer |
|---|---|
| How much data? | 100,000 accounts, 100 columns after merging |
| Best model | HistGradientBoosting, test ROC-AUC **0.695** |
| How well does it rank risk? | Top 20% of scores captures **29.7%** of churners |
| Who to target first? | **7.3%** of the base: high revenue and high risk |
| Modelled base-case net impact per 100k | **$128k** in year 1, **$248k** a year after |

```mermaid
flowchart LR
    A[Client + Record] --> B[Cleaning] --> C[Feature engineering] --> D[3 models]
    D --> E[Probability recalibration] --> F[Priority quadrant] --> G[4 retention plays]
```

## 💰 Where the revenue is

The top 20% of subscribers bring in 42.2% of monthly revenue and pay about $47 a month in overage fees.

![Revenue share and overage fees by quintile](images/01_revenue.png)

## 🔍 Churn drivers

![Churn rate by equipment age, spending limit and household line status](images/02_drivers.png)

Churn rates here come from a roughly 50/50 sample, so compare the groups, not the absolute levels.

<details>
<summary><b>What each pattern suggests testing</b></summary>

| Pattern | Difference in sample churn | Idea to A/B test |
|---|---|---|
| Older handset | 41.8% (0–6 months) vs 57.9% (24+ months) | Early device upgrade |
| Spending limit active | 40.9% vs 51.0% without | Offer spending limits |
| Inactive line in household | 56.0% vs 48.5% | Household bundle offer |

These are associations. They do not show that changing the factor will reduce churn.
</details>

## 🤖 Model

Stratified 80/20 split, with imputers and encoders fitted on training data only.

| Model | ROC-AUC | PR-AUC | Brier | Top-10% lift |
|---|---|---|---|---|
| **HistGradientBoosting** | **0.6949** | **0.6828** | **0.2208** | **1.58** |
| Random Forest | 0.6736 | 0.6556 | 0.2282 | 1.51 |
| Logistic Regression | 0.6387 | 0.6209 | 0.2352 | 1.40 |

3-fold cross-validation ROC-AUC: 0.6906 ± 0.0032.

![ROC curves and decile lift](images/03_model.png)

<details>
<summary><b>SHAP feature impact</b></summary>

![SHAP summary plot](images/04_shap.png)

`ethnic` ranks first and `marital` fourth. These are sensitive attributes: the model should be retrained without them and audited for bias before any real use. Colour has no ordinal meaning for categorical features.
</details>

## 📊 Targeting and financial impact

Probabilities are recalibrated from the balanced sample to an assumed 1.5% monthly churn rate. The priority quadrant is the top 40% by revenue and the top 20% by risk.

![Priority matrix and scenario impact](images/05_impact.png)

<details>
<summary><b>The four retention plays</b></summary>

| Play | Subscribers per 100k | Avg monthly revenue |
|---|---|---|
| Household bundle | 1,630 | $102.90 |
| Early device upgrade | 2,910 | $86.74 |
| Plan right-sizing + spending limit | 1,785 | $112.86 |
| Usage-drop outreach | 990 | $78.45 |
</details>

<details>
<summary><b>Scenario assumptions</b></summary>

| Assumption | Conservative | Base | Optimistic |
|---|---|---|---|
| Save rate | 15% | 20% | 25% |
| Incentive cost per redemption | $140 | $120 | $100 |
| Redemptions per saved line | 1.8 | 1.5 | 1.3 |
| Year-1 net | $2k | $128k | $260k |

Shared: 65% gross margin, 12 extra months per save, $3 per contact, 4 contact waves a year, $150k build cost, $30k yearly maintenance.
</details>

## ⚠️ Limitations

- Save rates and costs are assumptions, not measured results. An A/B test is needed.
- Discrimination is moderate (AUC about 0.69).
- The 1.5% churn rate is an outside benchmark.
- The split is random, not time-based.
- The model uses sensitive demographic attributes (see SHAP above).

## 🚀 Run it

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
jupyter notebook Churn_for_Company_A.ipynb
```
## Live link (Demo)
#### https://churnlytics-web.onrender.com/
The data is not included (see [`data/`](data/README.md)). The notebook reads both files from `data/`.

## 📄 License

Code is released under the [MIT License](LICENSE). The course datasets are not covered.
