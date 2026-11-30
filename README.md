# Medicaid Expansion and Health-Insurance Coverage

A staggered difference-in-differences study of the ACA Medicaid expansions using
2.6 million American Community Survey records, built with **SQL (DuckDB)** and
**Python**.

**→ [Read the analysis notebook](notebook/medicaid_expansion_analysis.ipynb)**

![Event study: TWFE vs Callaway–Sant'Anna](outputs/event_study_twfe_vs_cs.png)

## Question

Between 2014 and 2016, 31 states and DC expanded Medicaid to adults with incomes
up to 138% of the federal poverty line; 19 states did not. Among the low-income
adults the policy targeted, how much did expansion:

1. increase **Medicaid** coverage,
2. reduce the **uninsured** rate, and
3. crowd out **private** coverage?

## Results

| Outcome | TWFE (pp) | Callaway–Sant'Anna (pp) | Pre-trends |
|:--|--:|--:|:--|
| Medicaid | **+11.6** (1.3) | **+11.9** (1.4) | flat |
| Uninsured | **−6.5** (1.4) | **−7.0** (1.4) | flat |
| Private coverage | **−4.8** (0.6) | **−4.3** (0.7) | not flat, interpret with care |

*Percentage-point effects; standard errors clustered by state in parentheses.*

- Expansion raised Medicaid coverage by about **12 pp** and cut uninsurance by
  about **7 pp**. Both effects were fully in place within two years.
- Private coverage fell about 4–5 pp relative to non-expansion states. Part of
  that gap reflects Marketplace subsidies, which in 2014 became available to
  adults at 100–138% FPL **only in non-expansion states**, so it is best read as
  an upper bound on crowd-out.
- The heterogeneity-robust **Callaway–Sant'Anna** estimator matches TWFE to
  within 0.6 pp, so staggered-timing bias is not driving the results.

## What this project demonstrates

| Skill | Where |
|:--|:--|
| **SQL**: CTEs, `CROSS JOIN` panel construction, `CASE` recodes, joins, weighted aggregation, `COPY … TO parquet` | §2 of the notebook. A single query scans the 7 GB raw CSV out-of-core and writes a 10 MB Parquet analysis file. |
| **Causal inference**: two-way FE DiD, event studies, joint pre-trend tests, Callaway–Sant'Anna (2021) | §3–5 |
| **Python**: pandas, pyfixest, csdid, matplotlib; reproducible, path-independent notebook | throughout |

## Data

- **ACS microdata**: [IPUMS-USA](https://usa.ipums.org), ACS 1-year samples
  2010–2018. Variables: `YEAR STATEFIP PERWT AGE POVERTY HCOVANY HCOVPRIV HINSCAID`.
  IPUMS terms don't allow redistribution, so the raw extract is not in this repo.
  Download it yourself and save it as `data/raw/usa_00017.csv`.
- **Expansion dates**: [`data/medicaid_expansion_states.csv`](data/medicaid_expansion_states.csv)
  (included).

Sample: adults 19–64 with family income ≤ 138% FPL.

## Reproduce

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace notebook/medicaid_expansion_analysis.ipynb
```

The first run builds `data/processed/acs_analysis.parquet` from the raw extract
(a few minutes). Later runs reuse it, and the full notebook runs in about a minute.

## Repository layout

```
data/medicaid_expansion_states.csv     expansion dates (input)
notebook/medicaid_expansion_analysis.ipynb   main analysis
notebook/clean_ipums.ipynb, ipums_notebook.ipynb   earlier exploratory work
outputs/                               figures
stata_to_sql_cheatsheet.md             Stata → SQL reference notes
```
