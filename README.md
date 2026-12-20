# Red Peak Software — Open-Source Agent Skills

Free, MIT-licensed `SKILL.md` skills for coding agents (Claude Code, Codex, Cursor, Windsurf, OpenCode, and any Agent Skills-compatible harness). Every skill is local-only, zero-credential, and deterministic.

## Install

```bash
npx skills add redpeak-software/skills
```

Or install a single skill:

```bash
npx skills add redpeak-software/skills --skill querytroll-sql-cost-audit
```

## Included Skills

| Skill | What it does |
| --- | --- |
| [`querytroll-finops-guard-lite`](skills/querytroll-finops-guard-lite/SKILL.md) | Fast offline triage for a single SQL before/after change to spot avoidable scans before a full dbt review. |
| [`querytroll-sql-cost-audit`](skills/querytroll-sql-cost-audit/SKILL.md) | Offline zero-credential SQL and dbt cost auditing for Snowflake and BigQuery (14 cost rules + 3 correctness checks, CLI & stdio MCP). |
| [`canarycell`](skills/canarycell/SKILL.md) | Offline pre-install security gate for `SKILL.md` files, prompt templates, and MCP servers with redacted synthetic canary replay. |
| [`tracekeel`](skills/tracekeel/SKILL.md) | Local forensic flight recorder for AI coding-agent transcripts: cost, retry-loop waste, redacted secret touches, and blast radius. |
| [`cardigauge`](skills/cardigauge/SKILL.md) | Static cardinality auditor for Prometheus, OpenTelemetry, and Datadog instrumentation in Go, Python, JS/TS, and PromQL. |
| [`kerbwright`](skills/kerbwright/SKILL.md) | Source-level WCAG 2.1 A/AA accessibility auditor and shadow-copy patcher for Shopify Liquid themes. |

## Hosted API / Paid MCP Tools (Pay-Per-Audit)

Run Red Peak's deterministic auditors on demand via REST API or as hosted MCP tools on Apify Store — pay only per audit with no subscription:

| Apify Actor | Pricing | What it audits |
| --- | --- | --- |
| [MCP Security Auditor](https://apify.com/redpeaksoftware/redpeak-mcp-security-auditor) | `$0.10/audit` | Static + synthetic canary security audit for MCP server configs and `SKILL.md` bundles. |
| [Snowflake SQL Cost Auditor](https://apify.com/redpeaksoftware/redpeak-sql-cost-auditor) | `$0.05/audit` | Snowflake SQL & dbt cost anti-pattern review with zero warehouse credentials. |
| [Merchant Catalog Feed Validator](https://apify.com/redpeaksoftware/redpeak-feed-qa) | `$0.10/audit` | E-commerce product feed QA for missing attributes, broken URLs, and schema errors. |
| [Supplier Price List Diff Auditor](https://apify.com/redpeaksoftware/redpeak-supplier-diff) | `$0.15/audit` | Vendor price-sheet diffing to catch silent cost hikes, dropped SKUs, and margin bleed. |
| [Marketplace Variant Matrix Gap Auditor](https://apify.com/redpeaksoftware/redpeak-variant-gaps) | `$0.10/audit` | Variant matrix QA to flag missing size/color combinations and broken parent-child SKUs. |

## Related Tools & Skills

- **GitHub Marketplace Action (Live):** [QueryTroll SQL Cost Gate](https://github.com/marketplace/actions/querytroll-sql-cost-gate) ([`redpeak-software/querytroll-action`](https://github.com/redpeak-software/querytroll-action))
- **Open-Source GitHub Actions & Benchmarks:** [canarycell-action](https://github.com/redpeak-software/canarycell-action) · [tracekeel-action](https://github.com/redpeak-software/tracekeel-action) · [weightlock-action](https://github.com/redpeak-software/weightlock-action) · [sql-cost-antipatterns](https://github.com/redpeak-software/sql-cost-antipatterns) · [mcp-security-benchmarks](https://github.com/redpeak-software/mcp-security-benchmarks)
- **Free Zero-Upload Browser Tools:**
  - [QueryTroll SQL Cost Linter](https://querytroll.com/sql-cost-linter) (Snowflake & BigQuery SQL)
  - [GroveMargin CSV Bleed Auditor](https://grovemargin.com/csv-bleed-auditor) (Shopify & supplier catalog CSVs)
  - [Red Peak Software](https://redpeaksoftware.com/)

## Links

- **QueryTroll** (Offline SQL & dbt Cost Gate): https://querytroll.com
- **GroveMargin** (Shopify Order Operations): https://grovemargin.com
- **Red Peak Software**: https://redpeaksoftware.com

## License

MIT License — see [LICENSE](LICENSE).

Red Peak Software LLC is an independent software publisher and is not affiliated with, endorsed by, or sponsored by Snowflake, Google Cloud, dbt Labs, Shopify, Anthropic, OpenAI, Cursor, Vercel, or GitHub.
