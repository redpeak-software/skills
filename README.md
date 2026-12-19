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

## Links

- **QueryTroll** (Offline SQL & dbt Cost Gate): https://querytroll.com
- **GroveMargin** (Shopify Order Operations): https://grovemargin.com
- **Red Peak Software**: https://redpeaksoftware.com

## License

MIT License — see [LICENSE](LICENSE).

Red Peak Software LLC is an independent software publisher and is not affiliated with, endorsed by, or sponsored by Snowflake, Google Cloud, dbt Labs, Shopify, Anthropic, OpenAI, Cursor, Vercel, or GitHub.
