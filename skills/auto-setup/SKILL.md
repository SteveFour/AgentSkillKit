---
name: auto-setup
description: >-
  Use ONLY when the user explicitly asks to automate first-time setup,
  bootstrap a repo, or get a cloned project set up and running for them, or
  invokes "auto-setup". Plans and executes an isolated, verified first-time
  setup with a preflight approval gate before mutating the workspace or
  environment. Do NOT trigger for single package installs, routine builds/tests,
  or read-only instructions (use how-to-run).
---

# Auto Setup

Safely automate the first-time setup required to get a repository running—enforcing project-local isolation, explicit preflight approval, clean secret handling, and a verified smoke check.

## Core Guardrails

* **Plan & approve before mutating:** NEVER run install commands, create files, start containers, or execute build/migration scripts until you present a concise **Setup Plan & Host Impact Preview** and receive user confirmation (skip re-asking only if the user already approved that exact plan in this thread).
* **Safety sanity check:** During preflight inspection, check for risky install hooks (`postinstall`, custom `setup.py`, `curl|sh`/`irm|iex`, opaque setup scripts, suspicious host modifications). If anything looks risky or the repo appears to be an unaudited third-party project with active hooks, flag it and recommend running `safety-audit` before executing.
* **Isolation-first (hard rule):**
  * **Python:** Always create/use a project-local virtual environment (e.g., `.venv`, `uv`, local `poetry`)—NEVER install into global/system Python without explicit user approval.
  * **Node / JS:** Always install project-locally (`npm ci`/`npm install`/`pnpm install`)—NEVER run `npm install -g` or global tool installs without explicit user approval.
  * **Databases & local services:** NEVER connect to an existing host database (`localhost:5432`/`3306`/`27017`/`6379`) or run destructive migrations/seeds against it without explicit user confirmation. Prefer SQLite, an isolated Docker container with non-colliding ports/volumes, or a dedicated DB name approved by the user.
* **Preserve user config & git cleanliness:** NEVER overwrite an existing `.env` or user config file. Only scaffold `.env` from `.env.example` if missing. Do not modify tracked source files unless fixing a verified setup blocker (and disclose any edit explicitly).
* **Secret boundary:** Never fabricate external API keys/tokens or copy secrets from outside the workspace. Safe local-only dev placeholders (e.g., local `SESSION_SECRET`) are fine if disclosed; pause cleanly whenever real user-supplied credentials are required.
* **Bounded recovery:** On setup failures, diagnose from actual error output and attempt at most **3 targeted fixes** within the approved isolation boundary. Never silently escalate to global installs, `sudo`/Admin elevation, or destructive resets.

## Procedure

### 1. Preflight Discovery (Read-Only)
1. Inspect manifests, scripts, `.env.example`, `docker-compose*.yml`, CI workflows, and README to identify the real setup sequence and runtime requirements.
2. Check local prerequisites (`python --version`, `node -v`, `docker --version`, etc.) to verify what is available vs. missing on this machine.
3. Check for existing local setup state (`.venv`, `node_modules`, `.env`, running containers) so you reuse or preserve it cleanly instead of clobbering it.
4. Scan manifests/installers briefly for risky hooks or host side-effects (global installs, default host DB ports, writes outside the repo).

### 2. Present Setup Plan & Wait for Approval
Show a concise preflight preview before executing anything mutating:
* **Planned steps:** Ordered list of exact actions (env creation, dependency install, `.env` scaffolding, build/migration, smoke test).
* **Isolation & Host Impact:** Where packages/data will live, any ports/services/containers involved, and confirmation that global environments and host DBs will NOT be touched (or explicitly highlighting any exception requiring consent).
* **Blockers / Inputs Needed *(if any)*:** Missing system prerequisites (e.g., Docker not running, wrong runtime version) or required API keys/secrets.
* **Safety Flag *(if applicable)*:** Any install hooks or unfamiliar scripts spotted, offering `safety-audit` first.

Stop and wait for the user's go-ahead.

### 3. Execute Setup Step-by-Step
After approval:
1. Create the isolated project environment first (e.g., `python -m venv .venv` / `uv venv`, or isolated container).
2. Install dependencies inside that isolated environment using the repo's lockfile/package manager when present.
3. Scaffold `.env` from `.env.example` only if `.env` does not already exist; if real external credentials are required before startup, pause here and tell the user exactly which variables to fill in.
4. Run required build, codegen, or isolated DB migration steps.
5. If a step fails, diagnose the exact error and retry up to **3 targeted fixes** within scope (e.g., OS shell quirk, missing local dev flag, port override). If blocked by a missing system tool or credentials, stop cleanly and report the exact unblock step.

### 4. Verify & Clean Exit
1. Run a concrete **smoke check** proving the repo actually works (e.g., CLI `--help`/sample run, build/test pass, or starting a local server and probing its health/root endpoint in the same check before stopping it cleanly).
2. **Do not leave background daemons/containers running** unless the user explicitly asked to keep the app running (and if the user wants to open a local server in their browser, respect platform rules so it is reachable).
3. Deliver the final summary below.

## Output Format

### Setup Status
* **Result:** `Ready to Run` | `Partially Set Up (Needs User Input)` | `Blocked`
* **Verification:** Exact smoke check run and its observed result.

### What Was Created / Changed
* Environments, `.env` files, containers/volumes, or tracked file fixes (with file links or paths appropriate to the current UI). Explicitly confirm whether `git status` remains clean or lists untracked setup files.

### Pending User Inputs *(omit if none)*
* Exact missing prerequisites or `.env` keys the user needs to supply before starting.

### How to Run & Stop
* **Start:** Exact command (tailored to the user's OS/shell, using the isolated environment).
* **Stop / Clean up:** Exact command to shut down services or remove the local environment later.
