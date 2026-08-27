# Does Raising Credit Limits Cause Higher Default Risk?

A causal inference study on the UCI *Default of Credit Card Clients* dataset (30,000 Taiwanese cardholders, 2005), completed for **Statistical Modeling & Computing**, Rutgers University, Spring 2026.

**Authors:** Shreyas Pantangi, Kanishk Deshwal

## Question

Banks observe that customers with higher credit limits tend to default *less*, not more. Is this a real causal effect of the credit limit itself, or is it selection bias — banks giving higher limits to people who were already less likely to default?

## Approach

1. **Baseline OLS** on demographics-only confounders (AGE, SEX, EDUCATION, MARRIAGE) — barely moves the estimate off the naive gap, suggesting demographics alone don't explain the selection.
2. **Proxy variable construction** — `FIN_STRESS`, `AVG_BILL`, `AVG_PAY`, `FRACTION_PAY` engineered from 6 months of billing/payment history.
3. **Mediator screening** — regress each proxy on treatment + confounders; a low R² (< ~8%) means the proxy reflects *pre-existing* financial health (confounder), while a high R² means it's a *consequence* of the credit limit (mediator). `FRACTION_PAY` (R² ≈ 10.2%) is excluded as a mediator; the rest are retained as confounders.
4. **Revised DAG** incorporating the proxy confounders (see `figures/revised_dag.png`).
5. **Four causal estimators** on the revised confounder set: OLS, nearest-neighbor matching (bias-adjusted), IPTW, and doubly robust estimation, each bootstrapped for 95% CIs.

## Result

All four methods agree: a high credit limit **reduces** default probability by roughly 9.5–11 percentage points. The most credible estimate (doubly robust) is **−9.5 pp** (95% CI: [−10.8, −8.3]). This is inconsistent with a moral-hazard story and instead points to favorable selection — and to income/employment status as the unmeasured confounders still driving some residual bias.

| Method | ATE | 95% CI |
|---|---|---|
| Naive difference in means | −12.5 pp | — |
| OLS (demographics only) | −11.6 pp | — |
| OLS (with proxy confounders) | −11.7 pp | — |
| Matching (bias-adjusted) | −10.8 pp | [−13.3, −8.3] |
| IPTW | −9.9 pp | [−11.2, −8.7] |
| **Doubly Robust (preferred)** | **−9.5 pp** | **[−10.8, −8.3]** |

## Repo contents

```
├── notebooks/
│   └── credit_limit_causal_analysis.ipynb   # full analysis: DAG, proxies, OLS, matching, IPTW, DR
├── report/
│   └── Final_Report.pdf                     # full written report
├── presentation/
│   ├── Final_Presentation.pdf               # slides (viewable on GitHub)
│   └── Final_Presentation.pptx              # slides (editable source)
├── figures/
│   └── revised_dag.png                      # final causal DAG
└── requirements.txt
```

## Reproducing the analysis

```bash
pip install -r requirements.txt
jupyter notebook notebooks/credit_limit_causal_analysis.ipynb
```

Data is pulled automatically at runtime from the UCI ML Repository (`ucimlrepo`, dataset id 350) — no manual download needed.

## Data source

Yeh, I. C., & Lien, C. H. (2009). *The comparisons of data mining techniques for the predictive accuracy of probability of default of credit card clients.* Expert Systems with Applications, 36(2), 2473–2480.
