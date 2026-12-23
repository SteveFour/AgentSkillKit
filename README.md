**Language:** English | [Tiếng Việt](./README.vi.md)

# AgentSkillKit

A portable set of Agent Skills for everyday engineering workflows—built on the open [agentskills.io](https://agentskills.io) `SKILL.md` format for use across **Antigravity**, **Claude Code**, **Codex CLI**, **Cursor**, **Gemini CLI**, and multi-agent managers like **T3 Code**.

## Skill List

> **Quota columns** estimate API-equivalent model cost for running the skill end-to-end. **Bold** marks the more probable invocation state for that skill. See [Quota Usage Standard](#quota-usage-standard) below.
>
> **Invocation:** All skills trigger via **natural language** across harnesses (using guarded explicit-intent descriptions to prevent accidental mid-task triggers), or explicitly by handle where supported (`/<skill-name>` in Claude Code/Cursor, `$<skill-name>` in Codex CLI, or naming the skill directly).
>
> **Non-English prompts:** Modern models match clear natural-language requests across languages; for idiomatic skills like `handoff`, `resync`, or `second-opinion`, include the English skill name in your prompt (or use `/<skill-name>` / `$<skill-name>`) for reliable activation.

| Skill | Quota (Warm/Fresh) | Quota (Cold) | Trigger (natural language) | Purpose |
| :--- | :---: | :---: | :--- | :--- |
| [auto-setup](./skills/auto-setup/SKILL.md) | **High** | XHigh | Ask the model to help set up a repo for first run | Automate first-time setup, bootstrap a repo, or get a cloned project set up and running |
| [handoff](./skills/handoff/SKILL.md) | **Low** | Medium | Ask the model to offload work / create a handoff file | Package verified session state into an agent-ready file to transfer or offload work to a new thread (or another harness) |
| [how-to-run](./skills/how-to-run/SKILL.md) | **Low** | Medium | Ask the model for help running a code repo | Produce a machine-aware, verified step-by-step operating guide without modifying files or installing packages |
| [recap](./skills/recap/SKILL.md) | Minimal | **Low** | Ask the model to recap, catch up, or summarize where this thread left off | Produce a fast, human-scannable orientation brief for returning to an existing conversation |
| [resync](./skills/resync/SKILL.md) | Low | **Medium** | Ask the model to resync or catch up on external edits | Reconcile the agent's working memory and plans against actual current state on disk |
| [safety-audit](./skills/safety-audit/SKILL.md) | **High** | XHigh | Ask the model to audit a repo for safety | Check for malware/supply-chain risks and host/data side-effects before running a repo |
| [second-opinion](./skills/second-opinion/SKILL.md) | **XHigh** | XHigh | Ask the model for a "second opinion" | Spin up an isolated read-only subagent to adversarially critique a plan, diff, document, or decision until convergence (falls back to a portable review brief if subagents aren't supported) |

## Installation & Compatibility

Each folder under [`skills/`](./skills/) is a self-contained `agentskills.io`-compatible skill. Install once by copying or symlinking `skills/` into your harness's skill directory:

| Harness | Where to Load `skills/` | Explicit Handle (Optional) |
| :--- | :--- | :--- |
| **Antigravity** | Register `skills/` in `~/.gemini/config/skills.json`, or copy/symlink into `.agents/skills/` | Name the skill in prompt (e.g., `"run handoff"`) |
| **Claude Code** | Copy or symlink into `.claude/skills/` (project) or `~/.claude/skills/` (global) | `/<skill-name>` |
| **Codex CLI** | Copy or symlink into `.agents/skills/` (project) or global skills folder | `$<skill-name>` or `/skills` |
| **Cursor / Gemini CLI** | Copy or symlink into `.agents/skills/` (or `.cursor/skills/`) | `/<skill-name>` (where supported) |
| **T3 Code** | Load in the underlying CLI harness(es) (Claude Code / Codex CLI) — the same skills work across both | Matches underlying harness |

## Quota Usage Standard

Quota estimates reflect **API-equivalent cost** (not just wall-clock time or reply length). Cost is driven primarily by **prompt-cache warmth**, **number of agentic tool turns** (each turn resends conversation context), **file/output volume**, and **subagent or retry loops**.

* **Warm / Fresh:** Invoked while the prompt cache is still warm (typically within ~5–15 minutes, varying by provider/harness) *or* started in a brand-new thread (small starting context).
* **Cold:** Invoked on an existing thread after the prompt cache has expired, forcing an uncached rebuild of the prior conversation prefix on Turn 1.

| Tier | Typical Cost Profile |
| :--- | :--- |
| **Minimal** | 1–2 turns on a warm or fresh short thread; negligible file reads and short output. |
| **Low** | 1–5 turns: a warm single-artifact task, a cold 1–2 turn summary, or a fresh-thread lightweight config/manifest scan. |
| **Medium** | 3–8 turns: inspects real diffs or multiple source/config files, often on an existing (frequently cold) thread. |
| **High** | 8–20+ turns: deep multi-surface repo inspection with checklist reasoning, or multi-phase execution with installs, builds, and retry loops. |
| **XHigh** | Multi-agent / cold-start subagent workflows that duplicate file reads into a fresh context and iterate back-and-forth across multiple rounds (or `High` skills run cold on a long thread). |

**Scale modifiers (±1 tier):** Trivial single-file repos or short 1-round plan checks can drop a tier (e.g., `second-opinion` on a short text plan ≈ `High`; `auto-setup` on a trivial repo ≈ `Medium`), while huge monorepos or very long (200k+ token) cold threads can bump a tier higher.
