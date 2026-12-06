# Appointment Attendance Analysis

Analyze public-service appointment attendance by appointment type, lead
time, and time of day, to surface operational questions (not to label
people as unreliable).

## Project structure

- `data/` — raw and cleaned datasets
- `notebooks/` — one notebook per stage (01 through 05, plus the final merged `main_analysis.ipynb`)
- `tables/` — CSV outputs (rates, confidence intervals, data-quality log, final privacy-safe table)
- `figures/` — charts
- `reports/` — definitions, data-quality log, recommendation note, acceptance checklist

## Setup

```bash
pip install -r requirements.txt
jupyter notebook
```

## Attendance rate definition

```text
attendance_rate = Attended / (Attended + Missed)
```

`Cancelled` and `Rescheduled` are excluded from the denominator.

## Team

| # | Role | Stage |
|---|---|---|
| 1 | Data coordinator & definitions | 01 |
| 2 | Data quality (missing/duplicates) | 02 |
| 3 | Data quality (dates/categories) | 02 |
| 4 | Lead-time attendance analysis | 03 |
| 5 | Type/time attendance analysis | 03 |
| 6 | Uncertainty & group-size checks | 04 |
| 7 | Recommendations & final review | 05 |