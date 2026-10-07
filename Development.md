# Development

## Development loop

```text
CHANGE
  ↓
CHECK
  ↓
BUILD
  ↓
TEST
  ↓
REVIEW
  ↓
COMMIT
```

## Repository checks

Before committing:

```bash
git diff --check
```

Use the current package scripts for linting, type checking and UI builds.

## Release engineering

Release automation lives under:

```text
.github/workflows/release-assets.yml
```

Release tags drive the cross-platform packaging workflow.
