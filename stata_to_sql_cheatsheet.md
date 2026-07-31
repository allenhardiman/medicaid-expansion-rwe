# Stata → DuckDB SQL Cheat Sheet

A translation reference for the Medicaid-expansion rebuild. Every example uses this
project's columns: `PERWT` (person weight), `MEDICAID`, `INSURED`, `STATEFIP`, `YEAR`,
`AGE`, `INCTOT`, `POVERTY`, `ADULT_19_64`. Assume the "table" is a cleaned ACS file read
in place:

```sql
FROM read_csv_auto('data/processed/acs_2014_clean.csv')
```

---

## 0. The one mental-model shift

Stata is **imperative and stateful**: there is one dataset in memory, and you issue
commands that mutate it in sequence (`gen`, `replace`, `drop`, `collapse`). Each line
changes the state for the next line.

SQL is **declarative and set-based**: you describe the result you want in a single
query, and the engine figures out how to produce it. There is no "current dataset" being
mutated — every query reads inputs and returns a fresh result. You don't step through
rows; you state a rule that applies to all of them at once.

Practical consequence: things you'd do as a *sequence of commands* in Stata become a
*chain of CTEs* (`WITH` blocks) in SQL — each CTE is like a named intermediate dataset.
That chain is the single biggest habit to build.

---

## 1. Clause order (the query skeleton)

SQL clauses must appear in this order. The engine also *evaluates* them roughly in this
order, which explains most surprises:

```sql
SELECT   ...            -- 5. what columns to output (evaluated late!)
FROM     ...            -- 1. the input table(s)
WHERE    ...            -- 2. row filter BEFORE grouping
GROUP BY ...            -- 3. collapse to groups
HAVING   ...            -- 4. row filter AFTER grouping
QUALIFY  ...            -- 4b. filter on window-function results (DuckDB)
ORDER BY ...            -- 6. sort
LIMIT    ...            -- 7. keep first N rows
```

Key gotcha: because `WHERE` runs before `SELECT`, you **cannot** reference an alias you
created in `SELECT` inside `WHERE`. Repeat the expression, or wrap it in a CTE.

---

## 2. Core verb translations

| Stata | SQL | Notes |
|---|---|---|
| `use data.dta` | `FROM read_csv_auto('data.csv')` | DuckDB reads the file in place; no import |
| `keep if age>=19` | `WHERE age >= 19` | filter rows |
| `drop if age<19` | `WHERE NOT (age < 19)` / `WHERE age >= 19` | SQL has no `drop if`; invert the condition |
| `keep var1 var2` | `SELECT var1, var2` | choose columns |
| `gen x = a+b` | `SELECT a + b AS x` | derived column |
| `egen m = mean(x)` | `SELECT AVG(x) AS m` | aggregate |
| `collapse (mean) x, by(g)` | `SELECT g, AVG(x) FROM t GROUP BY g` | aggregate by group |
| `bysort g: gen n=_n` | `ROW_NUMBER() OVER (PARTITION BY g ORDER BY ...)` | window function |
| `merge 1:1 id using b` | `JOIN b USING (id)` | join |
| `sort x` | `ORDER BY x` | sort |
| `duplicates drop` | `SELECT DISTINCT ...` | dedupe |
| `count` | `SELECT COUNT(*)` | row count |
| `tab g` | `SELECT g, COUNT(*) FROM t GROUP BY g` | frequency table |
| `= =` (equality) | `=` (single) | SQL uses one `=` for comparison |

---

## 3. `gen` / `replace` → `SELECT` expressions and `CASE WHEN`

Stata:
```stata
gen adult = 0
replace adult = 1 if age>=19 & age<=64
```

SQL — no mutation; you compute the final value in one expression:
```sql
SELECT
  CASE WHEN age BETWEEN 19 AND 64 THEN 1 ELSE 0 END AS adult
FROM read_csv_auto('data/processed/acs_2014_clean.csv')
```

`CASE WHEN ... THEN ... [WHEN ... THEN ...] ELSE ... END` is your `if/replace` ladder
and your `recode` in one construct. It reads top-to-bottom and stops at the first match.

---

## 4. `egen` / `collapse` → aggregate functions + `GROUP BY`

`collapse` is `GROUP BY`. The `(mean)`, `(sum)`, `(count)` prefixes become the aggregate
functions `AVG`, `SUM`, `COUNT`.

Stata:
```stata
collapse (mean) medicaid (sum) perwt, by(statefip year)
```

SQL:
```sql
SELECT
  statefip,
  year,
  AVG(medicaid)  AS medicaid_rate_unweighted,
  SUM(perwt)     AS weighted_pop
FROM read_csv_auto('data/processed/acs_2014_clean.csv')
GROUP BY statefip, year
```

Rule: every column in `SELECT` must either be inside an aggregate function or listed in
`GROUP BY`. (Stata enforces this implicitly; SQL makes it explicit.)

---

## 5. Weighted means (you will do this constantly)

Stata:
```stata
summarize medicaid [aw=perwt]
mean medicaid [pw=perwt], over(statefip)
```

SQL has no `[aw=]`; you write the weighted-mean formula yourself:
```sql
SELECT
  statefip,
  SUM(perwt * medicaid) / SUM(perwt) AS medicaid_rate
FROM read_csv_auto('data/processed/acs_2014_clean.csv')
GROUP BY statefip
```

The pattern `SUM(weight * x) / SUM(weight)` is the weighted mean of `x`. For a weighted
**count** of people with a condition, it's just the numerator: `SUM(perwt * medicaid)`.

---

## 6. Conditional aggregation — `SUM(CASE WHEN ...)` (shares in one pass)

This is the trick that replaces running `collapse` several times on subsets. To get
multiple rates side by side in a single query, put a `CASE` inside each `SUM`:

```sql
SELECT
  statefip,
  year,
  SUM(perwt) AS pop_total,
  SUM(CASE WHEN adult_19_64 = 1 THEN perwt ELSE 0 END)                   AS pop_adults,
  SUM(CASE WHEN adult_19_64 = 1 THEN perwt * medicaid ELSE 0 END)
    / SUM(CASE WHEN adult_19_64 = 1 THEN perwt ELSE 0 END)               AS medicaid_rate_adults,
  SUM(CASE WHEN adult_19_64 = 1 THEN perwt * insured  ELSE 0 END)
    / SUM(CASE WHEN adult_19_64 = 1 THEN perwt ELSE 0 END)               AS insured_rate_adults
FROM read_csv_auto('data/processed/acs_2014_clean.csv')
GROUP BY statefip, year
```

The Stata muscle memory this replaces: `egen ... = total(cond)` or repeated
`collapse if` calls. One pass, many conditional totals.

---

## 7. `bysort` → window functions (the biggest gap)

A window function computes across a set of rows **without collapsing them** — the output
keeps one row per input row. `OVER (PARTITION BY g ORDER BY t)` is exactly
`bysort g (t):`. `PARTITION BY` = the `by()` groups; `ORDER BY` = the sort inside each
group.

| Stata (`bysort g (t):`) | SQL window |
|---|---|
| `gen n = _n` | `ROW_NUMBER() OVER (PARTITION BY g ORDER BY t)` |
| `gen N = _N` | `COUNT(*) OVER (PARTITION BY g)` |
| `gen lag = x[_n-1]` | `LAG(x) OVER (PARTITION BY g ORDER BY t)` |
| `gen lead = x[_n+1]` | `LEAD(x) OVER (PARTITION BY g ORDER BY t)` |
| `egen gmean = mean(x), by(g)` | `AVG(x) OVER (PARTITION BY g)` |
| `egen gtot = total(x), by(g)` | `SUM(x) OVER (PARTITION BY g)` |
| `by g: gen cum = sum(x)` (running) | `SUM(x) OVER (PARTITION BY g ORDER BY t)` |

Note the difference between the last two: `SUM(x) OVER (PARTITION BY g)` with **no**
`ORDER BY` gives the group total on every row (like `egen total`). Add `ORDER BY` and it
becomes a **running/cumulative** sum (like `by: gen cum = sum(x)`). This surprises
everyone once.

Example — flag the first record per household and attach the household size:
```sql
SELECT
  serial, pernum,
  ROW_NUMBER() OVER (PARTITION BY serial ORDER BY pernum) AS person_n,
  COUNT(*)     OVER (PARTITION BY serial)                 AS hh_size
FROM read_csv_auto('data/processed/acs_2014_clean.csv')
```

---

## 8. `QUALIFY` — filtering on a window result (DuckDB)

You can't put a window function in `WHERE` (windows are computed after `WHERE`). DuckDB
adds `QUALIFY`, which filters on window results the way `HAVING` filters on aggregates.

Keep only the first person in each household (Stata: `bysort serial: keep if _n==1`):
```sql
SELECT *
FROM read_csv_auto('data/processed/acs_2014_clean.csv')
QUALIFY ROW_NUMBER() OVER (PARTITION BY serial ORDER BY pernum) = 1
```

Without `QUALIFY` you'd need a subquery/CTE that computes the row number, then a `WHERE`
on it. `QUALIFY` collapses that to one line.

---

## 9. `merge` → `JOIN` (and always check fan-out)

Stata:
```stata
merge m:1 statefip using medicaid_expansion_states
```

SQL:
```sql
FROM read_csv_auto('data/processed/acs_2014_clean.csv')       AS acs
LEFT JOIN read_csv_auto('data/medicaid_expansion_states.csv') AS x
  ON acs.statefip = x.st_fips
```

Join-type mapping:

| Stata | SQL | Meaning |
|---|---|---|
| `merge`, keep `_merge==3` | `INNER JOIN` | matched rows only |
| `merge`, keep master + matched | `LEFT JOIN` | all left rows, matched right where available |
| `_merge==1` (master only) | `LEFT JOIN ... WHERE right.key IS NULL` | unmatched left rows |

There is no `_merge` variable in SQL. To reproduce that diagnostic, compare row counts
before and after, or use `LEFT JOIN` and test `WHERE x.st_fips IS NULL` to see what
failed to match.

**Fan-out check (do this every join).** A `merge m:1` in Stata is safe because Stata
verifies the `using` key is unique. A SQL join does *not* check — if the right table has
duplicate keys, rows silently multiply. After any join, verify the row count:
```sql
-- should equal the number of ACS rows for a many-to-one join
SELECT COUNT(*) FROM acs LEFT JOIN x ON acs.statefip = x.st_fips;
```
If it's larger than the left table, your right-side key isn't unique. Treat that as a
bug, not a curiosity.

---

## 10. `WITH` (CTEs) — the replacement for step-by-step command flow

Instead of mutating one dataset across many lines, name each intermediate result as a
CTE and chain them. This is how a multi-step Stata do-file becomes one SQL statement.

Stata (sequential):
```stata
keep if adult_19_64==1
collapse (sum) num=perwt_medicaid den=perwt, by(statefip year)
gen medicaid_rate = num/den
merge m:1 statefip using expansion
```

SQL (one chained query):
```sql
WITH adults AS (                       -- step 1: restrict sample
  SELECT *
  FROM read_csv_auto('data/processed/acs_2014_clean.csv')
  WHERE adult_19_64 = 1
),
rates AS (                             -- step 2: weighted rate by state-year
  SELECT
    statefip,
    year,
    SUM(perwt * medicaid) / SUM(perwt) AS medicaid_rate,
    SUM(perwt)                          AS weighted_pop
  FROM adults
  GROUP BY statefip, year
)
SELECT                                 -- step 3: attach treatment status
  r.*,
  x.expansion,
  x.expansion_date
FROM rates AS r
LEFT JOIN read_csv_auto('data/medicaid_expansion_states.csv') AS x
  ON r.statefip = x.st_fips
ORDER BY r.statefip, r.year
```

Read it top-down like a do-file: each `WITH` block is a named tempfile, and the final
`SELECT` is the result. Build panels this way rather than as one giant nested query.

---

## 11. Reading many files at once (glob)

Your cleaned files are one per year. DuckDB reads them together and can add the source
filename, so you don't need a manual `append`:

```sql
-- Stata: use ...2010; append using ...2011; ... (nine times)
SELECT *
FROM read_csv_auto('data/processed/acs_*_clean.csv', filename = true)
```

`read_parquet('...*.parquet')` works the same and is faster — worth converting the CSVs
to parquet once (`COPY (SELECT * FROM read_csv_auto('f.csv')) TO 'f.parquet'`).

---

## 12. Gotchas that will bite a Stata user

**Missing values are `NULL`, and `NULL` is contagious.** In Stata, missing numerics
sort as `+∞` and `.` participates in comparisons. In SQL, any comparison with `NULL`
returns `NULL` (treated as "not true"), so `WHERE x > 5` silently **drops** `NULL` rows.
To keep or test them, use `IS NULL` / `IS NOT NULL`, never `= NULL`. Use
`COALESCE(x, 0)` to substitute a value (like `replace x = 0 if missing(x)`).

**Aggregates skip `NULL`.** `AVG(x)`, `SUM(x)`, `COUNT(x)` ignore nulls. Critically,
`COUNT(*)` counts rows but `COUNT(x)` counts non-null values of `x` — a fast way to audit
missingness: `SELECT COUNT(*) - COUNT(inctot) AS n_missing_inctot`.

**Equality is one `=`, not `==`.** And logical operators are the words `AND`, `OR`,
`NOT`, not `&`/`|`/`!`.

**Integer division differs by engine.** In DuckDB, `5 / 2 = 2.5` (float division) — fine.
But **PostgreSQL and BigQuery do integer division** with `/`, so `5 / 2 = 2`. This
matters for your BigQuery second pass: cast a term to float, e.g.
`SUM(medicaid) * 1.0 / COUNT(*)`, to be safe everywhere. (Weighted means here are safe
because `PERWT` is already a float.)

**`GROUP BY` needs every non-aggregated column.** No implicit grouping. If the engine
complains a column "must appear in GROUP BY," you either forgot to list it or forgot to
wrap it in an aggregate.

**Strings are single-quoted; double quotes mean an identifier.** `'Ohio'` is the text
Ohio; `"Ohio"` means a *column named* Ohio. Reversed from some languages.

**No row order guarantee.** SQL results are unordered unless you write `ORDER BY`. Don't
assume `_n`-style positional order exists — if you need it, create it explicitly with
`ROW_NUMBER()`.

---

## 13. Quick validation snippets (your protocol, in SQL)

```sql
-- Row count for a stage
SELECT COUNT(*) FROM read_csv_auto('data/processed/acs_2014_clean.csv');

-- Unweighted vs weighted mean, side by side
SELECT AVG(medicaid)                        AS unweighted,
       SUM(perwt * medicaid) / SUM(perwt)   AS weighted
FROM read_csv_auto('data/processed/acs_2014_clean.csv')
WHERE adult_19_64 = 1;

-- Missingness audit for a column
SELECT COUNT(*) AS n_rows,
       COUNT(inctot) AS n_nonnull,
       COUNT(*) - COUNT(inctot) AS n_missing
FROM read_csv_auto('data/processed/acs_2014_clean.csv');

-- Confirm a join key is unique before trusting an m:1 join
SELECT st_fips, COUNT(*) AS n
FROM read_csv_auto('data/medicaid_expansion_states.csv')
GROUP BY st_fips
HAVING COUNT(*) > 1;      -- returns zero rows if the key is unique
```
