# Weavatrix SEO CLI

<img src="https://weavatrix.com/assets/weavatrix-mark.png" alt="Weavatrix" width="64" height="64">

[![crates.io](https://img.shields.io/crates/v/weavatrix-seo-cli.svg)](https://crates.io/crates/weavatrix-seo-cli)
[![npm](https://img.shields.io/npm/v/weavatrix-seo.svg)](https://www.npmjs.com/package/weavatrix-seo)
[![MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Command-line surface for [Weavatrix SEO](https://github.com/Weavatrix/weavatrix-seo). Binary: **`weavatrix-seo`**.

MCP is the **same binary**: `weavatrix-seo mcp`. There is no separate agent product — see [weavatrix-seo-mcp](https://github.com/Weavatrix/weavatrix-seo-mcp) only if you want that crate/git install.

```bash
cargo install weavatrix-seo-cli --locked
npm install -g weavatrix-seo

weavatrix-seo audit --site https://example.com --json
weavatrix-seo audit --site https://example.com --repo . --html report.html --ci
weavatrix-seo compare --site https://example.com --competitor https://them.example --json
weavatrix-seo query --site https://example.com --q "FROM urls WHERE inbound_links = 0 AND indexable = true LIMIT 20" --json
weavatrix-seo retrieve --site https://example.com --q "licensed electrician vancouver" --json
weavatrix-seo plan --site https://example.com --json
weavatrix-seo mcp --allow-root .
```

| Command | MCP tool | Purpose |
|---|---|---|
| `audit` | `seo_audit` | Findings by axis, severity, authority |
| `inventory` | `seo_inventory` | Measured URLs and producers |
| `opportunities` | `seo_opportunities` | Gaps to build |
| `plan` | `seo_plan` | Architecture plan |
| `compare` | `seo_compare` | Competitor structure |
| `query` | `seo_query` | Bounded DSL |
| `retrieve` | `seo_retrieve` | Candidate pages |
| `explain` | `seo_explain` | Evidence chain |
| `diff` | `seo_diff` | Snapshot delta |
| `mcp` | *(15 tools)* | Agent host |

Full examples and agent configs: [weavatrix-seo README](https://github.com/Weavatrix/weavatrix-seo). MIT.
