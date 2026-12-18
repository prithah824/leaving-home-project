# Method

## Question

My first question, before any chart: [Q1 as in README]. How it changed: see `questions/`.

## How I got the data

1. Opened yth_demo_030 on the Eurostat Data Browser on [date].
2. Downloaded the full dataset as [CSV], without filters, into `data/raw/` (version v1, never changed).
3. Read the metadata: [what you noted: last update, method, flags].

## Transformations, in order

| Step | What | Tool | File before → after |
|---|---|---|---|
| 1 | [e.g. kept only EU-27 countries] | Google Sheets | v1 → v2 |
| 2 | [...] | [...] | [...] |

Every step is described in the cleaning log (`cleaning/`) and the merge log (`merge/`).

## Analysis

All numbers are computed by me in Google Sheets, with these formulas: [e.g. MAX, MIN, AVERAGE, MEDIAN on column D; difference men minus women in column E; COUNTIF(E2:E28,">0")]. The sheet is in `charts/`.

## Charts

| Chart | Tool | Data file |
|---|---|---|
| 1 · Map | Datawrapper | `charts/chart1-data.csv` |
| 2 · Women and men | Datawrapper | `charts/chart2-data.csv` |
| 3 · Ten years | Google Sheets | `charts/chart3-data.csv` |

## Choices I made, and why

- [e.g. EU-27 only, because ...]
- [e.g. latest year [____], because ...]
- [e.g. Italy highlighted in chart 3, because ...]
