# Backend.AI Docs Sample

A technical documentation portfolio built with **Docs-as-Code** (Sphinx, reStructuredText, and GitHub Actions) following the **Diataxis** framework. It models documentation workflows for AI infrastructure, GPU container scheduling, and resource configuration.

## Documentation Structure

- **Tutorials** (`docs/tutorials/`): Step-by-step onboarding for launching a first GPU compute session.
- **How-to Guides** (`docs/how-to/`): Task-oriented guides for resource allocation, multi-GPU scheduling, and storage mounting.
- **Reference** (`docs/reference/`): Technical specifications for CLI options, environment variables, and resource policies.
- **Explanation** (`docs/explanation/`): Architectural concepts behind Backend.AI scheduling and container orchestration.

## Local Build

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
sphinx-build -b html docs docs/_build/html
```
