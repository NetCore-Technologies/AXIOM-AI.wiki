# AXIOM

> Know what your machine can run before you start.

AXIOM is a terminal-first local CLI and loopback daemon for the work that comes
before an AI job. It inspects model files, checks JSONL datasets, reads the
machine, and gives you a useful next command.

## Current release

[v0.2.0-beta.8](https://github.com/NetCore-Technologies/AXIOM-AI/releases/tag/v0.2.0-beta.8)

## Start here

```bash
axiom --help
axiom guide
axiom summary
```

Run bare `axiom` when you want the interactive entry point. It prints the
command map, shows the startup mark once per terminal session, starts the local
daemon on an available loopback port, and stays attached until `Ctrl-C`.

## Questions AXIOM answers

- What is in this model directory? `axiom model inspect ./models/my-model`
- Is this JSONL dataset structurally usable? `axiom dataset validate ./data/train.jsonl`
- What hardware is available? `axiom system info`
- What is a reasonable starting plan? `axiom train plan 7 --method qlora`
- Which developer tools are visible? `axiom tools doctor`

AXIOM reports local facts and planning estimates. It does not claim to have run
training, benchmarked a model, or measured a third-party optimization.

## Product boundary

AXIOM is a local CLI, a small read-only loopback daemon, and a static landing
page. It is not a hosted workspace, inference server, account service, or
browser control center. Training and inference remain outside the current
product.

## Documentation

### Getting started

- [[Getting Started]]
- [[Installation]]
- [[CLI]]
- [[Runtime]]

### Workflows

- [[Models]]
- [[Datasets]]
- [[Training]]
- [[Diagnostics]]
- [[MCP]]

### Engineering

- [[Architecture]]
- [[Configuration]]
- [[Development]]
- [[Testing]]

### Operations

- [[Security]]
- [[Troubleshooting]]
- [[Releases]]
- [[Roadmap]]
- [[FAQ]]

### Community

- [[Contributing]]

## Links

- [Website](https://netcore-technologies.github.io/AXIOM-AI/)
- [Repository](https://github.com/NetCore-Technologies/AXIOM-AI)
- [Releases](https://github.com/NetCore-Technologies/AXIOM-AI/releases)
- [Discussions](https://github.com/NetCore-Technologies/AXIOM-AI/discussions)
