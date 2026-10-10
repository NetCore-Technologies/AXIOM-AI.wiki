# Getting Started

The fastest path is to install the CLI and ask AXIOM what to do next.

## 1. Install

Use the [published installer](https://github.com/NetCore-Technologies/AXIOM-AI/wiki/Installation)
or install from source:

```bash
git clone https://github.com/NetCore-Technologies/AXIOM-AI.git
cd AXIOM-AI
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

## 2. Check the command path

```bash
axiom version
axiom --help
axiom guide
axiom summary
```

## 3. Inspect a project

```bash
axiom init my-first-ai
cd my-first-ai
axiom project validate
axiom config validate
axiom system info
```

## 4. Inspect the work

```bash
axiom model inspect ./models/my-model
axiom dataset validate ./data/train.jsonl
axiom dataset stats ./data/train.jsonl
axiom train plan 7 --method qlora
```

## 5. Start the local daemon

```bash
axiom daemon --host 127.0.0.1 --port 0
```

The operating system chooses the port. AXIOM prints the loopback URL and keeps
the daemon attached to the terminal until `Ctrl-C`.

The landing page is static; it is not required for CLI use. There is no first-
boot account or browser control center.
