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

## GitHub Marketplace Actions & Paid Offline Tools

- **4 Live Free MIT GitHub Marketplace Actions:**
  - [QueryTroll SQL Cost Gate](https://github.com/marketplace/actions/querytroll-sql-cost-gate) ([source](https://github.com/redpeak-software/querytroll-action)) · [CanaryCell Skill & MCP Security Gate](https://github.com/marketplace/actions/canarycell-skill-mcp-security-gate) ([source](https://github.com/redpeak-software/canarycell-action)) · [TraceKeel Session Gate](https://github.com/marketplace/actions/tracekeel-session-gate) ([source](https://github.com/redpeak-software/tracekeel-action)) · [WeightLock Model Integrity](https://github.com/marketplace/actions/weightlock-model-integrity) ([source](https://github.com/redpeak-software/weightlock-action))
- **9 Live Paid Offline Tools on itch.io ([`redpeaksoftware.itch.io`](https://redpeaksoftware.itch.io/) — instant download, zero subscriptions):**
  - [KerbWright Shopify Liquid WCAG 2.1 Fixer (`$39`)](https://redpeaksoftware.itch.io/kerbwright-wcag-fixer) · [Game Asset Pre-Export QA Suite (`$29`, GPL-3.0-or-later)](https://redpeaksoftware.itch.io/game-asset-pre-export-qa-suite) · [CardiGauge Metrics Cardinality Guard (`$29`)](https://redpeaksoftware.itch.io/cardigauge-cardinality-guard) · [Studio Client Handoff Kit 5-Pack (`$29`)](https://redpeaksoftware.itch.io/studio-client-handoff-kit-5pack) · [Collection Catalog Turntable Renderer (`$24`, GPL-3.0-or-later)](https://redpeaksoftware.itch.io/collection-catalog-turntable-renderer) · [BenchSpool Pixel Pipeline 3-Pack (`$19.99`)](https://redpeaksoftware.itch.io/benchspool-pixel-pipeline-3pack) · [Maker Shop Calculator Vault 8-in-1 (`$19`)](https://redpeaksoftware.itch.io/maker-shop-calculator-vault) · [Data QA CLI Toolkit 5-in-1 (`$19`)](https://redpeaksoftware.itch.io/data-qa-cli-toolkit) · [Parametric Workshop Jigs 5-Pack (`$15`)](https://redpeaksoftware.itch.io/parametric-workshop-jigs-5pack)
- **Open-Source Benchmarks, IDE Extensions & Free Browser Tools:**
  - Benchmarks (MIT): [sql-cost-antipatterns](https://github.com/redpeak-software/sql-cost-antipatterns) · [mcp-security-benchmarks](https://github.com/redpeak-software/mcp-security-benchmarks)
  - Open VSX: [QueryTroll SQL Cost Linter](https://open-vsx.org/extension/redpeak-software/querytroll-sql-cost-linter) · [CanaryCell MCP Security Linter](https://open-vsx.org/extension/redpeak-software/canarycell-mcp-security-linter)
  - Browser Tools: [QueryTroll SQL Cost Linter](https://querytroll.com/sql-cost-linter) · [GroveMargin CSV Bleed Auditor](https://grovemargin.com/csv-bleed-auditor) · [Red Peak Software](https://redpeaksoftware.com/)

## Links

- **QueryTroll** (Offline SQL & dbt Cost Gate): https://querytroll.com
- **GroveMargin** (Shopify Order Operations): https://grovemargin.com
- **Red Peak Software**: https://redpeaksoftware.com

## License

MIT License — see [LICENSE](LICENSE).

Red Peak Software LLC is an independent software publisher and is not affiliated with, endorsed by, or sponsored by Snowflake, Google Cloud, dbt Labs, Shopify, Anthropic, OpenAI, Cursor, Vercel, or GitHub.
