# Exercise 4 · Cleaning report

**My question:** [Q1]

**My data:** Eurostat, yth_demo_030, downloaded on [date]: [__] rows, [__] columns ([list the column names]).

## 1. Cleaning plan (written before changing anything)

**What I looked at.** [How you opened the file without changing it; which columns you sorted; how many entire rows you checked at random; whether the structure is one row per observation; whether the data fit your question.]

The problems below are the ones to check. Keep a row only if you really found the problem; write "checked, no problem found" in the log otherwise.

| Problem | Task (checklist item) | Priority |
|---|---|---|
| [e.g. EU aggregates (EU27_2020) and non-EU countries mixed with the 27 countries] | [Disambiguation / selection] | [1] |
| [e.g. values read as text, or decimal point read as a date in my spreadsheet] | Type and format / Conventions | [1] |
| [e.g. Greece coded EL, the map tool expects GR] | Conventions | [2] |
| [e.g. missing values written as ":" or empty] | NULL values | [2] |
| [e.g. flags ("u") in the same cell as the value] | Multiple values | [2] |
| [e.g. country names written one way] | Spelling | [3] |
| [e.g. same country, sex and year twice?] | Duplicates | Last |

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
