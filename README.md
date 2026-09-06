# ALFA Core research workspace

> **Mixed Python workspace for ALFA/Cerber experiments and local model integrations**

This repository is a collection of overlapping experiments rather than a
single, versioned application. The root contains multiple Python entry points,
configuration samples, optional container files, scripts for Windows/Linux/
Termux and historical documentation. Names such as ALFA, Cerber and Guardian
refer to modules or concepts in this workspace, not separately released
services.

## Repository map

```text
alfa_cli.py, alfa_guard.py, alfa_master.py  root entry-point experiments
alfa_complete_system.py, brain.py           orchestration and reasoning code
ai_local.py, openai_integration.py          model/provider integration code
requirements*.txt, pyproject.toml           several dependency sets
Dockerfile*, docker-compose*.yml            container experiments
README_*.md, INSTRUKCJA.md                  historical and component material
```

## Setup

The project includes several alternative dependency declarations. Start in a
virtual environment and select only the requirements needed by the entry point
you are reviewing:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
```

`requirements-dev.txt` and `requirements_alfa_openai.txt` are additional,
more specialised sets. Installation scripts (`install.*`, `start.*` and
`install_termux.sh`) should be inspected before use because they are
platform-specific.

## Configuration

`.env.example` and `config.toml4.example` are examples, not a safe production
configuration. Copy samples to untracked local files and provide only the
provider values required for a chosen experiment. Do not commit credentials,
database files, logs, device data or model outputs containing private content.

## Status and limitations

The workspace includes experimental policy, filtering, routing and
model-integration code. It has multiple possible entry points and no single
documented release path. Rule outcomes or model output must be independently
validated; they are not proof of correctness, safety, privacy or security.

## Licence

No repository-level `LICENSE` file is tracked. Historical documents may use
different terminology or licence labels; confirm the rights for a specific
file with the owner before reuse.
