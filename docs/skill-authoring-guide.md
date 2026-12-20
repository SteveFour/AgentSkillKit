# Agent Skill Authoring Guide

*Last verified: December 2026 — re-check against Antigravity's built-in `agy-customizations` skill or the `agentskills.io` spec if platform skill mechanics change.*

This guide captures research-backed best practices and local conventions for building reliable, low-noise, adaptable Agent Skills in this repository.

---

## 1. Core Architecture: Three-Level Progressive Disclosure

Agent runtimes preserve context window tokens by loading skills in three stages:

1. **Level 1 — YAML Frontmatter (`name`, `description`)**
   * Always present in the model's context.
   * Carries the entire responsibility for **when** a skill activates.
   * Keep it concise, high-signal, and unambiguous.
2. **Level 2 — `SKILL.md` Body**
   * Loaded on demand only after the skill triggers.
   * Target **~80–250 lines**. Keep every line high-leverage: procedures, decision rules, guardrails, edge cases, and output contracts.
3. **Level 3 — Optional Subdirectories (`references/`, `scripts/`, `resources/`, `examples/`)**
   * Loaded or executed only when a specific step requires them.
   * Reference them with relative markdown links (e.g., `[checklist](./references/checklist.md)`).
   * Offload deterministic work (complex git queries, formatting, parsing) to scripts when precision matters.

### Standard Skill Directory Layout

```text
skills/<skill-name>/
├── SKILL.md          # Required: frontmatter + concise core workflow
├── scripts/          # Optional: deterministic helper scripts
├── references/       # Optional: deep specs, rubrics, or checklists
├── resources/        # Optional: templates or static assets
└── examples/         # Optional: concrete good/bad output examples
```

---

## 2. Triggering Strategy: Guarded Explicit-Intent

### Why Neither Extreme Works Alone
* **Strict slash-only (`disable-model-invocation: true`)**: Popular in Claude Code / Cursor for preventing accidental triggers, but `disable-model-invocation` is not part of the core `agentskills.io` spec and Antigravity does not treat mid-sentence slash commands as guaranteed invocations.
* **Wide-open natural language**: Convenient, but generic descriptions (*"Helps summarize chats"*) cause false positives and burn tokens mid-task.

### Our Convention: Guarded Explicit-Intent Frontmatter
Combine natural language usability with strict trigger gating directly in `description`:

1. **Write in third person** and lead with the trigger gate: `"Use ONLY when the user explicitly asks to..."`
2. **Include real natural phrases + the skill name** so it works anywhere in a sentence (start or middle of a prompt, with or without `/`).
3. **Add explicit negative boundaries** (`"Do NOT use when..."`) naming adjacent tasks or sibling skills so skills never collide.
4. **Describe user intent, not internal mechanics** (*"sync external edits made outside chat"* rather than *"runs git diff"*).

```yaml
---
name: example-skill
description: >-
  Use ONLY when the user explicitly asks to <intent A>, <intent B>, or invokes
  "example-skill". <One-sentence summary of outcome>. Do NOT trigger
  automatically during <common false-positive scenarios> or for <sibling skill>.
---
```

### Trigger Tiers
* **Strict Explicit-Intent** (`recap`, `resync`, `handoff`): Never self-trigger. Wait for clear user intent.
* **Explicit-Primary** (`second-opinion`): Trigger on explicit request; may optionally *suggest* running it before high-risk/stuck decisions, never silently spawn it without user consent.

---

## 3. Writing High-Signal `SKILL.md` Bodies

### Do
* **Use imperative phrasing:** Direct verbs (*"Inspect `git status` first"*, *"Redact secrets before writing"*).
* **Standardize the contract, keep execution adaptable:** Fix the output structure, verification steps, and guardrails, while gracefully handling variations (Git vs. non-Git folders, code vs. research/writing threads, short vs. sprawling sessions).
* **Assume model competence:** Never waste tokens explaining how `git diff` works or generic coding hygiene. Document only *your* protocol, gotchas, and non-obvious trade-offs.
* **Verify against ground truth:** Any skill that summarizes, syncs, hands off, or reviews workspace work must check actual files/git state rather than trusting conversation memory.
* **Include explicit stopping & safety rules:** Define read-only boundaries, secret redaction, iteration caps, and what to do when uncertain or blocked.

### Don't
* Don't hardcode machine-specific or project-specific paths inside reusable skills.
* Don't duplicate large blocks of code inside summaries or handoffs—use file paths + line anchors (`path#L10-L40`).
* Don't let skills silently overwrite or revert user edits.

---

## 4. Antigravity Platform Mechanics & Packaging

### Discovery & Precedence (Highest to Lowest)
1. **Workspace Project**: `.agents/skills/*/SKILL.md` and `.agents/skills.json` (walks up from CWD to repo root).
2. **Global Discovery**: `~/.gemini/config/` (applies across all workspaces on this machine).
3. **Built-in Customizations**: Application-bundled skills.

### Loose Skills vs. Plugins
* **Loose skills + `~/.gemini/config/skills.json` (Current Solo Default):**
  Register this repo's `skills/` directory once in `~/.gemini/config/skills.json`. Individual skills can be disabled/re-enabled on the fly using `"exclude"` or `"include_only"` without touching the repository:
  ```json
  {
    "entries": [
      {
        "path": "c:/Users/Admin/Portable Apps/Projects/AgentSkillKits/skills",
        "exclude": []
      }
    ]
  }
  ```
* **Plugins (`plugin.json`):** Best later if bundling rules/hooks/MCP servers together or distributing to a team; toggles the entire bundle on/off as one unit.

### Useful Native Antigravity Primitives
* **Artifact Directory (`<appDataDir>/brain/<conversation-id>/`):** Ideal for non-project working outputs like handoff files—keeps the project's `git status` clean and prevents bloating the active chat window.
* **Subagents (`invoke_subagent` + `send_message`):** Enables true fresh-context review loops (`research` for read-only codebase-verified critique; `Model: "inherit"` by default with user-requested model overrides). Idle subagents retain debate history at zero cost and can resume via `send_message`.

---

## 5. README Catalog & Quota Rating Standard

Every skill in `skills/<skill-name>/SKILL.md` MUST be listed alphabetically in [README.md](../README.md) with:
* Relative link to `SKILL.md`
* **Quota (Warm / Fresh)** and **Quota (Cold)** estimates (using the 5-tier scale below), with **bold** on the more probable invocation state
* Natural-language trigger summary and concise purpose

### 5-Tier API-Equivalent Quota Scale
Rate skills by **API-equivalent cost** based on four structural drivers: **prompt-cache state** (warm/fresh vs. cold thread idle >5–15 min), **agentic turn count**, **read/output volume**, and **subagent/retry loop multiplication**.

| Tier | Criteria |
| :--- | :--- |
| **`Minimal`** | 1–2 turns on a warm or fresh short thread; negligible file reads and short output. |
| **`Low`** | 1–5 turns: warm single-artifact output, cold 1–2 turn summary, or fresh-thread lightweight manifest/config scan. |
| **`Medium`** | 3–8 turns: inspects real diffs or multiple source/config files, often on an existing (frequently cold) thread. |
| **`High`** | 8–20+ turns: deep multi-surface inspection with checklist reasoning, or multi-phase execution with installs, builds, and retry loops. |
| **`XHigh`** | Spawns a cold-start subagent (duplicating reads into a fresh context) with multi-round feedback loops, or runs a `High` workflow cold on a long existing thread. |

* **Bolding rule:** Bold **Warm / Fresh** for skills typically run in a new thread (`how-to-run`, `auto-setup`, `safety-audit`) or mid-/end-session (`handoff`, `second-opinion`); bold **Cold** for return-to-thread skills (`recap`, `resync`).
* **Subagent note:** Subagents always start with a cold cache regardless of parent warmth—account for both the subagent's reads/turns and parent back-and-forth rounds.

---

## 6. Pre-Ship Checklist for New or Updated Skills

Before finalizing any skill in `skills/<name>/SKILL.md`:

- [ ] Directory name matches frontmatter `name` (lowercase, hyphenated, <= 64 chars).
- [ ] `description` is third-person, concise, includes concrete natural trigger phrases, and defines explicit `"Do NOT use..."` boundaries.
- [ ] Sibling-skill boundaries are clean (no overlap between `recap`, `resync`, `handoff`, `second-opinion`).
- [ ] Body is lean (ideally < 200 lines), imperative, and free of generic filler.
- [ ] Edge cases are covered (non-Git workspace, huge diffs, missing context, secrets/PII, stopping caps).
- [ ] Mentally test 3 **positive prompts** (natural phrasing + mid-sentence phrasing + explicit name) and 3 **negative prompts** (routine coding/summaries that must NOT trigger it).
- [ ] Added or updated the skill's entry in [README.md](../README.md) (alphabetical order) with **Warm / Fresh** and **Cold** quota tiers (bolding the more probable use case).
