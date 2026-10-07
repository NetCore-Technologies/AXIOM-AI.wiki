# Datasets

Datasets provides a deliberate workflow for preparing training data.

## Typical workflow

```text
SOURCE
  ↓
VALIDATE
  ↓
INVALID RECORDS
  ↓
DUPLICATES
  ↓
CLEAN
  ↓
TRAINING DATA
```

## JSONL

AXIOM development datasets may use JSONL records containing instruction/output data.

Example:

```json
{"instruction":"Example task","output":"Example answer"}
```

Review data quality before sending it into a training pipeline.
