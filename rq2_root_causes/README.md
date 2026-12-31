# RQ2 Root Causes Dataset

This folder contains the dataset used for **RQ2: What commonly causes the configuration issues?**

## Files

- `rq2_data.csv`: Root-cause annotations for all 654 issues.
- [`rq2_issue_option_mapping.csv`](rq2_issue_option_mapping.csv) records 994 issue–option associations and their annotated pipeline stages.

## Issue-level annotations (`rq2_data.csv`)

- Total records: 654
- Granularity: One row per issue
- Key columns for joining with other datasets: `System`, `Issue URL`

### Schema

| Column                      | Description                                                           |
| --------------------------- | --------------------------------------------------------------------- |
| `System`                  | Target RAG system identifier.                                         |
| `Issue URL`               | Original GitHub issue URL.                                            |
| `Root Cause Category`     | Top-level root cause category (for example `RC-A`, `RC-B`).       |
| `Root Cause Sub-Category` | Fine-grained root cause taxonomy label.                               |
| `Root Cause Stage`        | Pipeline stage where the root cause is introduced (`S0` to `S5`). |

## Configuration options (`rq2_issue_option_mapping.csv`)

Each row pairs one issue with one configuration option. An issue involving several options appears once per option. The 994 rows cover 654 issues.

| Column     | Description                                                                                                    |
| ---------- | -------------------------------------------------------------------------------------------------------------- |
| `issue`  | URL of a single GitHub issue.                                                                                  |
| `system` | Target RAG system identifier.                                                                                  |
| `option` | Configuration option name.                                                                                     |
| `stage`  | Pipeline stage annotated for this option in this issue, including the stage code and name (`S0` to `S5`). |

Join `system` and `issue` to `System` and `Issue URL` in `rq2_data.csv`, respectively. An option's stage can differ from the issue's root cause stage.

### Reproducing the option counts

Trim leading and trailing whitespace from `option`, preserve case, and count distinct (`system`, `option`) pairs. This yields 607 options. The same name in two systems counts twice.
