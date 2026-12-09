
# NIBM Data Engineering — Lab 03: Incremental Ingestion & Change Data Capture

**Lecture 04 | Completed Lab Implementation**

This repository contains the completed implementation of NIBM Data Engineering Lab 03, covering incremental data ingestion, safe file replacement, bounded month-range processing, dbt validation and Change Data Capture (CDC).

Previous Lab 02 dbt models are supplied complete. The lab uses a dedicated PostgreSQL database named `nyc_taxi_lab03`.

## 1. Project Overview

The lab extends a working data platform to process new and corrected data reliably.

The implementation covers:

- Incremental monthly CSV ingestion.
- Checksum-based change detection.
- LOAD, SKIP and REPLACE decision policies.
- Atomic monthly data replacement.
- Ingestion success and failure tracking.
- Bounded month-range processing.
- Corrected-file rollback and retry.
- dbt staging, core and mart models.
- Trigger-based Change Data Capture.
- Atomic CDC application and checkpoint management.
- Source-to-target reconciliation.

## 2. Dataset

All datasets are bundled synthetic CSV fixtures located in `data/samples/`.

The supplied data includes:
- Three monthly sample datasets.
- A zone lookup dataset.
- A corrected January dataset.

The working files are copied into the ignored `data/raw/` cache.

The `stage-correction` command replaces only the working January file. The `restore-samples` command restores working files without changing the database.

No NYC TLC download or full historical archive backfill is required.

**Important:** These are synthetic teaching fixtures using TLC-style columns, not genuine NYC TLC observations.

## 3. Environment Setup

Copy `.env.example` to `.env` and configure the local PostgreSQL credentials.

Required environment variables:

- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`

Create the dedicated `nyc_taxi_lab03` database.

Install dependencies:

```bash
uv sync --project etl
uv sync --project dbt
```

Initialize the database and sample data:

```bash
uv run --project etl python etl/cli.py setup
```

## 4. Incremental Data Ingestion

The ingestion pipeline implements checksum-based change detection and safe repeated execution.

Implemented functionality:

- LOAD: Loads a month when no previous successful ingestion exists.
- SKIP: Skips an unchanged file when its checksum matches.
- REPLACE: Replaces previously loaded data when the incoming file has changed or a forced replacement is requested.
- Atomic monthly replacement: Ensures destination changes and ingestion success tracking are handled transactionally.
- Failure tracking: Records failed ingestion attempts without incorrectly marking them as successful.
- Retry support: Allows failed replacements to be retried safely.

## 5. Bounded Month-Range Processing

The pipeline supports processing a specified range of months.

Example:

```bash
uv run --project etl python etl/cli.py backfill --start-month 2024-01 --end-month 2024-03
```

The bounded range covers January, February and March 2024.

Repeated execution of an unchanged range produces SKIP outcomes.

## 6. Data Validation and dbt

The supplied dbt models validate and transform the ingested data through:

- Staging models.
- Core dimensional and fact models.
- Analytical mart models.

The dbt build was executed successfully.

Validation results:

- 3 table models executed.
- 2 view models executed.
- 12 data tests passed.
- 17 total checks passed.
- 0 warnings.
- 0 errors.

The analytical results were reconciled against the ingested source data.

Final corrected dataset results:

| Metric | Result |
|---|---:|
| Total trips | 6 |
| Total fares | 103.00 |
| Monthly coverage | January–March 2024 |

The unknown pickup location in the March sample is represented as `Unknown`.

## 7. Change Data Capture (CDC)

A separate synthetic CDC demonstration is implemented using PostgreSQL triggers.

The CDC demo uses the `cdc_demo` schema and includes:

- `source_customers`
- `change_log`
- `target_customers`
- `checkpoint`

The `capture()` trigger function records INSERT, UPDATE and DELETE operations in the change log.

The CDC applier processes pending events and updates the target table and checkpoint atomically.

### CDC Operations Tested

1. Initial customer insertion.
2. Change-log event capture.
3. Customer update.
4. Customer deletion.
5. New customer insertion.
6. Transaction rollback.
7. Successful retry.
8. Repeated application and replay.
9. Source-to-target reconciliation.

### Final CDC Results

| Customer ID | City |
|---|---|
| 101 | Colombo |
| 102 | Matara |
| 104 | Negombo |

Final checkpoint: `6`

Both source-to-target reconciliation queries returned zero rows, confirming that the source and target customer records match.

The demonstration assumes sequential source transactions and a single CDC consumer. It is a teaching implementation rather than a production-grade concurrent CDC system.

## 8. Testing Results

The implementation was validated using the supplied Python tests and dbt checks.

**Python tests:**
- 9 tests passed.

**dbt validation:**
- 17 checks passed.
- 0 warnings.
- 0 errors.

**CDC validation:**
- INSERT, UPDATE and DELETE verified.
- Rollback and retry verified.
- Replay verified.
- Final checkpoint verified.
- Source and target reconciliation successful.

## 9. Project Structure

```text
nyc-taxi-lab03/
│
├── data/
│   ├── samples/
│   └── raw/
│
├── etl/
│   ├── common.py
│   ├── policy.py
│   ├── pipeline.py
│   └── cli.py
│
├── sql/
│   ├── init.sql
│   └── cdc_demo/
│       ├── apply.sql
│       ├── reset.sql
│       └── setup.sql
│
├── dbt/
│   ├── models/
│   ├── tests/
│   └── dbt_project.yml
│
├── tests/
│
├── .env.example
├── .gitignore
├── README.md
└── pyproject.toml
```

## 10. Important Notes

- Use a dedicated `nyc_taxi_lab03` database.
- Never commit `.env`, credentials or passwords.
- Do not commit virtual environments or generated working caches.
- Keep the bundled synthetic original fixtures tracked in Git.
- Run `setup.sql` before `reset.sql` for a fresh CDC setup.
- Run `reset.sql` only in the dedicated Lab 03 database and before reseeding.
- Customer IDs are immutable in the CDC demonstration.
- The optional integration script requires a fresh `nyc_taxi_lab03_test` database.
- No real TLC data or full historical archive is required.

## 11. Conclusion

Lab 03 demonstrates a reliable incremental data ingestion workflow, including checksum-based change detection, transactional replacement, bounded processing, failure recovery, analytical validation and trigger-based Change Data Capture.

The completed implementation was tested using the supplied synthetic datasets, PostgreSQL and dbt validation workflow.
