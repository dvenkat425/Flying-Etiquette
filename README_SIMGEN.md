# AI-Driven Composite/FEA Simulation Tool (Gemini + Abaqus) — Starter

This repository currently contains a **starter scaffold** for an AI-driven simulation workflow:

- Generate a **validated simulation case spec** (JSON) using **Gemini**
- Turn that spec into an **Abaqus job** (or a stub if Abaqus isn’t available)
- Parse/export **results** and log **training data**

## What you need to add (from your company/demo)

- The existing **steel-core hard-coded Python demo** (Abaqus script or input deck generator).
- Any conventions/templates you already have (e.g., existing `.inp` patterns, a baseline `.py` Abaqus CAE script).
- Any available historical runs/data (inputs + outputs).

Once those are in the repo, we’ll connect them to the generator and enforce constraints so Gemini can only produce **safe, runnable** cases.

## Quick start

### 1) Install Python deps

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2) Set your Gemini key

Set an environment variable (preferred):

```bash
export GEMINI_API_KEY="YOUR_KEY"
```

### 3) Generate a case JSON

```bash
python -m simgen generate --prompt "Steel core coupon in tension, vary thickness"
```

This will write a JSON file under `cases/`.

### 4) Run (stub or Abaqus)

Stub mode (no Abaqus installed) will still produce a results JSON so the pipeline is demonstrable:

```bash
python -m simgen run --case cases/latest.json
```

If you have Abaqus available, set:

```bash
export ABAQUS_CMD="abaqus"
```

Then `simgen` will attempt to execute an Abaqus job using a generated script file.

## Repo layout

- `simgen/`: Python package (CLI + pipeline)
- `cases/`: Generated case JSON files (not committed)
- `runs/`: Per-run working directories and results (not committed)

