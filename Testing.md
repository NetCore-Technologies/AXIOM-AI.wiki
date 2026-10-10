# Testing

AXIOM testing covers the CLI, daemon, landing page, and release boundary.

## Areas

- CLI behaviour and command contracts.
- Model, dataset, hardware, and plan flows.
- Loopback binding and daemon JSON routes.
- MCP stdio behaviour.
- Landing-page accessibility and install controls.
- Linux and Windows package contracts.

## Local checks

```bash
.venv/bin/python -m pytest -q
npm run lint
npm run build
npm run e2e
git diff --check
```

Record the AXIOM version, platform, hardware, command, and relevant output in
a bug report. Do not include credentials or private data.
