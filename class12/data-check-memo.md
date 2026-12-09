# Assignment 6 charts: data-check memo

**Overall: 🟡 Yellow** — all displayed counts match the Assignment 6 CSV. The check establishes consistency with the supplied sample, not whether the source data reflects current D.C. Council records.

## Scope and source

Checked the three supplied Datawrapper screenshots against `class12/bill_categories_sample.csv`, the input named in `assignments/assignment6.md`. Screenshots are the housing chart (`AUZTi`), education chart (`5gqse`) and business chart (`dl1Sg`). The assignment specifies that `true` marks a category match and withdrawn bills are excluded. I counted records with that category set to true by status, excluding withdrawn bills.

The CSV has 477 records, no missing values in the five relevant columns, no duplicate legislation numbers, and only `true`/`false` values in the category columns. It contains 3 withdrawn bills. These are excluded from the chart counts as labeled.

## Count check

Each row below compares the value shown in the screenshot with the independently grouped count from the CSV. All 15 values match.

| Status | Housing chart | CSV | Education chart | CSV | Business chart | CSV |
|---|---:|---:|---:|---:|---:|---:|
| New | 0 | 0 | 0 | 0 | 0 | 0 |
| Under Council Review | 68 | 68 | 40 | 40 | 90 | 90 |
| Enacted | 2 | 2 | 2 | 2 | 1 | 1 |
| Under Congressional Review | 0 | 0 | 0 | 0 | 3 | 3 |
| Official Law | 20 | 20 | 17 | 17 | 29 | 29 |

## Labels and interpretation

- 🟢 The three chart titles, descriptions and displayed status labels correspond to the category and status fields in the CSV. The zero-count statuses are shown consistently across all three charts, as the assignment requires.
- 🟢 The note that policy categories overlap is supported by the CSV: some records have more than one category marked true. The displayed category counts therefore should not be added as unique bills.
- 🟢 The note that withdrawn bills are omitted agrees with the assignment and the source data; 3 withdrawn records are present and excluded from all counts.
- 🟡 The screenshots credit D.C. Council, consistent with the assignment’s description of the supplied file as D.C. Council bill data. The CSV itself contains no source URL or extraction/as-of date, so this check cannot independently verify provenance or currentness.

## Not checked / out of scope

This is a data check of the screenshots against the named assignment input. It does not verify the Datawrapper API script, the underlying keyword classification decisions, the current status of bills on D.C. Council’s system, publication state, or the visual rendering beyond the visible labels and values in the supplied screenshots.
