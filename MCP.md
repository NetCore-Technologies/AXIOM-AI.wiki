# MCP

AXIOM includes a local stdio MCP server for model, dataset, hardware, and
planning context.

Start it from an MCP client configuration with:

```bash
axiom mcp serve
```

The MCP process is separate from the HTTP daemon. Keep tokens, passwords, and
other secrets out of MCP configuration and report only the tools your client
actually exposes.
