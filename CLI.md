# AXIOM CLI

The AXIOM CLI provides command-line access to AXIOM AI engineering workflows.

## Core

    axiom version
    axiom init <name>
    axiom doctor
    axiom info
    axiom status

## Models

    axiom model list
    axiom model add <model>
    axiom model inspect <path>
    axiom model search <query>

## Datasets

    axiom dataset inspect <path>
    axiom dataset clean <path>
    axiom dataset validate <path>
    axiom dataset stats <path>

## Project

    axiom project info
    axiom project validate

## Configuration

    axiom config show
    axiom config validate

## Training

    axiom train

## Evaluation

    axiom evaluate

## Runtime

    axiom serve

## Integrations

    axiom integration list
    axiom integration add

## Hugging Face

    axiom hf login
    axiom hf status
    axiom hf logout

## SuperCompress

    axiom supercompress status
    axiom supercompress compress <context-file>

## MCP

    axiom mcp

## Added in Beta.4

- axiom doctor
- axiom info
- axiom status
- axiom model inspect
- axiom model search
- axiom dataset validate
- axiom dataset stats
- axiom project info
- axiom project validate
- axiom config show
- axiom config validate

## Planned

- Training execution commands
- Evaluation commands
- Model benchmarking
- Runtime serving controls
- Telemetry inspection
- Experiment management
- Deployment automation
- Plugin management
