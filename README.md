# A-B-Test-Significance-Analysis
Automated calculation of statistical significance for four conversion metrics across several A/B tests of an online store, in total and across segments (device, continent, channel, country), with an interactive Tableau dashboard built on the results.

# A/B Test Significance Analysis: Python + BigQuery + Tableau

Automated calculation of statistical significance for four conversion metrics across several A/B tests of an online store, in total and across segments (device, continent, channel, country), with an interactive Tableau dashboard built on the results.

**Tableau dashboard:** [open on Tableau Public](https://public.tableau.com/views/ABTestSignificance_17979641580740/ABTestSignificance?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
**Notebook:** [`ab_test_significance.ipynb`](ab_test_significance.ipynb) (open in Google Colab)
**Results file:** [`data/ab_test_significance_results.csv`](data/ab_test_significance_results.csv)

![Dashboard](images/ab_test_significance_dashboard.png)

---

## Project goal

Online calculators are fine for a single comparison, but they do not scale. The goal was to replace them with a reproducible Python script that:

1. pulls A/B test data from BigQuery;
2. calculates statistical significance for any number of metrics using loops and arrays (no hard-coded metric count);
3. slices every result by segment;
4. produces one CSV that feeds a Tableau dashboard.

## Data

Source: BigQuery dataset `data-analytics-mate.DA` (tables `ab_test`, `session`, `session_params`, `event_params`, `order`, `account_session`).

A single SQL query returns the data in long format: one row per **date × country × device × continent × channel × test × test group × event**, with the event count in `value`. Besides raw events it adds three derived indicators: `session` (unique sessions), `session with orders` and `new account`.

- 4 A/B tests, 2 groups each (group 1 = control, group 2 = variant)
- 4 metrics, all defined as event count per session:

| Metric | Numerator event | Denominator |
|---|---|---|
| `add_payment_info` | `add_payment_info` | `session` |
| `add_shipping_info` | `add_shipping_info` | `session` |
| `begin_checkout` | `begin_checkout` | `session` |
| `new_accounts` | `new account` | `session` |

## Method

For each test, metric and segment the notebook runs a **two-sided two-proportion z-test**:

- pooled rate `p = (x₁ + x₂) / (n₁ + n₂)`
- standard error `SE = √(p(1 − p)(1/n₁ + 1/n₂))`
- `z = (conv_variant − conv_control) / SE`, `p-value = 2 · (1 − Φ(|z|))`
- **significant** if `p-value < 0.05`
- `metric_change` = relative change of the variant versus the control, in %

Additional safeguards:

- **Validity check (`test_valid`):** at least 100 sessions per group and at least 5 expected events and non-events in each group; otherwise no significance is assigned. This matters for small segments such as rare countries.
- **95% confidence interval** for the difference in conversion rates.
- **Multiple-comparison correction** (Benjamini–Hochberg): with hundreds of segment-level tests, some "significant" results appear by chance. `p_value_adj` and `significant_fdr` flag results that survive the correction.
- **Group balance check (Sample Ratio Mismatch):** a chi-square test confirms that sessions are split evenly between the groups.

### Validation

The implementation was verified three ways, with assertions inside the notebook:

- against the online chi-squared calculator used in the course (14/100 vs 20/100 gives p = 0.26);
- against `statsmodels.proportions_ztest` for every valid result (maximum difference below 1e-9);
- z² equals the chi-square statistic without continuity correction.

The totals also match the reference values provided in the course materials.

## Output file

`ab_test_significance_results.csv`: 1,968 rows, 22 columns. It contains the counts, conversion rates, `metric_change`, `z_stat`, `p_value`, `significant`, the segment (`segment_type`, `segment_value`), confidence interval bounds, adjusted p-values and the validity flag. Rows with `segment_type = total` give the whole-test results.

## Key findings

| Test | Result (variant vs. control) |
|---|---|
| **1** | Clear improvement: `add_payment_info` **+12.54%** (p = 0.0001), `add_shipping_info` **+6.56%** (p = 0.009), `begin_checkout` **+6.66%** (p = 0.003). All three survive the multiple-comparison correction. `new_accounts` −3.35% is not significant (p = 0.12). |
| **2** | No statistically significant change in any metric (all p > 0.2). |
| **3** | `begin_checkout` fell by **3.35%** (p = 0.012), a borderline result after correction (adjusted p = 0.048). Other metrics unchanged. |
| **4** | `begin_checkout` −2.35% (p = 0.046) and `new_accounts` −3.36% (p = 0.018) are significant before correction, but **not after it** (adjusted p = 0.092 and 0.070). Treat as suggestive, not conclusive. |

- In Test 1 the effect is concentrated on **desktop** (payment +11.4%, shipping +12.2%, checkout +14.3%) and on **mobile** payment (+17.1%). Tablet shows significant declines, but it is a very small segment, so this should be interpreted with caution.
- Only Test 1 shows a consistent, robust positive effect across the checkout funnel.

## Dashboard (Tableau Public)

Built from the results CSV, with filters for **Test Number** and **Segment Type**:

- **KPI cards:** conversion rate of control and variant and the metric change for each metric, colored by significance
- **Confidence interval chart:** difference in conversion with 95% CI
- **Significance table:** conversion rates, change, p-value, adjusted p-value, z-statistic
- **All tests overview:** significance of every metric in every test at a glance
- **Segment explorer:** where the change is significant (by device, continent, channel, country)
- A text block that explains the logic of the Python calculation and links to the notebook.

## Challenges and decisions

- **Scalable design.** Only the metric names and their definitions are hard-coded (a `METRICS` dictionary). Adding a metric is one line; the loops handle all tests and segments.
- **Too many comparisons.** Calculating significance for every segment inflates false positives, so the results include corrected p-values and the notebook highlights only findings that survive the correction.
- **Unreliable small samples.** Segments with too little data are marked invalid instead of reporting a misleading p-value.
- **Trust in the numbers.** Every calculation is cross-checked against an independent implementation before the file is exported.

## Tools

`Python` · `pandas` · `NumPy` · `SciPy` · `statsmodels` · `matplotlib` · `seaborn` · `Google BigQuery (SQL)` · `Google Colab` · `Tableau Public`
