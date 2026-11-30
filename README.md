# Homebrew Tap for `pgveil`

Homebrew formulas for [pgveil](https://github.com/duhanguler/pgveil), a PostgreSQL wire-protocol proxy, AST SQL firewall, virtual RLS rewriter, PII masker, and MCP server in Go.

## Install

```bash
brew install duhanguler/tap/pgveil
```

Or tap first:

```bash
brew tap duhanguler/tap
brew install pgveil
```

## Quick Usage

```bash
# Verify install
pgveil version

# Run the in-memory PostgreSQL sandbox + web console (:8088)
pgveil demo

# Scan a live PostgreSQL database for PII columns
pgveil discover --dsn "postgres://user:pass@localhost:5432/mydb"

# Start the wire proxy (:6432) and web console (:8088)
pgveil serve --config pgveil.yaml

# Start the native MCP stdio server for Claude Desktop or Cursor
pgveil mcp --config pgveil.yaml --profile ai_agent
```

## Upgrade

```bash
brew update && brew upgrade pgveil
```
