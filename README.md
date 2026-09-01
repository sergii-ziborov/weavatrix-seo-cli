# Weavatrix SEO CLI

[![MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![MSRV](https://img.shields.io/badge/MSRV-1.88-blue.svg)](Cargo.toml)

Command-line surface for [Weavatrix SEO](https://github.com/Weavatrix/weavatrix-seo). The engine stays in that repository. This binary is `weavatrix-seo`. `weavatrix-seo mcp` launches the [MCP host](https://github.com/Weavatrix/weavatrix-seo-mcp).

```bash
cargo install --git https://github.com/Weavatrix/weavatrix-seo-cli --locked
weavatrix-seo audit --site https://example.com --json
```

Or from a checkout:

```bash
cargo install --path . --locked
```

Same license and evidence rules as the engine: MIT, read-only, missing evidence is unmeasured.

## License

MIT. See [LICENSE](LICENSE).
