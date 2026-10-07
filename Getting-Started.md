# Getting Started

This is the fastest route from a fresh AXIOM checkout to the Control Center.

## 1. Clone AXIOM

```bash
git clone https://github.com/NetCore-Technologies/AXIOM-AI.git
cd AXIOM-AI
```

## 2. Create a Python environment

Linux/macOS:

```bash
python -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

## 3. Install AXIOM

```bash
pip install -e .
```

## 4. Build the UI

```bash
npm install
npm run build
```

## 5. Initialize a project

```bash
axiom init my-first-ai
```

This creates the AXIOM project configuration, including `axiom.yaml`.

## 6. Explore

Continue with:

- [[First Boot & Administrator Setup]]
- [[Control Center]]
- [[CLI]]
- [[Architecture]]

> AXIOM is in active beta development. Prefer `axiom --help` and the current repository files when a command differs between releases.
