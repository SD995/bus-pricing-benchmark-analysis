# Bus Pricing Benchmark Analysis

This repository contains a take-home assignment solution for identifying potential Flixbus pricing issues by comparing Flixbus listings against similar competitor buses.

## Project Structure

- `data/raw/`
  - `Take Home Assignment Dataset.xlsx` (input dataset)
- `notebooks/`
  - `Untitled0 (1).ipynb` (analysis notebook)
- `outputs/`
  - `Flagging_Output_Flix.xlsx` (final output workbook)
- `scripts/`
  - `extract_sheet2.ps1` (helper script to read `Sheet2` logic text from output workbook)
- `docs/`
  - reserved for additional notes or automation documentation

## Assignment Goal

Build a simple, explainable system to:

1. Identify similar buses.
2. Benchmark Flixbus prices against competitors.
3. Flag potential overpricing or underpricing.
4. Quantify the price difference.

## Method Used

### 1) Similar Bus Definition

Buses are grouped into comparable segments using:

- `Route Number` (same origin-destination context)
- `Bus Type` (same service category)
- `Departure Time` bucketed into 2-hour windows

A `Group_Key` is built as:

`Route Number + Bus Type + Time_Bucket`

This avoids comparing buses from unrelated routes/types/times.

### 2) Benchmark Price

For each `Group_Key`, benchmark price is computed from **non-Flixbus** buses only, using:

- median of `Weighted Average Price`

Median is used to reduce outlier impact and represent typical market price.

### 3) Price Difference

For each Flixbus listing:

`%Diff = (Our Price - Benchmark) / Benchmark`

### 4) Flagging Logic

- `HIGH` if `%Diff > 0.15` (more than 15% above benchmark)
- `LOW` if `%Diff < -0.15` (more than 15% below benchmark)
- `OK` otherwise (within +/- 15%)

### 5) Comparable Count

Number of competitor listings per group is also calculated to indicate benchmark confidence.

## Output

The workbook `outputs/Flagging_Output_Flix.xlsx` contains:

- **Sheet1**: Flagging output table for Flixbus listings
- **Sheet2**: Explanation of logic, assumptions, and decision process

## Key Assumptions

1. Time similarity is approximated with 2-hour buckets.
2. Only competitor buses are used for benchmark calculation.
3. Each row represents one bus listing.
4. Rows without a valid benchmark are excluded from final flagging output.

## MVP Automation Plan

Suggested production workflow:

1. Ingest latest listing data daily (Excel/CSV/database).
2. Build `Group_Key` and competitor benchmark tables.
3. Compute `%Diff`, flags, and comparable counts.
4. Export final flagged output to Excel/BI dashboard.
5. Trigger alerts for extreme `HIGH`/`LOW` cases.

Possible stack:

- Python (`pandas`) for transformations
- SQL for aggregation and scheduling support
- Optional workflow tool (Airflow/cron/Power Automate) for orchestration

## How to Reproduce

1. Open `notebooks/Untitled0 (1).ipynb`.
2. Ensure the input file path points to `data/raw/Take Home Assignment Dataset.xlsx`.
3. Run all cells.
4. Save output workbook to `outputs/Flagging_Output_Flix.xlsx`.

