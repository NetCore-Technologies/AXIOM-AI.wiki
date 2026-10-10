# Diagnostics

Diagnostics answers what is installed, what the machine exposes, and what the
local project can do next.

```bash
axiom doctor
axiom info
axiom status
axiom system info
axiom tools list
axiom tools doctor
axiom summary --json
```

For the daemon:

```bash
curl http://127.0.0.1:<port>/health
curl http://127.0.0.1:<port>/api/summary
```

Capture the AXIOM version, operating system, hardware, command, and relevant
output when reporting a problem. Remove secrets and private dataset contents.
