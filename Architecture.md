# Architecture

AXIOM is organized around separate engineering concerns connected through the Control Center.

```text
                 ┌─────────────────────────┐
                 │   AXIOM CONTROL CENTER  │
                 └────────────┬────────────┘
                              │
      ┌────────────┬──────────┼─────────┬────────────┐
      ▼            ▼          ▼         ▼            ▼
   Models       Datasets   Training  Evaluation   Runtime
      │            │          │         │            │
      └────────────┴──────────┼─────────┴────────────┘
                              ▼
                        Diagnostics
                              │
                              ▼
                             MCP
```

## Major repository areas

```text
axiom/                 Python package and CLI
src/                   Control Center frontend
scripts/               Build and release helpers
website/               Static AXIOM website
tests/                 Automated tests
docs/                  Project documentation
.github/workflows/     CI and release automation
```

The repository is the authoritative source when modules or file locations change.
