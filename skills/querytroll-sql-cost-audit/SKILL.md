---
name: querytroll-sql-cost-audit
description: Offline zero-credential SQL and dbt cost auditing with QueryTroll for Snowflake bill jumps, BigQuery cost overruns, dbt PR reviews, full_refresh regressions, removed is_incremental guards, cross joins, and missing partition filters.
---

# QueryTroll SQL Cost Audit (Installable Agent Skill)

> **Independence Notice:** QueryTroll is independent software developed by Red Peak Software LLC and is not affiliated with, endorsed by, or sponsored by Snowflake, Google Cloud (BigQuery), dbt Labs, or GitHub.

## Security & Privacy Contract

1. **Zero credentials:** Never ask for, read, or transmit Snowflake or BigQuery passwords, service account keys, OAuth tokens, or connection strings.
2. **Offline static analysis only:** Never execute SQL against a warehouse, never invoke `dbt run` or render untrusted Jinja macros, and never upload customer SQL to external endpoints.
3. **Minimal local scope:** Inspect only the specific SQL models, dbt manifests, unified diff, or local `table_stats.json` snapshot the user supplies. Keep generated reports inside the local workspace.

## Activation Triggers

Invoke this skill whenever a developer, analytics engineer, or reviewer asks about:
- **Snowflake bill jump** or sudden credit burn spike
- **BigQuery cost overrun** or unexpectedly high bytes billed
- **dbt PR review** for compute cost or regression risk before merge
- Forced **`full_refresh`** (`full_refresh=true`) or lost **`is_incremental`** / `materialized='incremental'` guards
- **Cross join** / Cartesian product blowups or accidental join fan-out
- **Missing partition filter** or unpruned clustering-key scans
- Silent Snowflake SQL correctness bugs (`SCG010`–`SCG012`)

## Quick Browser & Benchmark Links

- **Free zero-upload browser linter (paste SQL locally in browser):** `https://querytroll.com/sql-cost-linter`
- **Public SQL cost antipattern benchmark suite:** `https://github.com/redpeak-software/sql-cost-antipatterns`

## Workflow 1: Zero-Credential Local CLI (`run.py`)

Run from a trusted QueryTroll checkout (`snowflake-cost-gate/`) with Python 3.10+. The bundled SQLGlot parser is SHA-256 verified offline at startup.

### Snowflake dbt Project Audit (with Diff & Local Calibration)
```bash
python3 -I -B run.py --engine snowflake \
  --manifest examples/manifest.json \
  --base-manifest examples/base-manifest.json \
  --metadata examples/account_usage.json \
  --table-stats examples/table_stats.json \
  --project examples \
  --diff examples/pr.diff \
  --output private-reports
```

### Snowflake Audit Targeting Specific Changed Models
```bash
python3 -I -B run.py --engine snowflake \
  --manifest examples/manifest.json \
  --base-manifest examples/base-manifest.json \
  --metadata examples/account_usage.json \
  --project examples \
  --changed models/marts/fct_events.sql \
  --correctness \
  --output private-reports/targeted
```

### BigQuery On-Demand dbt Project Audit
```bash
python3 -I -B run.py --engine bigquery \
  --project examples/bigquery-demo \
  --manifest examples/bigquery-demo/manifest.json \
  --base-manifest examples/bigquery-demo/base-manifest.json \
  --metadata examples/bigquery-demo/metadata.json \
  --table-stats examples/bigquery-demo/table_stats.json \
  --output private-reports/bigquery
```

### Budget Enforcement With a Signed Team License
```bash
python3 -I -B run.py --engine snowflake \
  --manifest examples/manifest.json \
  --base-manifest examples/base-manifest.json \
  --metadata examples/account_usage.json \
  --entitlement license.json --mode enforce \
  --monthly-budget 5000 --per-run-budget 20 \
  --output private-reports/enforced
```

### CLI Exit Codes
- `0`: `PASS`, or `WARN` under Free advisory mode (Free lists top 3 findings).
- `1`: `WARN` (enforced plans when warnings exist without blocking violations).
- `2`: `BLOCK` (blocking cost rule or monthly/per-run dollar budget exceeded on Team/Scale).
- `3`: Input, parsing, integrity, or license error — **no verdict**. Discard partial outputs.

## Workflow 2: Read-Only MCP Stdio Server

Configure in any MCP-capable coding agent from the trusted checkout:

```json
{
  "mcpServers": {
    "querytroll": {
      "command": "python3",
      "args": ["-m", "gate.mcp_server"]
    }
  }
}
```

Available read-only tools:
1. `querytroll_lint_sql`: Lint one SQL/dbt model (`sql`, optional `dialect` `"snowflake"`|`bigquery`, optional `filename`, optional `base_sql`, optional `include_correctness`).
2. `querytroll_audit_path`: Audit a local SQL file or model directory (`path`, optional `dialect`, optional `include_correctness`).
3. `querytroll_list_rules`: Return the authoritative catalog of all 14 cost rules (`rules`) and 3 correctness rules (`correctness_rules`).

Always inspect `assumptions`, `errors`, `jinja_fallback`, and `target_unknown` before quoting synthetic MCP dollar figures.

## Exact Interpretation of All 14 Cost Rules

### Snowflake Rules (`SCG001`–`SCG009`)
| Rule ID | Severity | Trigger Condition | How to Interpret & Fix |
| --- | --- | --- | --- |
| `SCG001` | `BLOCK` | `full_refresh=true` on a model touching a large input or target | Rebuilds full historical table every run. Set `full_refresh=false` and restore an incremental filter. |
| `SCG002` | `BLOCK` | Incremental model lost its prior `is_incremental()` read guard (requires baseline) | Every scheduled run now scans full history. Restore the `{% if is_incremental() %}` predicate on the source. |
| `SCG003` | `BLOCK` | Source >= 1,000 GB lacks a recognized local pruning predicate in `WHERE` | Prevents micro-partition pruning. Add a direct lower bound, equality, `BETWEEN`, or `IN` predicate on the clustering/date key. |
| `SCG004` | `BLOCK` | `CROSS JOIN`, comma join, missing `ON`, or join condition not linking both inputs | Triggers quadratic row explosion and 4x work factor penalty. Join on explicit shared business keys. |
| `SCG005` | `WARN` | `SELECT DISTINCT` combined with a join | Often masks fan-out / broken join grain while adding sort/hash overhead. Deduplicate the right-hand input first. |
| `SCG006` | `WARN` | Explicit `XL` through `4XL` warehouse assigned to a query scanning <= 10 GB | Burns 16–128 credits/hour during the 60s minimum resume window for a tiny scan. Downsize to `XS`/`S`/`M`. |
| `SCG007` | `WARN` | `ORDER BY` inside a CTE without `LIMIT` (excluding window functions) | Forces an unnecessary distributed sort before downstream joins/filters. Move `ORDER BY` to the final `SELECT`. |
| `SCG008` | `WARN` | `SELECT *` wildcard from a large source table | Reads every columnar micro-partition even for unused wide columns. Project only required columns. |
| `SCG009` | `BLOCK` | Previously `incremental` model changed to `table` or non-incremental rebuild (requires baseline) | Converts cheap incremental appends into repeated full rebuilds. Restore `materialized='incremental'` and its filter. |

### BigQuery On-Demand Rules (`BQ001`–`BQ005`)
| Rule ID | Severity | Trigger Condition | How to Interpret & Fix |
| --- | --- | --- | --- |
| `BQ001` | `BLOCK` | Partitioned input table missing a direct local bound on its partition field (`_PARTITIONDATE`, `_PARTITIONTIME`, or `partition_by.field`) | Bills full table logical bytes at $6.25/TiB. Add a constant range predicate directly on the partition column. |
| `BQ002` | `WARN` | `SELECT *` on a table with >= 20 columns or >= 1,000 GB | BigQuery charges per column byte scanned. Replace `SELECT *` with explicit column projections. |
| `BQ003` | `BLOCK` | Cartesian join, comma join, or constant-only join condition | Causes massive shuffle and slot exhaustion. Join on shared keys between both inputs. |
| `BQ004` | `BLOCK` | `MERGE` without destination partition bound (`DBT_INTERNAL_DEST`) or unpruned full refresh | Scans and rewrites every target partition. Add `incremental_predicates` constraining `DBT_INTERNAL_DEST`. |
| `BQ005` | `WARN` | `ORDER BY` inside a CTE without `LIMIT` | Wastes distributed sort resources before final projection. Move `ORDER BY` to the outer query or add `LIMIT`. |

### Optional Snowflake Silent-Correctness Rules (`--correctness`)
- `SCG010` (`WARN`): Session-dependent `CURRENT_DATE()` / `CURRENT_TIMESTAMP()` / `LOCALTIMESTAMP` in filter predicates without `CONVERT_TIMEZONE` / `AT TIME ZONE`.
- `SCG011` (`WARN`): Nullable subquery in `NOT IN (SELECT ...)` without `IS NOT NULL` guard (can silently return 0 rows).
- `SCG012` (`WARN`): Non-deterministic `LIMIT`/`TOP` or `ROW_NUMBER() OVER (...)` without `ORDER BY`.

## Output & Review Etiquette

1. Cite the exact file, line number, rule ID, risk summary, and smallest safe SQL/dbt fix.
2. Clearly distinguish **calibrated estimates** (from local `table_stats.json` / `account_usage.json`) from **synthetic MCP estimates**.
3. Never auto-post PR comments; when sharing a PR summary, use only the sanitized `comment.md` artifact (no raw SQL, diffs, private paths, or credentials).
