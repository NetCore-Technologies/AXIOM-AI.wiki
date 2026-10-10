# Configuration

AXIOM projects use readable local configuration.

Initialization creates:

```text
axiom.yaml
```

The local model registry lives in:

```text
.axiom/
```

Keep secrets outside version-controlled files. Use `axiom config show` and
`axiom config validate` to inspect and check the current configuration. The
exact keys are defined by the repository's current examples and CLI help.
