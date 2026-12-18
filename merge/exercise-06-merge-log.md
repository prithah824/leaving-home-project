# Exercise 6 · Merge log

## 1. The datasets and the key

| Dataset | File in my repository | Rows | Columns |
|---|---|---|---|
| Ages | `data/clean/[v5]` | [__] | [list] |
| Country names | `data/raw/[file]` | [__] | [list] |

**Key:** the country code.

**How I merged.** In a copy, I wrote `=VLOOKUP([code cell], [range of the codes table], 2, FALSE)` and dragged it down. The original files stay as they are.

## 2. The counts after the merge

| Check | Result |
|---|---|
| Rows | [__] |
| Matches | [__] of [__] |
| Rows without a match | [__] |
| Codes without a match | [e.g. EL?] |

## 3. The corrections

| What | Where | Reason |
|---|---|---|
| [e.g. EL → GR] | [copy: data/clean/v6] | [what the source documentation says] |

## 4. The counts again, after the corrections

| Check | Result |
|---|---|
| Matches | [__] of [__] |
| Rows without a match | [__] |
| Still without a match | [__] |

**After:** `data/merged/[file]`. This is the file my analysis uses.
