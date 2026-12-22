# Credit Card Default & Financial Risk Analytics

Standalone financial risk analysis of **30,000** credit card accounts using the official [UCI Default of Credit Card Clients Dataset (ID 350)](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) (April–October 2005, amounts in New Taiwan Dollars `NT$`).

## Business Problem

Headcount default rates alone do not show how much credit exposure is actually at risk. This project evaluates:
1. **Exposure-weighted default risk** (share of credit limits and positive statement balances held by defaulters).
2. **Billing & repayment ratios** using proper chronological lag alignment (`PAY_AMT1 / BILL_AMT2`, ..., `PAY_AMT5 / BILL_AMT6`).
3. **Delinquency roll-rates** (`PAY_2` August 2005 → `PAY_0` September 2005) and repayment trajectories.
4. **Effect-size statistical testing** (Bonferroni-corrected $\alpha_{\text{adj}} = 0.0125$) and a **leakage-free Logistic Regression baseline** with validation-tuned thresholding and a demographic fairness ablation.

## Repository Contents

- `credit_card_default_risk_analysis.ipynb` — Complete 16-section notebook (programmatic in-memory UCI download, auditing, EDA, exposure analysis, roll-rates, segmentation, hypothesis tests, and Logistic Regression baseline).
- `requirements.txt` — Minimal Python dependencies used in the notebook (including `xlrd` for parsing the UCI `.xls` file).
- `README.md` — Project overview, verified metrics, and local setup instructions.

## Key Verified Results

| Area | Metric / Finding |
| :--- | :--- |
| **Dataset Dimensions** | `30,000` rows × `25` columns (`0` missing values; `22.12%` October 2005 default rate) |
| **Exposure at Risk** | Defaulters hold **`17.18%`** of `LIMIT_BAL` (`NT$ 863.4M / NT$ 5,024.5M`) and **`20.94%`** of positive Sep balances (`NT$ 322.0M / NT$ 1,537.4M`) |
| **Utilization & Lagged Pay** | Over-limit (`>100%`, `n=2,115`) default rate **`30.07%`** vs. **`16.93%`** for `0–30%`; lagged pay-to-bill median **`5.54%`** (default) vs. **`8.80%`** (non-default) |
| **Delinquency Roll-Rates** | `48.50%` of Aug `2+` mo delayed accounts stay `2+` mos late in Sep (**`71.34%`** Oct default) vs. **`38.03%`** for the `10.14%` who catch up to `Current` |
| **Hypothesis Tests** | Delay group vs. default: $\chi^2 = 4,498.31$, Cramér's $V = 0.3872$ (`11.71%` / `29.82%` / `52.84%`); `LIMIT_BAL` $r_{rb} = -0.2356$; Lagged Pay-to-Bill $r_{rb} = -0.2208$; Utilization $r_{rb} = +0.1015$ |
| **5-Fold CV ROC-AUC** | **`0.7277 ± 0.0103`** (`StratifiedKFold` on `80%` development set, `n=24,000`) |
| **Untouched Test Set (`n=6,000`)** | At validation-selected threshold **`0.60`** (Val F1 `0.5025`): **ROC-AUC `0.7140`**, **PR-AUC `0.4959`**, **Accuracy `0.7953`**, **Precision `0.5446`**, **Recall `0.4559`**, **F1 `0.4963`** |
| **Fairness Ablation (No `SEX` / `MARRIAGE`)** | Test **ROC-AUC `0.7106`** (`-0.0034`), **PR-AUC `0.4928`** (`-0.0031`), **Recall `0.4514`** (`-0.0045`), **F1 `0.4924`** (`-0.0039`) |

## How to Run Locally

```bash
git clone https://github.com/Atharvv69/credit-card-default-risk-analytics.git
cd credit-card-default-risk-analytics
pip install -r requirements.txt
pip install jupyter
jupyter nbconvert --to notebook --execute --inplace credit_card_default_risk_analysis.ipynb
```

Or open `credit_card_default_risk_analysis.ipynb` directly in JupyterLab / VS Code and run all cells (internet access is required on run to fetch the UCI `.zip` archive in memory).
