---
name: cardigauge
description: Scan Go, Python, JavaScript, TypeScript and PromQL changes for Prometheus, OpenTelemetry and Datadog cardinality risks before merge. Explain synthetic monthly cost and recommend bounded metric dimensions.
---

# Review metric cardinality

1. Identify the changed instrumentation and related recording rules or alerts.
   Work from the target repository. Keep source and reports local.
2. Run the bundled `bin/cardigauge scan <path> --json --fail-on high` for the
   relevant source and rule paths. Use the installed binary path when the
   target is a different checkout. Never execute scanned code.
3. With MCP, use `cardigauge_scan_path` with a relative `path`, or
   `cardigauge_scan_snippet` with `language` and `code`. Check `isError`
   before reading the report. The server starts with `cardigauge mcp`.
4. Treat exit 1 as a gate failure and exit 2 as incomplete analysis. For each
   high finding give the file, line, rule, cause and a concrete change.
   Confirm required alert groups and selectors before suggesting aggregation.
   Explain which dependencies still need review.
5. Label all costs synthetic. Use `synthetic_estimate` once per scan.
   Multiple findings can share a site. Avoid summing their multipliers.
   Report the cap if reached and distinguish assumptions from measured usage.
6. After an authorized fix, rescan the same scope. Report remaining findings
   and any unsupported patterns. A clean scan does not guarantee a budget.
