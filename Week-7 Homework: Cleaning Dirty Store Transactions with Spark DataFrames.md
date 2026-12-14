# Week 7 Homework — Cleaning Dirty Store Transactions with Spark DataFrames

## Objective
Read a deliberately dirty retail CSV, clean it into a properly-typed DataFrame, run a few analytical queries that exercise the week's DataFrame API + Spark SQL, and write the clean result to  **PostgreSQL** as the curated layer.

## Dataset
[`dirty_store_transactions.csv`](https://github.com/erkansirin78/datasets/raw/master/dirty_store_transactions.csv) — ~37 k rows, 9 columns.

Sample of the dirtiness:
```text
STORE_ID,STORE_LOCATION,PRODUCT_CATEGORY,PRODUCT_ID,MRP,CP,DISCOUNT,SP,Date
YR7220,New York(,Electronics,12254943,$31,$20.77,$1.86,$29.14,2019-11-26
YR7220,New York+,Furniture,72619323C,$15,$9.75,$1.5,$13.5,2019-11-26
YR7220,New York!,Kitchen,79411621,$91,$58.24,$3.64,$87.36,2019-11-26
```
- `STORE_LOCATION` has trailing junk: `(`, `+`, ` `, `!`, …
- `PRODUCT_ID` sometimes has a trailing letter (`72619323C`).
- All money columns are strings prefixed with `$`.
- `Date` is a string.

## Target schema
```text
root
 |-- STORE_ID:         string
 |-- STORE_LOCATION:   string   (cleaned of trailing special chars)
 |-- PRODUCT_CATEGORY: string
 |-- PRODUCT_ID:       integer  (trailing letter stripped, then cast)
 |-- MRP:              float    ($ stripped, cast)
 |-- CP:               float
 |-- DISCOUNT:         float
 |-- SP:               float
 |-- Date_Casted:      date     (cast from the original Date string)
```

## Tasks

### 1. Read the raw CSV (two ways)
- First, read with `inferSchema=True`. Show `df.printSchema()` — most columns should land as `string` because of the dirtiness.
- Then re-read using **a custom schema** OR fix types **after read** with `.withColumn(... .cast(...))`. Pick the approach you prefer and explain in one line why.

### 2. Clean the dirty columns
- Strip trailing non-alphanumeric characters from `STORE_LOCATION` (use `regexp_replace`).
- Strip the trailing letter from `PRODUCT_ID`, then cast to `INT`.
- Strip the leading `$` from `MRP`, `CP`, `DISCOUNT`, `SP`, then cast each to `FLOAT`.
- Cast `Date` → `Date_Casted` (`DATE`).
- Drop the original `Date` column.

Show the result matches the target schema exactly.

### 3. Add one derived column with `when` / `otherwise`
Add `margin_band`:
- `MRP - CP < 10` → `"low"`
- `MRP - CP between 10 and 30` → `"mid"`
- otherwise → `"high"`

### 4. Two analytical queries
Run each **once via DataFrame API** and **once via Spark SQL** (`createOrReplaceTempView` + `spark.sql(...)`). Show the first 10 rows of each.

- **Q1**: For each `STORE_LOCATION`, total `SP` and count of transactions, ordered by total `SP` desc.
- **Q2**: For each `PRODUCT_CATEGORY` × `margin_band`, average `DISCOUNT`. Pivot-style is fine, or grouped rows.

### 5. Write the clean DataFrame
— PostgreSQL**: write the cleaned DataFrame to `traindb.public.clean_transactions` via JDBC. Use `mode=overwrite`.

## Deliverables

A single Markdown file `01_dirty_data_clean_solution.md` containing, in order:

1. The full PySpark script (or notebook export) that performs tasks 1–5.
2. The two `df.printSchema()` outputs from task 1 (inferred vs. cleaned).
3. The first 10 cleaned rows.
4. The first 10 rows from Q1 and Q2 — both DataFrame-API and Spark-SQL versions.
5. notebook 

## Grading checklist
- [ ] Raw CSV read with `inferSchema=True`; the resulting schema is shown.
- [ ] Cleaned DataFrame matches the **target schema exactly** (column names + types).
- [ ] `STORE_LOCATION` has no trailing special chars on any row.
- [ ] `PRODUCT_ID` is `INT` (no trailing letters survive).
- [ ] All money columns are `FLOAT` and have no `$` prefix.
- [ ] `Date_Casted` is `DATE`; original `Date` column dropped.
- [ ] `margin_band` derived column present with the three buckets.
- [ ] Q1 and Q2 each have **two implementations** (DataFrame API + Spark SQL) and return the same result.
- [ ] `traindb.public.clean_transactions` row count matches the cleaned DataFrame row count.
