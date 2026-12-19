---
name: how-to-run
description: >-
  Use ONLY when the user explicitly asks how to run, operate, or get a repo
  started for the first time, asks for a first-run guide, or invokes
  "how-to-run". Produces a machine-aware, verified step-by-step operating
  guide without modifying files or installing packages. Do NOT execute setup or
  install dependencies (use auto-setup), and do NOT trigger for quick
  single-command lookups or general codebase explanations.
---

# How to Run

Produce a verified, OS-tailored, copy-pasteable guide for getting a repository running the first time and operating it day-1—grounded in actual project files and the user's current machine, not outdated README claims.

## Core Guardrails

* **Strictly read-only on workspace & packages:** NEVER create/edit files (including `.env`), install dependencies, run migrations, or start servers/containers. Only read repo files and run harmless read-only environment checks (e.g., `--version` / `Get-Command` / `which`).
* **Verify reality over README:** Cross-check `README.md` against actual manifests, scripts, configs, and CI workflows (`.github/workflows/*` is often more truthful than docs). Explicitly flag any outdated or contradictory README steps.
* **Match the user's OS & shell:** Tailor every command to the current machine (e.g., PowerShell syntax on Windows like `.venv\Scripts\Activate.ps1` and `$env:VAR="val"` vs. bash/zsh syntax on Unix).
* **Prefer isolated instructions:** Default instructions to project-local isolation (e.g., `.venv`, local `node_modules`, isolated container/SQLite) rather than bare global installs, and warn clearly if any step touches global tools, system services, or a local database port.
* **No guessed flags or secrets:** Cite real scripts, entry points, ports, and env vars found in the repo. Distinguish **required** config/secrets from **optional** ones.

## Procedure

### 1. Inspect Ground Truth (Read-Only)
Check only the files relevant to the repo's stack:
* **Docs & onboarding:** `README.md`, `CONTRIBUTING.md`, `docs/` setup guides.
* **Runtime & build manifests:** `package.json` (`engines`, `scripts`), `pyproject.toml`, `requirements*.txt`, `Cargo.toml`, `go.mod`, `Makefile`, `justfile`, `Dockerfile`, `docker-compose*.yml`.
* **Config & secrets:** `.env.example`, `.env.template`, config loaders, and entry-point files (to catch required env vars, default ports, or CLI flags missing from docs).
* **CI truth check:** `.github/workflows/*.yml` (or equivalent) to verify exact runtime versions, install commands, and build/test steps that actually pass.

### 2. Check Prerequisites on This Machine (Read-Only)
* Run lightweight version checks ONLY for tools the repo actually needs (e.g., `python --version`, `node -v`, `pnpm -v`, `uv --version`, `docker --version`, `git --version`).
* Compare detected versions against repo requirements (`engines`, `.nvmrc`, `.python-version`, `requires-python`, `rust-toolchain.toml`) and note what is satisfied, missing, or mismatched.

### 3. Identify the Cleanest Run Path & Gotchas
* If multiple run modes exist (e.g., native vs. Docker, dev vs. prod), recommend the simplest safe path for a first run and briefly mention alternatives.
* Note any **host side-effects** (local DB ports, global tools, background services) and **platform caveats** (Windows path issues, native build tools, required external API keys).
* Identify **day-1 operating mechanics**: exact start command, local URL / CLI entry point, most useful subcommands/modes, a quick smoke test to verify it works, and how to stop or clean up afterward.

### 4. Deliver the Guide
Present the guide cleanly in chat using the format below (omit empty optional sections).

## Output Format

### Quick Overview
* **What it is:** 1 sentence (CLI / web app / API / service / library).
* **Recommended first-run path:** e.g., *Local Python `.venv`* or *Docker Compose* (with 1-line rationale).

### Prerequisites (Checked on This Machine)
| Requirement | Needed | Detected | Status |
| :--- | :--- | :--- | :--- |
| `<tool>` | `<version/spec>` | `<detected or Not found>` | `OK` / `Missing` / `Mismatch` |

### Before You Run *(omit if none)*
* **Required secrets / external accounts:** Exact env vars from `.env.example` or config loaders (distinguish required vs. optional).
* **README discrepancies & gotchas:** Outdated commands, OS-specific caveats, or host-impact warnings (e.g., default DB port collision).

### First-Time Setup
Ordered, shell-accurate, copy-pasteable commands using isolated environments (each step labeled briefly).

### How to Operate (Day-1 Usage)
* **Start / Run:** Exact command.
* **Access / Core Usage:** Local URL, CLI commands/examples, or key workflows.
* **Verify it works:** 1 quick smoke check (e.g., `--help`, health URL, sample command).

### Stop & Clean Up
* How to stop running processes/containers and how to cleanly remove local setup artifacts if done testing.

*(Optional 1-line note at end: mention `auto-setup` if the user wants you to execute the setup automatically in an isolated environment, or `safety-audit` first if it's an untrusted repo.)*
