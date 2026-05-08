---
name: deeptutor-local-install-macos
description: Install HKUDS/DeepTutor locally on macOS with Python 3.11, npm frontend deps, and fixes for missing undeclared Python dependencies.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [DeepTutor, macOS, Python, npm, GitHub, installation]
---

# DeepTutor local install on macOS

Use when the user wants HKUDS/DeepTutor installed from GitHub on a Mac.

## Prerequisites
- Homebrew Python 3.11 available as `python3.11`
- Node.js and npm installed
- Git installed

## Install steps
1. Choose an install folder under the user's project roots, e.g. `/Users/gil/Documents/Coding Projects/DeepTutor`.
2. Clone the repo:
   `git clone https://github.com/HKUDS/DeepTutor.git`
3. Create and activate a venv with Python 3.11:
   `python3.11 -m venv .venv`
   `source .venv/bin/activate`
4. Install the package and server extras:
   `python -m pip install --upgrade pip setuptools wheel`
   `python -m pip install -e ".[server]"`
5. Install frontend dependencies:
   `cd web && npm install && cd ..`
6. Fix missing undeclared Python deps currently needed for the CLI:
   `python -m pip install -r requirements/cli.txt loguru json-repair`
7. Verify:
   `deeptutor --help`

## Launch
- Guided setup: `python scripts/start_tour.py`
- Normal launch after setup: `python scripts/start_web.py`

## Pitfalls
- System `python3` on macOS may be 3.9 and is too old; use `python3.11`.
- `pip install -e ".[server]"` alone is not enough on current upstream state; CLI import can fail with missing `json_repair` and `loguru`.
- Installing `requirements/cli.txt` plus `loguru` and `json-repair` resolved the broken CLI on macOS.

## Verification
- `deeptutor --help` should show commands like `run`, `serve`, `chat`, and `kb`.
- `scripts/start_tour.py`, `scripts/start_web.py`, and `.env.example` should all exist in the repo root.
