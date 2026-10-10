# Architecture

AXIOM is deliberately small:

```text
                 ┌──────────────────────┐
                 │  Static landing page │
                 └──────────┬───────────┘
                            │ explains
┌───────────────┐     ┌─────▼─────────────┐     ┌───────────────┐
│ Python CLI    │────▶│ Local read-only   │────▶│ JSON routes   │
│ inspect/plan  │     │ loopback daemon   │     │ /health, /api │
└──────┬────────┘     └─────────┬─────────┘     └───────────────┘
       │                         │
       ▼                         ▼
  local files              local machine facts
  and metadata             and visible tools
```

## Repository areas

```text
axiom/                 Python package, CLI, daemon, and MCP server
website/               Static landing page
installers/            macOS/Linux and Windows installers
scripts/               Release helpers
tests/                 Python contract and behaviour tests
e2e/                   Browser checks for the landing page
.github/workflows/     CI, Pages, and release automation
```

The daemon is not an inference server, hosted backend, or browser control
center. The repository is authoritative when a module or route changes.
