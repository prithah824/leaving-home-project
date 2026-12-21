# Exercise 4 · Cleaning report

Pritha Halder

**My question:** At what age do young people leave their parental home across EU-27 countries, and how large are the differences?

**My data:** Eurostat, yth_demo_030, downloaded on 19 December 2026 as SDMX-CSV 1.0, full dataset: 2331 rows of data, 10 columns (DATAFLOW, LAST UPDATE, freq, unit, sex, geo, TIME_PERIOD, OBS_VALUE, OBS_FLAG, CONF_STATUS). File: `data/raw/yth_demo_030_linear.csv`.

## 1. Cleaning plan

**What I looked at.** I downloaded the Eurostat table yth_demo_030 (estimated average age of young persons leaving the parental household, by sex). I opened the file and checked the columns, the list of countries, the years and the sex categories. I also looked for empty cells, flags and rows that are not single countries.

I opened the file in Google Sheets without changing it, in a tab called v1_raw, and I used filters, UNIQUE, COUNTIF and a pivot table to look at it. The file has 2331 rows of data and 10 columns. The geo column has 36 different entries: the 27 EU countries, 7 countries outside the EU (Bosnia and Herzegovina, Montenegro, North Macedonia, Norway, Serbia, Türkiye, United Kingdom) and 2 averages (European Union - 27 countries (from 2020); Euro area – 21 countries (from 2026)). I checked the 27 against the official list of the EU (european-union.europa.eu) with a COUNTIF formula, and all 27 matched. The data cover the years 2000 to 2025 (26 years, none missing in the file) and three values of sex: Females, Males and Total. If the file were complete, it would have 36 × 26 × 3 = 2808 rows: 477 combinations are missing, because the CSV leaves them out instead of writing ":". The pivot table in the tab check_missing shows that none of them is in the 27 EU countries for 2016–2025; the gaps are in the early years (2000–2003) and in non-EU countries. The rows that are there have no empty values, and 195 values have the flag "b" (break in time series), the only flag in the file. All 2331 values and all 2331 years are read as numbers, and there are no duplicate rows (same sex, country and year). I also looked at 5 random rows (98, 624, 1032, 1302, 1852): all look correct.

**Problems I found.**

| Problem | Task (checklist item) | Priority |
|---|---|---|
| 7 non-EU countries and 2 averages are mixed with the 27 EU countries | Disambiguation (selection) | 1 |
| 477 combinations of country, year and sex are missing (no row); none of them in the 27 EU countries for 2016–2025 | NULL values | 2 |
| 195 values have the flag "b" (break in the time series) | Multiple values | 2 |

Checked, no problem found: structure (one row per observation), type and format, conventions (decimal point; full country names), spelling, duplicates.

**Choices I made.**

- I retain "European Union - 27 countries (from 2020)" as a separate comparison line rather than treating it as a country. This allows readers to see whether a country is above or below the EU average.
- I exclude the seven non-EU countries and the "Euro area" because my question concerns only the EU-27.
- My calculations include only the 27 countries; the EU average is displayed solely as a reference.

## 2. Cleaning log (one line for each step)

The original file (v1) is untouched. A copy is kept before each irreversible step.

| Step | What changed | Rows or cells affected | File version (before → after) |
|---|---|---|---|
| 1 | [...] | [__] | v1 → v2 |
| 2 | [...] | [__] | v2 → v3 |
| 3 | [...] | [__] | v3 → v4 |
| 4 | Duplicates: checked country + sex + year | [__] | v4 → v5 |

## 3. Before and after

Files: `data/raw/[v1]` (original); `data/clean/[v2 ... v5]`.

| | Before (v1) | After (v5) |
|---|---|---|
| Rows | [__] | [__] |
| Countries | [__] | 27 |
| Values read as numbers | [__] | [__] |
| Missing values | [__] | [__] |
| Flagged values | [__] | [__] |

[One or two sentences: what changed in your counts or in a chart because of the cleaning.]

## 4. Limits of my data

- **Estimates.** The values are survey estimates from the EU Labour Force Survey, not counts.
- **Reliability.** Flagged values: [list them].
- **Change of method.** [What the metadata say about 2021 or other breaks.]
- **What is missing.** [Countries or years with no value.]
- **Averages.** A national average hides differences between regions and groups.
- **No causes.** The data say when young people leave home, not why.
