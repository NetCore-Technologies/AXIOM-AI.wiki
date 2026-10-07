<div align="center">

# AXIOM

### AI ENGINEERING PLATFORM

> **Build AI. Own AI.**

Local-first AI engineering for models, datasets, training, evaluation, runtime, MCP, diagnostics and telemetry.

[AXIOM Repository](https://github.com/NetCore-Technologies/AXIOM-AI) ·
[Website](https://netcore-technologies.github.io/AXIOM-AI/) ·
[Releases](https://github.com/NetCore-Technologies/AXIOM-AI/releases)

</div>

---

# ◈ AXIOM at a glance

AXIOM is built around a simple idea:

> **AI engineering should be one observable, controllable workspace instead of a collection of disconnected tools.**

The platform brings the complete engineering flow together:

```text
┌──────────────┐
│    MODELS    │
└──────┬───────┘
       ↓
┌──────────────┐
│   DATASETS   │
└──────┬───────┘
       ↓
┌──────────────┐
│   TRAINING   │
└──────┬───────┘
       ↓
┌──────────────┐
│  EVALUATION  │
└──────┬───────┘
       ↓
┌──────────────┐
│   RUNTIME    │
└──────┬───────┘
       ↓
┌──────────────┐
│ DIAGNOSTICS  │
└──────┬───────┘
       ↓
┌──────────────┐
│     MCP      │
└──────────────┘
```

---

# ◈ Explore AXIOM

## Start here

| Documentation | Description |
| --- | --- |
| [[Getting Started]] | Get AXIOM running and start your first project |
| [[Installation]] | Source installation and release package information |
| [[First Boot & Administrator Setup]] | Welcome flow, administrator setup, login and session behaviour |
| [[Control Center]] | Understand the AXIOM Control Center and workspace |
| [[CLI]] | AXIOM command-line interface and common commands |

---

# ◈ Control Center

The **AXIOM Control Center** is the main engineering interface.

| Area | Documentation | What it covers |
| --- | --- | --- |
| ⚡ Models | [[Models]] | Model metadata, assets and local model workflows |
| ◈ Datasets | [[Datasets]] | Validation, cleaning and training data preparation |
| ⌁ Training | [[Training]] | Training plans, configuration and resource planning |
| ◎ Evaluation | [[Evaluation]] | Model quality checks and evaluation workflows |
| ▣ Runtime | [[Runtime]] | Execution, health and operational state |
| ⌬ MCP | [[MCP]] | Servers, tools, resources, prompts, requests and schemas |
| ◌ Diagnostics | [[Diagnostics]] | Health, errors and engineering diagnostics |
| ≋ Telemetry | [[Logs & Telemetry]] | Logs, runtime signals and troubleshooting information |

---

# ◈ Engineering documentation

Understand how AXIOM works under the hood.

| Documentation | Description |
| --- | --- |
| [[Architecture]] | AXIOM platform and repository architecture |
| [[Configuration]] | Project configuration and `axiom.yaml` |
| [[Development]] | Development workflow and engineering practices |
| [[Testing]] | Testing strategy and areas of coverage |
| [[Troubleshooting]] | Common development, UI and release problems |

---

# ◈ Project documentation

Everything around building, securing and contributing to AXIOM.

| Documentation | Description |
| --- | --- |
| [[Security]] | Security guidance and sensitive-data handling |
| [[Contributing]] | How to contribute to AXIOM |
| [[Releases]] | Release channels and platform artifacts |
| [[Roadmap]] | Current direction and future work |
| [[FAQ]] | Common AXIOM questions |

---

# ◈ The AXIOM lifecycle

AXIOM connects the entire engineering process:

### 01 — Models

Understand the model you are working with and keep local model state visible.

### 02 — Datasets

Validate and prepare data before it reaches training.

### 03 — Training

Turn configuration into repeatable training plans.

### 04 — Evaluation

Measure model behaviour and keep results visible.

### 05 — Runtime

Move from engineering into execution and monitor operational state.

### 06 — Diagnostics

Understand system health, failures and runtime behaviour.

### 07 — MCP

Inspect tools, servers, schemas and requests from the same engineering surface.

---

# ◈ First boot

AXIOM's initial user journey is designed around a guided setup:

```text
WELCOME
   ↓
ADMINISTRATOR SETUP
   ↓
LOGIN
   ↓
CONTROL CENTER
```

The current beta flow includes administrator username/password setup, password validation, authentication, inactivity timeout and password-change controls.

Read the complete flow:

→ [[First Boot & Administrator Setup]]

---

# ◈ Local-first engineering

AXIOM is designed around **local ownership and observability**.

### LOCAL-FIRST

Keep important AI workflows and system state close to the operator.

### OBSERVABLE

Make health, runtime state, requests and diagnostics visible.

### PERFORMANCE-FOCUSED

Respect available hardware and avoid unnecessary infrastructure.

### MODULAR

Keep engineering areas separated so the platform can evolve cleanly.

### OPEN

Build inspectable software and document how it works.

---

# ◈ Architecture overview

At the centre of AXIOM is the Control Center, connecting the major engineering systems:

```text
                         AXIOM CONTROL CENTER
                                  │
        ┌─────────────┬───────────┼───────────┬─────────────┐
        │             │           │           │             │
        ▼             ▼           ▼           ▼             ▼
      MODELS       DATASETS    TRAINING   EVALUATION     RUNTIME
        │             │           │           │             │
        └─────────────┴───────────┼───────────┴─────────────┘
                                  │
                                  ▼
                            DIAGNOSTICS
                                  │
                                  ▼
                                 MCP
```

Full documentation:

→ [[Architecture]]

---

# ◈ CLI quick reference

Initialize a project:

```bash
axiom init my-first-ai
```

Generate a training plan:

```bash
axiom train plan
```

See available commands:

```bash
axiom --help
```

Complete reference:

→ [[CLI]]

---

# ◈ Release ecosystem

AXIOM is distributed through cross-platform release artifacts.

### Windows

```text
.exe
.msi
.ps1
.bat
```

### Linux

```text
.deb
.AppImage
.sh
.elf
```

See:

→ [[Releases]]

Or visit the live release page:

https://github.com/NetCore-Technologies/AXIOM-AI/releases

---

# ◈ Development

AXIOM is actively developed under **NetCore Technologies**.

The repository includes:

```text
axiom/
src/
scripts/
tests/
docs/
website/
.github/workflows/
```

The codebase contains the Python package/CLI, Control Center frontend, testing infrastructure, documentation, website and release automation.

Developer documentation:

→ [[Development]]

Contribution guide:

→ [[Contributing]]

---

# ◈ Security

Never commit:

```text
passwords
API keys
access tokens
GPG private keys
production credentials
private datasets
```

Security documentation:

→ [[Security]]

Vulnerability reporting:

[AXIOM SECURITY.md](https://github.com/NetCore-Technologies/AXIOM-AI/blob/main/SECURITY.md)

---

# ◈ Troubleshooting

When something breaks, start with observable state:

```text
SYMPTOM
   ↓
HEALTH
   ↓
LOGS
   ↓
REQUEST
   ↓
CONFIGURATION
   ↓
REPRODUCE
   ↓
FIX
```

→ [[Troubleshooting]]

→ [[Diagnostics]]

→ [[Logs & Telemetry]]

---

# ◈ Documentation map

### Getting started
[[Getting Started]] · [[Installation]] · [[First Boot & Administrator Setup]]

### Control Center
[[Control Center]] · [[Models]] · [[Datasets]] · [[Training]] · [[Evaluation]] · [[Runtime]] · [[MCP]] · [[Diagnostics]] · [[Logs & Telemetry]]

### Engineering
[[CLI]] · [[Configuration]] · [[Architecture]] · [[Development]] · [[Testing]] · [[Troubleshooting]]

### Project
[[Security]] · [[Contributing]] · [[Releases]] · [[Roadmap]] · [[FAQ]]

---

# ◈ External resources

<div align="center">

**AXIOM**

[GitHub Repository](https://github.com/NetCore-Technologies/AXIOM-AI)

[AXIOM Website](https://netcore-technologies.github.io/AXIOM-AI/)

[GitHub Releases](https://github.com/NetCore-Technologies/AXIOM-AI/releases)

[GitHub Issues](https://github.com/NetCore-Technologies/AXIOM-AI/issues)

[NetCore Technologies](https://github.com/NetCore-Technologies)

</div>

---

<div align="center">

## AXIOM

### **Build AI. Own AI.**

*NetCore Technologies*

</div>

