# Homebrew Tap

Homebrew formulas maintained by Duhan Guler:

- **`kernid`**: Offline-first EU CRA SBOM, ELF/DWARF reachability VEX, and vulnerability CLI ([kernid.com/cli](https://kernid.com/cli/))
- **`pgveil`**: Zero-trust PostgreSQL wire-protocol PII masking, Virtual RLS, and AI-agent SQL firewall proxy ([github.com/duhanguler/pgveil](https://github.com/duhanguler/pgveil))

## Install

```bash
# KernID CLI (macOS arm64/amd64, Linux arm64/amd64)
brew install duhanguler/tap/kernid

# pgveil
brew install duhanguler/tap/pgveil
```

Or tap first:

```bash
brew tap duhanguler/tap
brew install kernid
brew install pgveil
```

## Upgrade

```bash
brew update && brew upgrade kernid
```
